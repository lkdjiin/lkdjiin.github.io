---
layout: post
title: "L'utilitaire make"
date: 2026-11-27 6:00
comments: true
tags: [ blonk! ]
---

Il est plus que temps d'automatiser l'assemblage, la compilation, le nettoyage,
etc… Pour cela j'utiliserai ce que je connais : make.

<!-- more -->

## Réorganisation du code

Mais avant de se lancer dans la mise au point d'un Makefile, je profite du fait
qu'il n'y aura pas de nouvelles fonctionnalités dans cette version pour
mieux organiser les sources et la carte mémoire de BLONK!

### L'état actuel

Le programme `boot` (source `boot.nasm`) est chargé à l'adresse 0x7c00 par le BIOS, qui lance aussi son exécution.
Ce code mesure 512 octets et ne pourra jamais être plus grand.

Le programme `message` (source `message.nasm`) est chargé à l'adresse 0x9000 par
`boot`, qui lance son exécution. Présent depuis quelque temps, il n'est là que
pour l'exemple et n'est pas destiné à perdurer. L'adresse 0x9000 est celle qui a
été choisie pour le kernel. Actuellement, si le programme `message` affiche un
message, il passe surtout en mode protégé !

### La nouvelle organisation

**boot : 0x7c00**

Il charge le loader de kernel en 0x600. Purement 16 bits.

**loader : 0x600**

L'adresse 0x600 est la première libre, et permettra d'étendre ce programme sur
plusieurs secteurs au besoin. Hybride 16/32 bits, il est responsable de :

1. Charger le kernel en 0x9000
2. Passer en mode protégé
3. Lancer le kernel

**kernel : 0x9000**

Pour quelques temps encore notre "kernel" se contente d'afficher le numéro de
version. Il est purement 32 bits.

Sur la clé USB :

| Secteur | Longueur | Fonction |
|---------|----------|----------|
| 1       | 1        | Boot     |
| 2       | 1        | Loader   |
| 3       | 1        | Kernel   |

### La nouvelle carte mémoire

| Début   | Fin     | Longueur | Fonction |
|---------|---------|----------|---------------------------------------|
|         | 0x8ffff |          | Stack 32 bits
|  0x9000 |  0x9200 | 512 o    | Kernel
|  0x7c00 |  0x7dff | 512 o    | Boot
|         |  0x7bff |          | Stack 16 bits
|   0x600 |   0x7ff | 512 o    | Chargeur de kernel
|   0x500 |   0x5ff | 256 o    | Données système

## Le nouveau code

### constants.nasm

{% highlight nasm %}
%ifndef CONSTANTS_NASM
%define CONSTANTS_NASM
BOOT_DRIVE     equ 0x500
LOADER_ADDRESS equ 0x600
BOOT_ADDRESS   equ 0x7c00
KERNEL_ADDRESS equ 0x9000
STACK_TOP      equ 0x90000
VIDEO_RAM      equ 0xb8000
%endif
{% endhighlight %}

Chaque source inclut `constants.nasm` en tête : les constantes remplacent les
nombres magiques et on les modifie à un seul endroit. `%ifndef` /
`%define` / `%endif` évitent la double définition si le fichier est inclus deux
fois.

### boot.nasm

