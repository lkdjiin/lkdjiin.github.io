---
layout: post
title: "L'IDT : Interrupt Descriptor Table"
date: 2026-12-12 6:00
comments: true
tags: [ blonk! ]
---

L'étape précédente a initialisé le PIC et masquée toutes les interruptions. Le
processeur est prêt à en recevoir, mais il ne sait pas où aller quand une
interruption se produit. On va lui fournir une table de répartition : l'_Interrupt
Descriptor Table_ (IDT).

<!-- more -->

## Le rôle de l'IDT

Quand une interruption survient (matérielle ou logicielle), le processeur
utilise le numéro de l'interruption comme index dans l'IDT. Chaque entrée de la
table est un _gate descriptor_ : un descripteur de 8 octets qui indique
l'adresse du gestionnaire à exécuter, le segment de code à utiliser, et le type
d'interruption.

L'IDT peut contenir jusqu'à 256 entrées.


## Le format d'une entrée

Chaque entrée fait 8 octets, organisés comme suit :

    0x00  low_offset    (2 octets)  bits 0-15 de l'adresse du gestionnaire
    0x02  selector      (2 octets)  sélecteur de segment de code (0x08)
    0x04  always0       (1 octet)   toujours 0
    0x05  flags         (1 octet)   type et attributs
    0x06  high_offset   (2 octets)  bits 16-31 de l'adresse du gestionnaire

Le _selector_ vaut `0x08` car c'est le sélecteur du segment de code du kernel dans notre GDT.
C'est d'ailleurs le seul qu'on ait actuellement. Les `flags` vaudront `0x8e` : un gate d'interruption
32 bits, présent et du kernel (on dit aussi _ring 0_).

fichier src/includes/idt.h
{% highlight c %}
#ifndef BLONK_IDT_H
#define BLONK_IDT_H

#include "ports.h"

#define IDT_SIZE 256

typedef struct {
  uint16_t low_offset;
  uint16_t selector;
  uint8_t always0;
  uint8_t flags;
  uint16_t high_offset;
} __attribute__((packed)) idt_entry_t;

typedef struct {
  uint16_t limit;
  uint32_t base;
} __attribute__((packed)) idtr_t;

void idt_init(void);
extern void load_idt(idtr_t*);

#endif // !BLONK_IDT_H
{% endhighlight %}

`idt_entry_t` est la structure d'une entrée. `__attribute__((packed))` demande
à gcc de ne pas ajouter de padding : les 8 octets doivent être contigus en
mémoire.

`idtr_t` est le registre IDT : un `limit` de 16 bits (taille de la table - 1)
et une `base` de 32 bits (adresse de la table en mémoire). On le charge avec
l'instruction `lidt`.


## L'assembleur : `load_idt`

On ne peut pas charger le registre IDT depuis le C. Il faut un petit
bout d'assembleur.

fichier src/system/kernal.nasm
{% highlight nasm %}
bits 32

global load_idt

load_idt:
  mov edx, [esp + 4]
  lidt [edx]
  sti
  ret
{% endhighlight %}

La fonction prend un pointeur vers `idtr_t` sur la pile (l'argument C est à
`[esp + 4]`), le met dans `edx`, puis exécute `lidt` pour charger le registre.
`sti` active les interruptions : à partir de maintenant le processeur réagira
aux signaux du PIC. `ret` retourne au code C qui a appelé `load_idt`.

Le fichier est appelé `kernal.nasm` et non pas `kernel.nasm` pour éviter le
clash de nom avec deux fichiers objets `kernel.o`. _(C'est un peu moche mais ça
me rappelle le Commodore 64 :D)_
On ajoute la compilation de `kernal.nasm` au Makefile.

fichier Makefile
{% highlight make %}
A32FLAGS = -isrc/includes/ -f elf32

$(PATHB)kernal.o : $(SRCS)kernal.nasm $(SRCI)constants.nasm | $(PATHB)
	$(AS) $(A32FLAGS) -o $@ $<

