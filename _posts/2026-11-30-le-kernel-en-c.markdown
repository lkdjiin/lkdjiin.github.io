---
layout: post
title: "Le kernel en C"
date: 2026-11-30 8:00
comments: true
tags: [ blonk! ]
---

Compiler du C en 16 bits aujourd'hui pose tout un tas de problèmes. Donc toute
la partie 16 bits restera en assembleur. Par contre, pour la partie 32 bits on
privilégiera le langage C, pour écrire plus vite.

<!-- more -->

## Réécrire kernel.nasm en kernel.c

Fichier src/system/kernel.c

{% highlight c %}
#define VGA  0xb8000
#define CYAN 3

void kernel(void)
{
  char *video_ptr = (char*)VGA;

  video_ptr[1834] = '0';
  video_ptr[1835] = CYAN;
  video_ptr[1836] = '0';
  video_ptr[1837] = CYAN;
  video_ptr[1838] = '9';
  video_ptr[1839] = CYAN;

  for(;;);
}
{% endhighlight %}

## Compiler, pas si simple

En assembleur la vie était simple. On indique dans la source que le programme
tournera à l'adresse 0x9000, que c'est du 32 bits. L'assembleur produit le code machine. On charge ce
code machine en 0x9000. Ça fonctionne.

Mais mon compilateur C, gcc, tout comme le votre, a été construit pour produire des
binaires pour le système sur lequel il s'exécute. Je suis sur un Linux 64 bits,
donc gcc produira un binaire 64 bits au format ELF :

    gcc -Wall -c src/system/kernel.c -o kernel.o

{% highlight bash %}
readelf -h kernel.o | head -3
En-tête ELF:
  Magique:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
  Classe:                            ELF64
{% endhighlight %}

On ne veut pas produire du code 64 bits pour Linux, pour Windows, ou pour MacOS.
On veut produire du code 32 bits pour BLONK! Et malheureusement mon compilateur
n'est pas fait pour ça. La vraie solution viendra plus tard avec la compilation
d'une version spéciale de gcc et de sa boite à outils. Pour l'instant on va s'en
sortir en trichant un peu, et en essayant de plier gcc et le format ELF à notre
volonté.

    gcc -ffreestanding -fno-pie -fno-asynchronous-unwind-tables -m32 -Wall -c src/system/kernel.c -o kernel.o

- `-ffreestanding` : le programme est "autonome".  gcc ne supposera pas que la libc est là, ni ses
  fonctions habituelles comme `printf` ou `memcpy`, et n'ajoutera pas de code
  de démarrage du système (crt0).
- `-fno-pie` : "position independent executable". Par défaut, les
  distributions Linux compilent des binaires déplaçables en mémoire au
  chargement, pour des raisons de sécurité. Ici on veut au contraire un code à
  adresses fixes, qui sera chargé à l'adresse 0x9000.
- `-fno-asynchronous-unwind-tables` : évite d'émettre des trucs
  utilisés pour le débugage.
- `-m32` : produire du code 32 bits

{% highlight bash %}
objdump -t kernel.o

kernel.o:     format de fichier elf32-i386

SYMBOL TABLE:
00000000 l    df *ABS*	00000000 kernel.c
00000000 g     F .text	00000052 kernel
{% endhighlight %}

