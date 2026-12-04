---
layout: post
title: "Print : une fonction d'affichage"
date: 2026-12-04 8:00
comments: true
tags: [ blonk! ]
---

J'aimerais afficher "BLONK! 0.0.13" quand le kernel démarre. Pas de gestion du
curseur pour l'instant, pas de retour à la ligne, pas de couleur : à priori ça ne devrait pas
être une tâche bien complexe.

<!-- more -->

## Un début modeste

fichier src/system/kernel.c
{% highlight c %}
#include "console.h"

void kernel(void)
{
  cls();
  print("BLONK! 0.0.13");
  for(;;);
}
{% endhighlight %}

fichier src/includes/console.h
{% highlight c %}
#include <stddef.h>
#include <stdint.h>

size_t print(const char*);
{% endhighlight %}

fichier src/drivers/console.c
{% highlight c %}
// Position du curseur dans l'écran, de 0 (coin supérieur gauche) à
// 1999 (coin inférieur droit).
//
static uint16_t cursor_index = 0;

size_t print(const char* str)
{
  char *video_ptr = (char*)VGA;

  // x2 car une cellule d'écran est définie par 16 bits (caractère + couleur)
  uint16_t cursor_offset = cursor_index * 2;

  video_ptr += cursor_offset;

  uint16_t position = 0;
  while (str[position] != 0) {
    *video_ptr = str[position++];
    video_ptr += 2;
    cursor_index++;
  }

  return position;
}
{% endhighlight %}

La compilation se déroule sans encombres. Le kernel ne crashe pas. Mais il
n'affiche rien :/

## Le problème

Regardons l'intérieur du fichier ELF. Voici les trois premiers segments (le début
uniquement).

    hexdump -C build/kernel.elf
    00000000  7f 45 4c 46 01 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
    *
    00001000  55 89 e5 83 ec 08 e8 13  00 00 00 83 ec 0c 68 00  |U.............h.|
    *
    00002000  42 4c 4f 4e 4b 21 20 30  2e 30 2e 31 33 00 47 43  |BLONK! 0.0.13.GC|

À 0 c'est l'entête ELF. À 0x1000 on reconnait le début du code. Et à 0x2000 on
trouve la chaîne qu'on cherche à afficher "BLONK! 0.0.13". Le souci est dans le
chargeur de kernel (`loader.nasm`) qui charge le code, mais pas les données.
La mémoire à l'adresse attendue de la chaîne "BLONK! 0.0.13" est à zéro dans
Qemu. Donc on ne passe jamais dans la boucle d'affichage :

    while (str[position] != 0) { ... }

On peut parier que sur un ordinateur physique la mémoire ne sera pas à zéro et
qu'on va afficher n'importe quoi à l'écran.

## Le remède