$(PATHB)kernel.elf : $(PATHB)kernel.o $(PATHB)console.o $(PATHB)ports.o $(PATHB)idt.o $(PATHB)kernal.o
	$(LINK) -T src/link.ld -o $@ $(PATHB)kernel.o $(PATHB)console.o $(PATHB)ports.o $(PATHB)idt.o $(PATHB)kernal.o
{% endhighlight %}


## Remplir et charger la table

fichier src/system/idt.c
{% highlight c %}
#include "idt.h"

__attribute__((aligned(0x10))) idt_entry_t idt[IDT_SIZE];


[[maybe_unused]] static void idt_set_entry(int n, uint32_t handler)
{
  idt[n].low_offset = handler & 0xffff;
  idt[n].selector = 0x08;
  idt[n].always0 = 0;
  idt[n].flags = 0x8e;
  idt[n].high_offset = (handler & 0xffff0000) >> 16;
}


void idt_init(void)
{
  // Initialisation de la reprogrammation des deux PIC
  port_write_8(PIC1_COMMAND, 0x11);
  port_write_8(PIC2_COMMAND, 0x11);
  // Nouveaux vecteurs
  port_write_8(PIC1_DATA, 0x20);
  port_write_8(PIC2_DATA, 0x28);
  // Relier le second PIC au premier en cascade
  port_write_8(PIC1_DATA, 0x04);
  port_write_8(PIC2_DATA, 0x02);
  // Mode x86
  port_write_8(PIC1_DATA, 1);
  port_write_8(PIC2_DATA, 1);
  // Masquer les interruptions
  port_write_8(PIC1_DATA, 0xff);
  port_write_8(PIC2_DATA, 0xff);

  // Remplir la table IDT
  idtr_t idtr;
  idtr.limit = sizeof(idt_entry_t) * IDT_SIZE - 1;
  idtr.base = (uint32_t)idt;
  load_idt(&idtr);
}
{% endhighlight %}

Quelques points à noter :

- `__attribute__((aligned(0x10)))` aligne la table sur 16 octets, parce que c'est ce que veut le processeur.
- `idt_set_entry` reçoit le numéro de vecteur et l'adresse du gestionnaire sous
  forme d'entier 32 bits. Elle découpe cette adresse en deux moitiés de 16
  bits (`low_offset` et `high_offset`). On s'en servira dans le prochain article
  pour enregistrer le gestionnaire d'interruption du clavier.
- `idtr.limit` vaut `sizeof(idt_entry_t) * 256 - 1` : 2047 octets. C'est la
  taille de la table moins 1, car le processeur attend un offset de fin.


## Vérification

    make clean && make run

Le kernel démarre normalement. Le `sti` s'exécute, mais comme toutes les IRQ
sont encore masquées par le PIC, rien ne se passe. Pas grave, au contraire même,
la table est chargée sans planter.


## Conclusion

Avec l'IDT en place, on a 256 entrées prêtes à accueillir des gestionnaires d'interruptions.
Dans le prochain article on verra enfin comment détecter la frappe d'une touche du clavier.


## Glossaire

**IDT** — Interrupt Descriptor Table

_Table de 256 entrées que le processeur utilise pour répartir les
interruptions. Chaque entrée contient l'adresse d'un gestionnaire._

**ISR** — Interrupt Service Routine

_Fonction exécutée en réponse à une interruption. C'est le fameux gestionnaire qu'on
enregistre dans l'IDT._

**Gate descriptor** — Descripteur de porte

_Structure de 8 octets dans l'IDT qui décrit comment le processeur doit
appeler le gestionnaire : adresse, segment, type de privilège._

**lidt** — Load Interrupt Descriptor Table

_Instruction x86 qui charge le registre IDT avec le contenu d'une structure
idtr_t. C'est l'équivalent de `lgdt` pour la GDT._

## Références

- [Code complet de BLONK! v0.0.17](https://github.com/lkdjiin/blonk/tree/v0.0.17)
- [IDT](https://wiki.osdev.org/IDT)
- [Interrupt Descriptor Table](https://wiki.osdev.org/Interrupt_Descriptor_Table)


{% include serie_blonk.md %}
