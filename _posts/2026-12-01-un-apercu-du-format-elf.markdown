---
layout: post
title: "Un aperçu du format ELF"
date: 2026-12-01 8:00
comments: true
tags: [ blonk! ]
---

L'objectif est d'obtenir un minimum de compréhension du format ELF pour pouvoir
l'utiliser pour charger le kernel.

<!-- more -->

## Pourquoi le format ELF ?

Ou encore : pourquoi ne pas continuer à utiliser le format binaire, plat, vu
[la dernière fois](/blog/2026/11/30/le-kernel-en-c/) ?

1. ELF assure la séparation du code et des données. Bien que peu utile à ce
   stade de l'avancement de BLONK!, ce sera indispensable plus tard pour la
   sécurité.
1. Le point d'entrée du programme est dans l'entête. Ça évite de le coder en dur
   dans le kernel.
1. C'est le format que produit gcc, c'est le format attendu par le linker.
1. ELF est très flexible et embarque un tas de méta-données. Si on découvre un
   nouveau besoin pour BLONK! ça pourra être utile.
1. ELF permet la _relocation_ du code (choix de l'adresse au moment du lancement).
   Mais il est peu probable que BLONK! s'en serve.
1. ELF embarque des infos pour le debug. Pas sûr non plus que BLONK! s'en serve, mais sait-on jamais ?

Nul doute que ELF va nous être utile, mais il me semble quand même assez complexe.
Je vais employer une approche de bidouilleur. Apprendre le minimum de ce format
pour en tirer le strict nécessaire : charger le kernel actuel de BLONK! (qui ne
fait rien :D).


## Nouvelle compilation au format ELF

Ce qui change d'avec [l'article précédent](/blog/2026/11/30/le-kernel-en-c/)
c'est qu'on ne force pas le linker pour le format de sortie. Il produira donc du
ELF.

    gcc -ffreestanding -fno-pie -fno-asynchronous-unwind-tables -m32 -Wall -c src/system/kernel.c -o kernel.o
    ld -m elf_i386 -e kernel -Ttext 0x9000 -o kernel.elf kernel.o

On conserve l'option `-fno-asynchronous-unwind-tables` de l'article précédent.
Sans elle, gcc émettrait la section `.eh_frame` (des tables
qui servent aux exceptions et au débogage, dont BLONK! n'a pas besoin) et
le linker en ferait un troisième segment de programme inutile.

Le fichier pèse 4,6 Ko et son inspection à l'aide de `hexdump -C kernel.elf`
s'avère très instructive.  Voici les extraits les plus intéressants. D'abord
l'entête :

    00000000  7f 45 4c 46 01 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
    00000010  02 00 03 00 01 00 00 00  00 90 00 00 34 00 00 00  |............4...|
    00000020  2c 11 00 00 00 00 00 00  34 00 20 00 03 00 28 00  |,.......4. ...(.|
    00000030  06 00 05 00 01 00 00 00  00 00 00 00 00 80 00 00  |................|
    00000040  00 80 00 00 94 00 00 00  94 00 00 00 04 00 00 00  |................|
    00000050  00 10 00 00 01 00 00 00  00 10 00 00 00 90 00 00  |................|
    00000060  00 90 00 00 52 00 00 00  52 00 00 00 05 00 00 00  |....R...R.......|
    00000070  00 10 00 00 51 e5 74 64  00 00 00 00 00 00 00 00  |....Q.td........|
    00000080  00 00 00 00 00 00 00 00  00 00 00 00 06 00 00 00  |................|
    00000090  10 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
    000000a0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
    000000b0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|

Puis on reconnaît le programme qui démarre à l'offset 0x1000, soit 4 Ko :

    00001000  55 89 e5 83 ec 10 c7 45  fc 00 80 0b 00 8b 45 fc  |U......E......E.|
    00001010  05 2a 07 00 00 c6 00 30  8b 45 fc 05 2b 07 00 00  |.*.....0.E..+...|
    00001020  c6 00 03 8b 45 fc 05 2c  07 00 00 c6 00 30 8b 45  |....E..,.....0.E|
    00001030  fc 05 2d 07 00 00 c6 00  03 8b 45 fc 05 2e 07 00  |..-.......E.....|
    00001040  00 c6 00 39 8b 45 fc 05  2f 07 00 00 c6 00 03 90  |...9.E../.......|
    00001050  eb fd                                             |..|


## L'entête

Pour réaliser notre objectif il faut trouver dans l'entête :

- L'offset où réside le code dans le fichier. Ici c'est 0x1000 mais ça parait trop simple que ce
  soit toujours le cas ;)
- La taille du code. Il faut savoir combien de secteur on doit charger. Au besoin
  on pourra tricher pour une première version car on sait que kernel tient
  aujourd'hui dans un seul secteur.
- L'adresse mémoire où charger le code.
- L'adresse mémoire à laquelle commencer l'exécution. Là encore on pourrait tricher
  car aujourd'hui l'adresse de chargement et l'adresse d'exécution sont identiques.

À priori ce sera suffisant pour charger et lancer notre kernel actuel qui ne
fait rien. Tôt ou tard quelque chose d'autre viendra à manquer. On s'en occupera
le moment venu.

Les quatre premiers octets sont toujours 0x7f suivi de 'ELF'. Tout chargeur de
fichier ELF sérieux devrait s'assurer que c'est bien le cas. Mon chargeur n'est
pas sérieux ;) L'offset 0x18 est le point d'entrée du programme, l'adresse 32 bits
à laquelle le programme démarrera son exécution. Ici nous lisons `00 90 00 00`.
C'est une architecture _little endian_ et il faut donc inverser l'ordre des
octets. Ce qui nous donne bien l'adresse attendue, 0x00009000.

    00000000  7f 45 4c 46 01 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
    00000010  02 00 03 00 01 00 00 00  00 90 00 00 34 00 00 00  |............4...|