Il faut charger ce segment de données en plus du code. Étudions de plus près
l'entête ELF.

    00000000  7f 45 4c 46 01 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
    00000010  02 00 03 00 01 00 00 00  00 90 00 00 34 00 00 00  |............4...|
    00000020  58 21 00 00 00 00 00 00  34 00 20 00 05 00 28 00  |X!......4. ...(.|
    00000030  08 00 07 00 01 00 00 00  00 00 00 00 00 80 00 00  |................|
    00000040  00 80 00 00 d4 00 00 00  d4 00 00 00 04 00 00 00  |................|
    00000050  00 10 00 00 01 00 00 00  00 10 00 00 00 90 00 00  |................|
    00000060  00 90 00 00 cb 00 00 00  cb 00 00 00 05 00 00 00  |................|
    00000070  00 10 00 00 01 00 00 00  00 20 00 00 00 a0 00 00  |......... ......|
    00000080  00 a0 00 00 0e 00 00 00  0e 00 00 00 04 00 00 00  |................|
    00000090  00 10 00 00 01 00 00 00  0e 00 00 00 0e b0 00 00  |................|
    000000a0  0e b0 00 00 00 00 00 00  02 00 00 00 06 00 00 00  |................|
    000000b0  00 10 00 00 51 e5 74 64  00 00 00 00 00 00 00 00  |....Q.td........|

Voici les trois premières descriptions de segment de la _program header table_, tirées de l'entête ci-dessus :

        1        2        3       4        5         6        7        8
    -----------------------------------------------------------------------
    01000000 00000000 00800000 00800000 d4000000 d4000000 04000000 00100000
    01000000 00100000 00900000 00900000 cb000000 cb000000 05000000 00100000
    01000000 00200000 00a00000 00a00000 0e000000 0e000000 04000000 00100000

1 - Type du segment
2 - Offset dans l'image ELF
3 - Adresse virtuelle mémoire
4 - Adresse physique mémoire
5 - Taille (octets) dans l'image ELF
6 - Taille (octets) en mémoire
7 - Les flags
8 - Alignement

Les données étant en little-endian, on n'y comprend rien ;) Je les décode
(toutes les données sont en hexadécimal) :

        1        2        3       4        5         6        7        8
    -----------------------------------------------------------------------
        1        0     8000    8000       d4        d4        4     1000
        1     1000     9000    9000       cb        cb        5     1000
        1     2000     a000    a000       0e        0e        4     1000

On en tire un nouvel algorithme pour le chargeur ELF :

    pour chaque description
      si flags == 5
        charger le segment (c'est du code)
      sinon si flags == 4 et offset dans ELF != 0
        charger le segment (c'est des constantes)

## Le nouveau chargeur

On ajoute une nouvelle constante assembleur. C'est l'offset du nombre de
descriptions de segment dans l'entête ELF.

fichier src/includes/constants.nasm
{% highlight nasm %}
ELF_PH_NUM_OFFSET      equ 0x2c
{% endhighlight %}

Voici l'algorithme de chargement qui remplace le précédent. Maintenant on
charge le code et les données en lecture seule (les constantes).

fichier src/boot/loader.nasm
{% highlight nasm %}
; Trouver le point d'entrée du kernel dans ELF
mov eax, [BOOT_ADDRESS + ELF_ENTRY_OFFSET]
mov [kernel_entry_point], eax

; Parcourir la table des descriptions de segments et charger ceux qui
; nous intéressent :
; - le code, flags == 5 (lecture + exécution)
; - les constantes, flags == 4 (lecture seule), en excluant celle de
;   l'offset 0 qui ne contient que l'entête ELF
;
mov bx, ELF_PHT
mov cx, [BOOT_ADDRESS + ELF_PH_NUM_OFFSET] ; nombre de descriptions
scan_segments:
  mov eax, [es:bx+ELF_PHT_FLAGS_OFFSET]
  cmp eax, 5 ; du code ?
  je .load_segment
  cmp eax, 4 ; des constantes ?
  jne .next
  mov eax, [es:bx+ELF_PHT_START_OFFSET]
  test eax, eax ; à l'offset 0, c'est l'entête ELF, on laisse tomber
  jz .next
.load_segment:
  push cx ; le compteur de descriptions
  push es ; la mémoire de l'entête ELF
  push bx ; la position dans la table
  ; Calculer le premier secteur dans le fichier ELF
  ; Formule : (3) + offset en secteurs du segment (offset / 512)
  mov eax, [es:bx+ELF_PHT_START_OFFSET]
  shr eax, 9 ; Division par 512
  add eax, 3
  mov cl, al
  ; Charger le segment à l'adresse voulue
  mov eax, [es:bx+ELF_PHT_ADDRESS_OFFSET]
  shr eax, 4 ; Division par 16 pour trouver le segment mémoire
  mov es, ax
  xor bx, bx
  call read_sector
  pop bx
  pop es
  pop cx
.next:
  add bx, ELF_PHT_ENTRY_SIZE
  dec cx
  jnz scan_segments
{% endhighlight %}

{% img center /images/blonk-013-01.png %}

Cette fois l'affichage est bien là dans Qemu. Mais il reste une petite chance
pour que ça fonctionne bizarrement, voir pas du tout, sur un ordinateur réel.
La faute est dans la ligne suivante dans `console.c` :

    static uint16_t cursor_index = 0;

Les variables statiques initialisées se trouvent encore dans un autre segment, de
_flags_ 6 (lecture/écriture). Donc après le chargement du kernel cette variable
contient ce que le BIOS aura laissé à son adresse. Qemu met tout à zéro, mais
sur une vraie machine ce n'est pas garanti. On peut vivre comme ça encore
quelque temps mais il faudra tôt ou tard améliorer encore le chargeur.


## Conclusion

Un modeste `print` d'une constante nous a obligé à revoir tout le chargeur de
fichier ELF. Ça ne devrait pas nous surprendre puisqu'on écrit un système
d'exploitation _from scratch_ ; par définition tout est à faire.


## Glossaire

**ELF** — Executable and Linkable Format

_Le format de fichier produit par gcc : code, données, symboles, sections._

## Références

- [Code complet de BLONK! v0.0.13](https://github.com/lkdjiin/blonk/tree/v0.0.13)
- [ELF](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format)


{% include serie_blonk.md %}