[Voir le code complet.](https://github.com/lkdjiin/blonk/tree/v0.0.8)

{% highlight nasm %}
%include "constants.nasm"
{% endhighlight %}

Le travail de `boot` ne change pas, seule sa cible a bougé : il charge le loader
en 0x600 au lieu du programme de message en 0x9000. Le reste est identique à ce qu'on sait déjà
faire.

### loader.nasm

[Voir le code complet.](https://github.com/lkdjiin/blonk/tree/v0.0.8)

Le 3ème secteur de la clé USB/disque dur est le "kernel". C'est le rôle du
loader de le charger :

{% highlight nasm %}
; Réinitialisation du disque dur
drive_reset:
  mov ah, 0
  mov dl, [BOOT_DRIVE]
  int 0x13
  jc drive_reset
; Charger le kernel
; Il est situé dans le troisième secteur du disque dur.
mov ax, KERNEL_ADDRESS / 16
mov es, ax
xor bx, bx
mov ah, 0x02
mov al, 1
mov ch, 0
mov cl, 3
mov dh, 0
mov dl, [BOOT_DRIVE]
int 0x13
jc drive_reset
{% endhighlight %}

Comme `boot`, le loader remet lui-même les segments et la pile à zéro dès le
début. La suite est le passage en mode protégé, exactement comme dans
[l'article précédent](/blog/2026/10/08/le-mode-protege/).

### kernel.nasm

Le kernel est maintenant entièrement dédié à lui-même : on initialise les
registres nécessaires puis on affiche la version, exactement comme le faisait
la fin du `message.nasm` de [l'article précédent](/blog/2026/10/08/le-mode-protege/).

{% highlight nasm %}
%include "constants.nasm"

org KERNEL_ADDRESS
bits 32

; Afficher le numéro de version au centre de l'écran
mov ebx, VIDEO_RAM + 0x72a
mov byte [ebx], '0'
inc ebx
inc ebx
mov byte [ebx], '0'
inc ebx
inc ebx
mov byte [ebx], '8'

cli
hlt

times 512-($-$$) db 0
{% endhighlight %}

## Make

`make` permettra d'automatiser la construction de l'image disque de BLONK!
On écrit les règles de construction dans un fichier nommé `Makefile`.
Tout d'abord je veux ranger le code dans des dossiers :

    src
    ├── boot
    │   ├── boot.nasm
    │   └── loader.nasm
    ├── includes
    │   └── constants.nasm
    └── system
        └── kernel.nasm

Je veux aussi que les fichiers provisoires soient placés dans un dossier `build/` et
que l'image finale soit placée dans `release/`.

{% highlight make %}
AS = nasm
AFLAGS = -isrc/includes/ -f bin
MKDIR = mkdir -p

PATHB = build/
PATHR = release/
BIN = $(addprefix $(PATHB),boot.o loader.o kernel.o)
IMAGE = $(PATHR)blonk.image
RUN = qemu-system-i386
CLEANUP = rm -f

.PHONY: clean run

all: $(BIN) $(IMAGE)

$(PATHB)boot.o : src/boot/boot.nasm src/includes/constants.nasm | $(PATHB)
	$(AS) $(AFLAGS) -o $@ $<

$(PATHB)loader.o : src/boot/loader.nasm src/includes/constants.nasm | $(PATHB)
	$(AS) $(AFLAGS) -o $@ $<

$(PATHB)kernel.o : src/system/kernel.nasm src/includes/constants.nasm | $(PATHB)
	$(AS) $(AFLAGS) -o $@ $<

$(IMAGE): $(BIN) | $(PATHR)
	cat $(BIN) > $(IMAGE)
	@echo " "
	@ls -hog --time-style=long-iso $(IMAGE) | awk '{print "  ",$$NF,"*",$$3,"*",$$5}'
	@echo " "

$(PATHB) :
	$(MKDIR) $(PATHB)

$(PATHR) :
	$(MKDIR) $(PATHR)

run: $(IMAGE)
	$(RUN) -hda $(IMAGE)

clean :
	$(CLEANUP) $(PATHB)*.o
	$(CLEANUP) $(IMAGE)
{% endhighlight %}

Le Makefile se compose de variables puis de règles. Les variables `AS`,
`AFLAGS`, `PATHB`, … évitent de répéter la même chose partout ; `AFLAGS`
contient `-isrc/includes/` (chemin de recherche des `%include`) et `-f bin`
(binaire brut).

`all` est la cible par défaut : elle dépend des trois `.o` et de l'image.
Chaque `.o` dépend de sa source, mais aussi de `constants.nasm` : sinon,
modifier une constante ne relancerait pas la construction. Le `|` introduit
une dépendance dite "ordre seul" : elle garantit que `build/` existe avant
d'assembler, sans reconstruire le `.o` si le contenu du dossier change. C'est
elle qui rend le Makefile fiable depuis un dossier propre ou en parallèle
(`make -j`).

L'image est la somme des trois `.o` dans l'ordre — un secteur de 512
octets chacun, et l'ordre compte puisque c'est lui qui place les secteurs sur
le disque. Le `@` devant une commande affiche son résultat mais pas la commande
elle même.

`.PHONY` prévient make que `clean` et `run` ne sont pas
des fichiers mais de simples commandes.

- `make` : construit l'image
- `make clean` : supprime l'image et les fichiers intermédiaires
- `make run` : lance l'image dans Qemu (la construit au besoin)

## Glossaire

**Makefile** — Fichier contenant les règles pour make

_Une règle se compose d'une cible (le fichier à produire), de dépendances (les
fichiers dont elle a besoin) et d'une recette (les commandes à exécuter).
make compare les dates : si une dépendance
est plus récente que la cible, la recette est relancée ; si elle est absente,
make cherche une règle capable de la fabriquer._

## Références

- [Code complet de BLONK! v0.0.8](https://github.com/lkdjiin/blonk/tree/v0.0.8)
- [Documentation GNU make](https://www.gnu.org/software/make/manual/)
- [Make (wikipédia)](https://fr.wikipedia.org/wiki/Make)


{% include serie_blonk.md %}
