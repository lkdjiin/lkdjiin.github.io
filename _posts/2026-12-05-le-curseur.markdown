---
layout: post
title: "Le curseur"
date: 2026-12-05 8:00
comments: true
tags: [ blonk! ]
---

Dans l'article précédent on a mis en place une fonction d'affichage, `print`,
qui gère un curseur pour ainsi dire virtuel. Il faut maintenant le relier au curseur
matériel.

<!-- more -->

## Communiquer avec le contrôleur VGA

Le contrôleur VGA gère le curseur. On communique avec lui, et plus généralement
avec le matériel, par l'intermédiaire des ports. Un port n'est pas une adresse
mappée en RAM : c'est une entrée/sortie du processeur, accessible uniquement
avec les instructions `in` et `out`. Le contrôleur VGA en expose deux : le
port 0x3d4, dans lequel on écrit le numéro du registre interne que l'on veut
modifier, et le port 0x3d5, dans lequel on écrit la valeur. Le pattern classique
est le suivant :

1. On écrit le numéro d'un registre du contrôleur dans le port 0x3d4.
2. On écrit la valeur dans le port 0x3d5.
3. On recommence avec un autre registre si nécessaire.


fichier src/includes/ports.h
{% highlight c %}
#ifndef BLONK_PORTS_H
#define BLONK_PORTS_H

#include <stdint.h>

#define VGA_CONTROL_REGISTER 0x3d4
#define VGA_DATA_REGISTER    0x3d5
#define VGA_CURSOR_LO        0xf
#define VGA_CURSOR_HI        0xe

void port_write_8(uint16_t, uint8_t);

#endif // !BLONK_PORTS_H
{% endhighlight %}

Les deux premiers `#define` désignent les ports du contrôleur VGA : 0x3d4
sert à choisir le registre interne, 0x3d5 à lui envoyer une valeur. Le curseur
vit dans deux registres : le registre 0xe contient l'octet de poids fort de sa
position, le registre 0xf l'octet de poids faible. D'où `VGA_CURSOR_HI` et
`VGA_CURSOR_LO`.

Enfin, `port_write_8` prend un port de 16 bits et une donnée de 8 bits : c'est
la taille d'un échange avec le port. L'instruction `out` fonctionne en 8, 16 ou
32 bits, on utilisera 8 bits pour nos registres.

Pour écrire dans un port, nous allons devoir le faire en assembleur. Pour ne
pas sortir du C, on peut utiliser la fonctionnalité d'assembleur _inline_ de
gcc.

fichier src/drivers/ports.c
{% highlight c %}
#include "ports.h"

void port_write_8(uint16_t port, uint8_t data)
{
  asm volatile ("out %%al, %%dx" : : "a" (data), "d" (port));
}
{% endhighlight %}

Le `asm` de gcc insère des instructions assembleur au milieu du code C. Entre
parenthèses on trouve, dans l'ordre : l'instruction elle-même, puis la
description des valeurs utilisées. `"a" (data)` demande à gcc de placer `data`
dans le registre `al`, `"d" (port)` de placer `port` dans `dx`. L'instruction
`out %al, %dx` envoie alors la valeur de `al` sur le port dont l'adresse est
dans `dx`. Le `volatile` empêche le compilateur de réordonner ou de supprimer
l'instruction : un accès au matériel a toujours un effet de bord.

Il faut aussi ajouter ces fichiers au Makefile.

fichier Makefile
{% highlight make %}
$(PATHB)ports.o : $(SRCD)ports.c $(SRCI)ports.h | $(PATHB)
	$(CC) $(CFLAGS) -c $< -o $(PATHB)ports.o

$(PATHB)kernel.elf : $(PATHB)kernel.o $(PATHB)console.o $(PATHB)ports.o
	ld -m elf_i386 -e kernel -Ttext 0x9000 -o $@ $(PATHB)kernel.o $(PATHB)console.o $(PATHB)ports.o
{% endhighlight %}


On insère une fonction `cursor_home` à la fin de la fonction `cls`.

fichier src/drivers/console.c
{% highlight c %}
void cls(void)
{
  // ...
  cursor_home();
}
{% endhighlight %}

Ne pas oublier de la déclarer.

fichier src/includes/console.h
{% highlight c %}
void cursor_home(void);
{% endhighlight %}