À partir de l'offset 0x34 de l'entête nous trouvons les
descriptions des segments du programme. Chaque description mesure 32 octets.
Voici les valeurs qui m'intéressent :

| Offset dans la description | Taille  | Fonction |
|----------------------------|---------|----------|
| 0x04                       | 32 bits | Offset du segment dans le fichier ELF. |
| 0x0c                       | 32 bits | Adresse mémoire où charger le segment. |
| 0x14                       | 32 bits | Taille en octet du segment. |
| 0x18                       | 32 bits | _Flags_ du segment. |

Les _flags_ sont au nombre de 3 :

- bit 0 allumé : segment exécutable
- bit 1 allumé : segment en écriture
- bit 2 allumé : segment en lecture

Regardons de près la première description de notre entête, contenue entre 0x34 et
0x54 :

    00000030  -- -- -- -- 01 00 00 00  00 00 00 00 00 80 00 00  |................|
    00000040  00 80 00 00 94 00 00 00  94 00 00 00 04 00 00 00  |................|
    00000050  00 10 00 00 -- -- -- --  -- -- -- -- -- -- -- --  |......... ......|

On en déduit ce qui suit, qu'il s'agit vraisemblablement de l'entête, et que
ça ne nous aide pas pour notre objectif :

- Offset dans fichier ELF : 0
- Adresse de chargement : 0x8000
- Taille en octets : 0x94
- Flags : 4, segment en lecture

Voyons ce que le segment suivant va nous dire, entre 0x54 et 0x74 :

    00000050  -- -- -- -- 01 00 00 00  00 10 00 00 00 90 00 00  |................|
    00000060  00 90 00 00 52 00 00 00  52 00 00 00 05 00 00 00  |....R...R.......|
    00000070  00 10 00 00 -- -- -- --  -- -- -- -- -- -- -- --  |......... ......|

- Offset dans fichier ELF : 0x1000
- Adresse de chargement : 0x9000
- Taille en octets : 0x52
- Flags : 5, segment en lecture et exécutable

C'est ce que je cherchais. Pas la peine de regarder les autres descriptions,
on a ce qu'il faut. On peut maintenant se lancer dans le codage. Mais ce
sera pour le prochain article, sinon celui-ci va devenir trop long.


## Glossaire

**ELF** — Executable and Linkable Format

_Le format de fichier produit par gcc : code, données, symboles, sections. C'est
ce que ld sait lire._

## Références

- [Code complet de BLONK! v0.0.10](https://github.com/lkdjiin/blonk/tree/v0.0.10)
- [ELF](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format)


{% include serie_blonk.md %}
