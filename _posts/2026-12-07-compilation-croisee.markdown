---
layout: post
title: "Compilation croisée"
date: 2026-12-07 7:00
comments: true
tags: [ blonk! ]
---

La compilation croisée (_cross compilation_) devra faire partie tôt ou tard de notre
arsenal d'outils.
Mon objectif aujourd'hui sera de compiler BLONK! avec un gcc dédié.
Pour cela je n'ai eu qu'à suivre les instructions données sur le [wiki OsDev](https://wiki.osdev.org/GCC_Cross-Compiler).

<!-- more -->

## Pourquoi

Quand on utilise le `gcc` du système hôte, le linker applique par défaut un
script de linkage qui contient des hypothèses sur l'OS hôte : organisation des
segments, adresse de chargement, voire des chemins vers l'interpréteur dynamique.

Pour BLONK! on a besoin d'un contrôle total sur la sortie : adresse de chargement
à 0x9000, segments texte et données séparés, pas d'en-tête inutile. Un
compilateur croisé pour `i686-elf` produit un _toolchain bare-metal_ qui ne
fait aucune hypothèse sur un OS.

## Construction du compilateur croisé et du linker

### versions

Pour référence voici mes versions de gcc et ld au moment du _build_ :

    gcc --version
    gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0

    ld --version
    GNU ld (GNU Binutils for Ubuntu) 2.46

### target triplet

_Target triplet_ ciblé : i686-elf-gcc

Le triplet `i686-elf` se décompose ainsi :

- `i686` : l'architecture cible, un processeur 32 bits x86, celle de BLONK!
- `elf` : le format objet, ELF, sans OS — c'est le « bare-metal »

On aurait pu choisir `i686-linux-gnu`, mais celui-ci cible l'ABI Linux et
injecterait des hypothèses sur l'OS dans la sortie. `i686-elf` est un choix
standard pour les projets _bare metal_ sur x86 32 bits.

### sources

J'ai téléchargé les sources de gcc-16.1.0 et binutils-2.46.1

Une fois la compilation terminée (je n'ai eu qu'à suivre tranquillement ce qui
est indiqué sur [le wiki OsDev](https://wiki.osdev.org/GCC_Cross-Compiler)) je
dispose des outils suivants :

    i686-elf-gcc --version
    i686-elf-gcc (GCC) 16.1.0

    i686-elf-ld --version
    GNU ld (GNU Binutils) 2.46.1

## Makefile

Est-ce que remplacer `gcc` par `i686-elf-gcc` et `ld` par `i686-elf-ld` va
suffire ? Non. Ça compile, mais ça plante à l'exécution.

On comprend pourquoi en regardant ce que contient le nouveau fichier ELF avec
`hexdump -C build/kernel.elf`. Voici ce que produit `i686-elf-ld` sans script
de linkage :

    00000000  7f 45 4c 46 01 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
    00000010  02 00 03 00 01 00 00 00  00 90 00 00 34 00 00 00  |............4...|
    00000020  34 14 00 00 00 00 00 00  34 00 20 00 02 00 28 00  |4.......4. ...(.|
    00000030  08 00 07 00 01 00 00 00  00 00 00 00 00 80 00 00  |................|
    00000040  00 80 00 00 79 12 00 00  79 12 00 00 05 00 00 00  |....y...y.......|
    00000050  00 10 00 00 01 00 00 00  7a 02 00 00 7a a2 00 00  |........z...z...|
    00000060  7a a2 00 00 00 00 00 00  02 00 00 00 06 00 00 00  |z...............|
    00000070  00 10 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
    00000080  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|

On reconnaît l'entête ELF et les deux segments de type LOAD. Le point d'entrée
est bien à 0x9000 (offset 0x18 : `00 90 00 00`), mais le premier segment de
chargement a pour adresse virtuelle 0x8000 (offset 0x3c : `00 80 00 00`). Le
chargeur chargerait donc le code à la mauvaise adresse. De plus il n'y a plus maintenant que
deux segments au lieu de trois : les données sont mélangées avec le code. Le
linker croisé ne connaît pas la carte mémoire de BLONK! Sans script de
linkage, il applique ses propres réglages par défaut.

Le linker (`ld`) du système hôte (l'ordinateur sur lequel j'écris cet article)
est configuré par défaut pour produire des segments de code **et** des segments
de données, alignés sur 4 Ko. Le linker croisé (`i686-elf-ld`) n'a pas les
mêmes réglages par défaut. Si on ne lui dit rien, il groupe le code et les données ensemble.

On est face à un choix : soit modifier le chargeur ELF pour qu'il gère ce
nouvel entête, soit faire en sorte que le nouveau linker produise le même fichier ELF qu'avant.

Je ne vois que des avantages à cette dernière solution : peu de risques, très
simple, et c'est l'occasion de simplifier le Makefile en utilisant un script de
linkage.

## Script de linkage

fichier src/link.ld
{% highlight text %}
OUTPUT_FORMAT(elf32-i386)
ENTRY(kernel)

PHDRS
{
  text   PT_LOAD FLAGS(5);
  rodata PT_LOAD FLAGS(4);
  data   PT_LOAD FLAGS(6);
}

SECTIONS
{
  . = 0x9000;
  .text BLOCK(4K) : ALIGN(4K)
  {
    *(.text)
  } :text
  .rodata BLOCK(4K) : ALIGN(4K)
  {
    *(.rodata)
  } :rodata
  .data BLOCK(4K) : ALIGN(4K)
  {
    *(.data)
  } :data
  .bss BLOCK(4K) : ALIGN(4K)
  {
    *(.bss)
  } :data
}
{% endhighlight %}

Le script commence par fixer le format de sortie (`elf32-i386`) et le point
d'entrée (`kernel`).

La directive `PHDRS` définit trois segments de chargement : `text` (lecture +
exécution, flags 5), `rodata` (lecture seule, flags 4) et `data` (lecture +
écriture, flags 6). Ce sont les mêmes flags que ceux attendus par le chargeur
dans `loader.nasm`.

Dans `SECTIONS`, `. = 0x9000` donne l'adresse où le
kernel est chargé en mémoire. Chaque section est alignée sur 4 Ko
(`BLOCK(4K) : ALIGN(4K)`) et associée à son segment respectif. Le `.bss` est
rattaché au segment `data` : il occupe de la mémoire mais rien dans le fichier,
ce qui est normal pour des variables non initialisées.

## Conclusion

La compilation croisée nous donne le contrôle total sur la sortie du linker. Le
script de linkage `link.ld` produira toujours le même ELF, quel que soit
l'environnement de compilation.

Il reste un problème : le segment `.bss` n'est pas chargé par le
chargeur, donc les variables non initialisées ne seront pas à zéro au
démarrage. Ce sera le sujet d'un prochain article.

## Glossaire

**linkage** — Action de faire les liaisons

_C'est un mot franglais très moche. J'ai pris la mauvaise habitude de l'utiliser._

**PHDRS** — Program Headers

_Table des en-têtes de programme d'un fichier ELF. Chaque entrée décrit un
segment à charger en mémoire : adresse, taille, permissions, alignement._

**PT_LOAD** — Un type de programme header

_Indique au chargeur de charger le segment en mémoire. C'est le seul type de
header que le chargeur de BLONK! gère._

## Références

- [Code complet de BLONK! v0.0.15](https://github.com/lkdjiin/blonk/tree/v0.0.15)
- [GCC Cross-Compiler](https://wiki.osdev.org/GCC_Cross-Compiler)
- [PHDRS command](https://sourceware.org/binutils/docs/ld/PHDRS.html)
- [ELF specification](https://refspecs.linuxfoundation.org/elf/elf.pdf)


{% include serie_blonk.md %}
