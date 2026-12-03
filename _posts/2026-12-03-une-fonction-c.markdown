---
layout: post
title: "Une fonction C"
date: 2026-12-03 8:00
comments: true
tags: [ blonk! ]
---

Le BIOS peut vous faire démarrer avec un écran vide. Mes ordinateurs de test le font.
Mais ce n'est pas une vérité universelle. Qemu par exemple ne le fait pas. On
gagnerait à avoir une fonction `cls()` pour effacer l'écran.

Comment BLONK! va réagir à l'ajout d'une fonction au kernel ?

<!-- more -->

## Nouvelle fonction dans kernel.c

Pour effacer l'écran on parcourt les 2000 cellules (25 lignes x 80 colonnes).
Pour chaque cellule on écrit un espace et on force la couleur (0xf = blanc).
La fonction `cls` est définie avant son usage, on l'appelle dans la fonction
`kernel` avant d'écrire sur l'écran.

fichier src/system/kernel.c
{% highlight c %}
void cls(void)
{
  char *video_ptr = (char*)VGA;
  for(unsigned int i = 0; i < 25 * 80; i++) {
    *video_ptr++ = ' ';
    *video_ptr++ = 0xf;
  }
}

void kernel(void)
{
  char *video_ptr = (char*)VGA;
  cls();
  video_ptr[1834] = '0';
  [...]
{% endhighlight %}

Une fois compilée dans `kernel.elf`, on regarde l'entête produit pour chercher ce
qui change, ou pas, avec l'ajout de la fonction `cls`.

    hexdump -C build/kernel.elf
    00000000  7f 45 4c 46 01 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
    00000010  02 00 03 00 01 00 00 00  3f 90 00 00 34 00 00 00  |........?...4...|
    00000020  9c 11 00 00 00 00 00 00  34 00 20 00 03 00 28 00  |........4. ...(.|
    00000030  06 00 05 00 01 00 00 00  00 00 00 00 00 80 00 00  |................|
    00000040  00 80 00 00 94 00 00 00  94 00 00 00 04 00 00 00  |................|
    00000050  00 10 00 00 01 00 00 00  00 10 00 00 00 90 00 00  |................|
    00000060  00 90 00 00 ac 00 00 00  ac 00 00 00 05 00 00 00  |................|

Ce qui change :
- Point d'entrée : 0x903f
- Taille du code : 0xac (toujours inférieure à 512 octets)

Ce qui ne change pas :
- Offset dans fichier ELF : 0x1000
- Adresse de chargement : 0x9000

Comme on gère déjà, dans `loader.nasm`, le point d'entrée et l'adresse de chargement
comme deux choses différentes, BLONK! fonctionne toujours.

## La fonction dans son propre fichier

`cls` n'est pas une fonction du kernel et devrait être définie en dehors de
`kernel.c`. De mon point de vue `cls` est une fonction de la console, et la
console fait partie des drivers.
On a déjà un dossier `src/includes/` prêt à accueilir la définition.

fichier src/includes/console.h
{% highlight c %}
#ifndef BLONK_CONSOLE_H
#define BLONK_CONSOLE_H

#define VGA   0xb8000
#define COLS  80
#define ROWS  25
#define CYAN  0x3
#define WHITE 0xf

void cls(void);

#endif /* !BLONK_CONSOLE_H */
{% endhighlight %}

On crée un dossier `src/drivers/` pour accueilir l'implémentation.

fichier src/drivers/console.c
{% highlight c %}
#include "console.h"

void cls(void)
{
  char *video_ptr = (char*)VGA;
  for(unsigned int i = 0; i < ROWS * COLS; i++) {
    *video_ptr++ = ' ';
    *video_ptr++ = WHITE;
  }
}
{% endhighlight %}

Maintenant kernel.c peut utiliser la console (seulement `cls` aujourd'hui ;) mais
ça devrait se remplir vite).

fichier src/system/kernel.c
{% highlight c %}
#include "console.h"
{% endhighlight %}

On doit encore ajouter quelques règles au Makefile pour compiler `console.c`
et modifier la règle qui construit `kernel.elf`.

fichier Makefile
{% highlight make %}
CC = gcc
CFLAGS = -Isrc/includes -ffreestanding -fno-pie -fno-asynchronous-unwind-tables -m32 -Wall -Wextra -Werror
SRCD = src/drivers/

$(PATHB)console.o : $(SRCD)console.c $(SRCI)console.h | $(PATHB)
	$(CC) $(CFLAGS) -c $< -o $(PATHB)console.o

$(PATHB)kernel.o : $(SRCS)kernel.c | $(PATHB)
	$(CC) $(CFLAGS) -c $< -o $(PATHB)kernel.o

$(PATHB)kernel.elf : $(PATHB)kernel.o $(PATHB)console.o
	ld -m elf_i386 -e kernel -Ttext 0x9000 -o $@ $(PATHB)kernel.o $(PATHB)console.o
{% endhighlight %}

## Conclusion

L'ajout de nouvelles fonctions et de nouveaux fichiers C ne posent pas de
problème. Pas plus que de lancer le kernel ailleurs qu'à son adresse de base.
De plus, l'introduction de l'entité _console_ nous oriente pour la suite des
événements : gestion du curseur, de l'affichage, du clavier, du scrolling. Ce qui
nous emmenera naturellement vers un shell.

## Références

- [Code complet de BLONK! v0.0.12](https://github.com/lkdjiin/blonk/tree/v0.0.12)

{% include serie_blonk.md %}