`objdump -t` affiche la table des symboles. La première ligne correspond au
fichier source : le `l` signifie _local_, `df` _debug file_ et `*ABS*` que le
symbole est absolu. Elle ne sert qu'au débugage. La dernière ligne est notre
fonction : `00000000` est son décalage dans la section (0, car rien n'est
encore "relié"), `g` signifie _global_ (visible de l'extérieur), `F` _function_,
`.text` est la section où elle se trouve, `00000052` sa taille en octets
(0x52 = 82) et `kernel` son nom. Les adresses relatives seront résolues plus
tard par le linker.

{% highlight bash %}
objdump --disassemble --disassembler-options intel kernel.o

kernel.o:     format de fichier elf32-i386


Déassemblage de la section .text :

00000000 <kernel>:
   0:	55                   	push   ebp
   1:	89 e5                	mov    ebp,esp
   3:	83 ec 10             	sub    esp,0x10
   6:	c7 45 fc 00 80 0b 00 	mov    DWORD PTR [ebp-0x4],0xb8000
   d:	8b 45 fc             	mov    eax,DWORD PTR [ebp-0x4]
  10:	05 2a 07 00 00       	add    eax,0x72a
  15:	c6 00 30             	mov    BYTE PTR [eax],0x30
  18:	8b 45 fc             	mov    eax,DWORD PTR [ebp-0x4]
  1b:	05 2b 07 00 00       	add    eax,0x72b
  20:	c6 00 03             	mov    BYTE PTR [eax],0x3
  23:	8b 45 fc             	mov    eax,DWORD PTR [ebp-0x4]
  26:	05 2c 07 00 00       	add    eax,0x72c
  2b:	c6 00 30             	mov    BYTE PTR [eax],0x30
  2e:	8b 45 fc             	mov    eax,DWORD PTR [ebp-0x4]
  31:	05 2d 07 00 00       	add    eax,0x72d
  36:	c6 00 03             	mov    BYTE PTR [eax],0x3
  39:	8b 45 fc             	mov    eax,DWORD PTR [ebp-0x4]
  3c:	05 2e 07 00 00       	add    eax,0x72e
  41:	c6 00 39             	mov    BYTE PTR [eax],0x39
  44:	8b 45 fc             	mov    eax,DWORD PTR [ebp-0x4]
  47:	05 2f 07 00 00       	add    eax,0x72f
  4c:	c6 00 03             	mov    BYTE PTR [eax],0x3
  4f:	90                   	nop
  50:	eb fd                	jmp    4f <kernel+0x4f>
{% endhighlight %}

On reconnaît d'abord le prologue de fonction : `push ebp` sauvegarde l'ancien
pointeur de base, `mov ebp,esp` en établit un nouveau et `sub esp,0x10` réserve
16 octets sur la pile pour la variable locale `video_ptr`. Ensuite tout
correspond ligne à ligne au C : 0xb8000 est rangé dans la variable (à
l'emplacement `[ebp-0x4]`), puis pour chaque caractère on recharge cette
adresse, on ajoute l'offset (0x72a = 1834, la 12ème ligne, 38ème colonne) et on
y écrit l'octet ('0' vaut 0x30, '9' 0x39, la couleur CYAN vaut 3). gcc relit la
variable depuis la pile à chaque fois : c'est le prix de l'absence
d'optimisation, on verra plus tard que `-O` donne du code bien plus court.
Enfin `nop` puis `jmp 4f`, qui saute sur lui-même : c'est la boucle infinie
`for(;;);`.

Grâce au désassemblage ci-dessus et au dump hexa ci-dessous on voit que le
code commence en 0x34 et continue jusqu'en 0x85. On aimerait plutôt qu'il
commence au début.

{% highlight bash %}
xxd kernel.o | head
00000000: 7f45 4c46 0101 0100 0000 0000 0000 0000  .ELF............
00000010: 0100 0300 0100 0000 0000 0000 0000 0000  ................
00000020: 3801 0000 0000 0000 3400 0000 0000 2800  8.......4.....(.
00000030: 0900 0800 5589 e583 ec10 c745 fc00 800b  ....U......E....
00000040: 008b 45fc 052a 0700 00c6 0030 8b45 fc05  ..E..*.....0.E..
00000050: 2b07 0000 c600 038b 45fc 052c 0700 00c6  +.......E..,....
00000060: 0030 8b45 fc05 2d07 0000 c600 038b 45fc  .0.E..-.......E.
00000070: 052e 0700 00c6 0039 8b45 fc05 2f07 0000  .......9.E../...
00000080: c600 0390 ebfd 0047 4343 3a20 2855 6275  .......GCC: (Ubu
{% endhighlight %}

Comme on doit de toute manière utiliser le _linker_, profitons-en pour essayer
d'en faire un fichier binaire plat, comme le faisait nasm. Par "plat" j'entend : sans entêtes et sans rien d'autre que le code.

    ld -m elf_i386 --oformat binary -e kernel -Ttext 0x9000 -o kernel.bin kernel.o

- `-m elf_i386` : l'objet d'entrée est au format ELF 32 bits, comme on l'a vu
  avec `objdump`.
- `--oformat binary` : la sortie est un binaire brut, exactement comme ce que
  produisait nasm. Plus d'en-tête ELF, plus de table des symboles.
- `-e kernel` : le point d'entrée, c'est-à-dire le label par lequel
  l'exécution doit commencer : notre fonction `kernel`.
- `-Ttext 0x9000` : l'adresse à laquelle le code sera chargé, le
  même 0x9000 que l'`org` nasm d'avant.

De cette manière le programme "remonte" à l'offset 0 :

{% highlight bash %}
xxd kernel.bin
00000000: 5589 e583 ec10 c745 fc00 800b 008b 45fc  U......E......E.
00000010: 052a 0700 00c6 0030 8b45 fc05 2b07 0000  .*.....0.E..+...
00000020: c600 038b 45fc 052c 0700 00c6 0030 8b45  ....E..,.....0.E
00000030: fc05 2d07 0000 c600 038b 45fc 052e 0700  ..-.......E.....
00000040: 00c6 0039 8b45 fc05 2f07 0000 c600 0390  ...9.E../.......
00000050: ebfd                                     ..
{% endhighlight %}

Le fichier mesure 82 octets (0x52) : cette fois on obtient seulement le programme
et rien de plus.

Il ne reste plus qu'à adapter le Makefile. Voici ce qui change :

{% highlight make %}
BIN = $(addprefix $(PATHB),boot.o loader.o kernel.bin)

# kernel.c remplace kernel.nasm
$(PATHB)kernel.bin : $(SRCS)kernel.c | $(PATHB)
	gcc -ffreestanding -fno-pie -fno-asynchronous-unwind-tables -m32 -Wall -c $< -o $(PATHB)kernel.o
	ld -m elf_i386 --oformat binary -e kernel -Ttext 0x9000 -o $@ $(PATHB)kernel.o

clean :
	$(CLEANUP) $(PATHB)*.o
	$(CLEANUP) $(PATHB)*.bin
	$(CLEANUP) $(IMAGE)
{% endhighlight %}

## Glossaire

**crt0** — _C runtime 0_

_Le code de démarrage qui précède `main()` dans un programme "classique" : il
prépare la pile, les variables globales et la libc. C'est le système
d'exploitation qui le fournit, BLONK! n'en a pas besoin._

**ELF** — Executable and Linkable Format

_Le format de fichier produit par gcc : code, données, symboles, sections._

**Freestanding** — environnement autonome

_Un environnement C sans bibliothèque ni système d'exploitation, celui d'un
kernel. Pas de libc, pas de code de démarrage._

**Linker** — éditeur de liens

_Le programme (`ld`) qui lie entre eux les fichiers objets et produit l'exécutable. Ici
il transforme l'ELF de gcc en binaire brut et fixe l'adresse de chargement du
kernel._

## Références

- [Code complet de BLONK! v0.0.9](https://github.com/lkdjiin/blonk/tree/v0.0.9)
- [Options de génération de code (GCC)](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html)
- [Documentation GNU ld](https://sourceware.org/binutils/docs/ld/)
- [Executable and Linkable Format](https://fr.wikipedia.org/wiki/Executable_and_Linkable_Format)


{% include serie_blonk.md %}