Cette fonction déplace le curseur en haut à gauche de l'écran.

fichier src/drivers/console.c
{% highlight c %}
static void cursor_update(void)
{
  port_write_8(VGA_CONTROL_REGISTER, VGA_CURSOR_HI);
  port_write_8(VGA_DATA_REGISTER, cursor_index >> 8);
  port_write_8(VGA_CONTROL_REGISTER, VGA_CURSOR_LO);
  port_write_8(VGA_DATA_REGISTER, cursor_index);
}

void cursor_home(void)
{
  cursor_index = 0;
  cursor_update();
}
{% endhighlight %}

De la même manière, on mettra à jour le curseur dans la fonction `print`.

fichier src/drivers/console.c
{% highlight c %}
size_t print(const char* str)
{
  // ...

  cursor_update();

  return position;
}
{% endhighlight %}

Nous sommes prêt à gérer le caractère '\n' pour effectuer un saut de ligne.

fichier src/drivers/console.c
{% highlight c %}
size_t print(const char* str)
{
  char *video_ptr = (char*)VGA;

  // x2 car une cellule d'écran est définie par 16 bits (caractère + couleur)
  uint16_t cursor_offset = cursor_index * 2;

  video_ptr += cursor_offset;

  uint16_t position = 0;
  while (str[position] != 0) {
    if (str[position] == '\n') {
      uint8_t row = cursor_index / COLS;
      uint8_t col = cursor_index % COLS;
      uint8_t video_delta = (COLS - col) * 2;

      position++;
      video_ptr += video_delta;
      cursor_index = (row + 1) * COLS;
    } else {
      *video_ptr = str[position++];
      video_ptr += 2;
      cursor_index++;
    }
  }

  cursor_update();

  return position;
}
{% endhighlight %}

Quand on rencontre `\n`, on calcule la ligne et la colonne du curseur, `row`
et `col`. La distance entre le curseur et le début de la ligne suivante est de
`(COLS - col)` cellules, soit `(COLS - col) * 2` octets de mémoire vidéo :
c'est `video_delta`. On avance le pointeur vidéo de cette distance et on
calcule la nouvelle position du curseur : la première colonne de la ligne
suivante. Les autres caractères s'affichent comme avant.

Le problème est que désormais le code pèse plus de 512 octets. On va faire un
hack provisoire en chargeant 2 secteurs au lieu d'un. Mais il faudra très vite
gérer la taille des segments.

fichier src/boot/loader.nasm
{% highlight nasm %}
read_sector:
  call drive_reset
  mov ah, 0x02
  mov al, 2    ; 2 secteurs FIXME hack provisoire
  mov ch, 0    ; cylindre
  mov dh, 0    ; tête
  mov dl, [BOOT_DRIVE]
  int 0x13
  jc read_sector
  ret
{% endhighlight %}

Pour finir on peut maintenant écrire la fonction `puts` :

{% highlight c %}
size_t puts(const char* str)
{
  size_t val = print(str);
  print("\n");
  return val;
}
{% endhighlight %}

Et l'utiliser dans le kernel pour laisser croire qu'on a un shell ;)

{% highlight c %}
void kernel(void)
{
  cls();
  puts("BLONK! 0.0.14");
  puts("Type help if you are lost.");
  print("> ");
  for(;;);
}
{% endhighlight %}

## Conclusion

Le curseur matériel suit maintenant la position virtuelle de `print`, et le
retour à la ligne est géré. Mais il reste deux gros problèmes.

Le premier : le hack du chargeur qui lit toujours 2 secteurs. Ça passe tant
que le code tient dans 1024 octets, mais on ne va pas en rester là longtemps.

Le deuxième, connu depuis l'article précédent : la variable `cursor_index` est
déclarée `static` et vit donc dans le segment `.bss` du kernel (les données en
lecture/écriture), que le chargeur ne charge pas. Sur une vraie machine le
curseur ne démarrera pas forcément en haut à gauche.


## Références

- [Code complet de BLONK! v0.0.14](https://github.com/lkdjiin/blonk/tree/v0.0.14)
- [Text Mode Cursor](https://wiki.osdev.org/Text_Mode_Cursor)
- [GCC — Assembleur inline](https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html)


{% include serie_blonk.md %}
