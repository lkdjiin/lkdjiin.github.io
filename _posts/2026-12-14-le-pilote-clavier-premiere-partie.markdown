---
layout: post
title: "Le pilote clavier (première partie)"
date: 2026-12-14 8:00
comments: true
tags: [ blonk! ]
---

Le PIC est remappé, l'IDT est chargée, les interruptions sont activées. Il est
temps de connecter le premier périphérique : le clavier.

<!-- more -->

## L'IRQ du clavier

Le clavier est connecté à l'IRQ1. Le PIC remappe cette IRQ au
vecteur 0x21. Quand une touche est pressée, le contrôleur clavier
envoie un signal sur la ligne IRQ1, le PIC transmet l'interruption au processeur,
et celui-ci cherche l'entrée 0x21 dans l'IDT.

Mais il y a un problème : on ne peut pas écrire le gestionnaire du clavier
directement en C. Quand le processeur reçoit une interruption, il pousse sur
la pile les registres EFLAGS, CS et EIP, puis saute à l'adresse du gestionnaire. Il faut
un petit bout d'assembleur pour faire la transition vers le C, et surtout pour
exécuter `iretd` à la fin afin de restaurer ces registres.


## Les gestionnaires en assembleur

fichier src/system/kernal.nasm
{% highlight nasm %}
bits 32

global load_idt
global keyboard_handler
global spurious_handler
extern keyboard_handler_main

; ----------------------------------------------------------------------
keyboard_handler:
  ; FIXME Il faudra sauvegarder les registres avant l'appel, et les
  ; restaurer après. On peut faire sans pour cette étape.
  call keyboard_handler_main
  iretd

; ----------------------------------------------------------------------
; Il est important de ne rien faire, même pas un _acknowledgement_.
; Voir https://wiki.osdev.org/8259_PIC#Spurious_IRQs
spurious_handler:
  iretd
{% endhighlight %}

Le `keyboard_handler` est le point d'entrée en assembleur. Il appelle le
gestionnaire C (`keyboard_handler_main`) puis exécute `iretd` pour retourner au
programme interrompu.

Le `spurious_handler` gère les interruptions simulées : des faux positifs
du PIC qui ne correspondent à aucun vrai événement. La
bonne attitude est de ne rien faire, pas même d'envoyer un EOI. Un simple
`iretd` suffit.

## Lire le scancode

Quand on appuie sur une touche, le contrôleur clavier place un _scancode_ dans
le port 0x60. Le scancode est un numéro qui identifie la touche (et si c'est
un appui ou un relâchement). Pour l'instant on se contente de lire ce scancode
(pour satisfaire le clavier)
et d'afficher un `*`. La traduction en caractères sera pour plus tard.

Il faut d'abord ajouter `port_read_8`, la contrepartie de `port_write_8`.

fichier src/includes/ports.h
{% highlight c %}
uint8_t port_read_8(uint16_t);
void port_write_8(uint16_t, uint8_t);
{% endhighlight %}

fichier src/drivers/ports.c
{% highlight c %}
uint8_t port_read_8(uint16_t port)
{
  uint8_t result;
  asm volatile ("in %%dx, %%al" : "=a" (result) : "d" (port));
  return result;
}
{% endhighlight %}

L'instruction `in` lit un octet depuis le port dont l'adresse est dans `dx`.
Le `volatile` empêche le compilateur de supprimer ou modifier l'appel à sa guise.

## Le pilote clavier

fichier src/includes/keyboard.h
{% highlight c %}
#ifndef BLONK_KEYBOARD_H
#define BLONK_KEYBOARD_H

#include "ports.h"
#include "console.h"

#define KEYBOARD_DATA_PORT   0x60

void keyboard_init(void);

#endif //!BLONK_KEYBOARD_H
{% endhighlight %}

fichier src/drivers/keyboard.c
{% highlight c %}
#include "keyboard.h"

void keyboard_init(void)
{
  // Activer l'IRQ1
  port_write_8(PIC1_DATA, 0b11111101);
}

void keyboard_handler_main(void)
{
  [[maybe_unused]] uint8_t scan_code = port_read_8(KEYBOARD_DATA_PORT);

  print("*");

  // Fin de l'interruption
  port_write_8(PIC1_COMMAND, 0x20);
}
{% endhighlight %}

`keyboard_init` active l'IRQ1 sur le PIC1. Le masque précédent était
`0xff` (tout désactivé). En écrivant `0b11111101`, on n'active que IRQ1 (bit #1
à 0) et on laisse tout le reste désactivé.

`keyboard_handler_main` fait trois choses :
1. Il lit le scancode depuis le port 0x60 : `port_read_8(KEYBOARD_DATA_PORT)`.
2. Il affiche `*` à l'écran.
3. Il envoie un _End of Interrupt_ (EOI) au PIC maître : le mot `0x20` sur le port
   `PIC1_COMMAND`. C'est obligatoire, sans EOI le PIC ne transmet plus
   aucune interruption.

## On connecte le tout

Il faut enregistrer le gestionnaire du clavier dans l'IDT et ajouter les gestionnaires
des interruptions simulées. On complète la fonction `idt_init` de l'étape précédente :

fichier src/system/idt.c
{% highlight c %}
void idt_init(void)
{
  idt_set_entry(0x21, (uint32_t)keyboard_handler);
  idt_set_entry(0x27, (uint32_t)spurious_handler);
  idt_set_entry(0x2f, (uint32_t)spurious_handler);
  // ...
}
{% endhighlight %}

On enregistre trois entrées :
- **0x21** — le gestionnaire du clavier (IRQ 1 + offset 0x20 du PIC maître)
- **0x27** — IRQ 7 spurious (PIC1)
- **0x2f** — IRQ 15 spurious (PIC2)

### Les fausses interruptions

Nommées _spurious IRQ_ en anglais : c'est un principe de conception de l'architecture x86.

1. Le PIC dit au CPU qu'il y a une IRQ.
2. Le CPU répond ok
3. Le CPU attend que le PIC envoie le numéro de l'IRQ
4. Le CPU peut alors rediriger l'exécution du code au traitement de l'IRQ

Mais si l'IRQ disparait (quelque soit la raison) entre les étapes 2 et 3, le CPU attendra indéfiniment.
Pour répondre à ce problème le PIC envoie une fausse interruption.

### Le kernel

fichier src/system/kernel.c
{% highlight c %}
#include "kernel.h"

void kernel(void)
{
  idt_init();
  keyboard_init();
  cls();
  puts("BLONK! 0.0.18");
  // ...
}
{% endhighlight %}

fichier src/includes/kernel.h
{% highlight c %}
#include "console.h"
#include "idt.h"
#include "keyboard.h"
{% endhighlight %}

### le Makefile

fichier Makefile
{% highlight make %}
$(PATHB)keyboard.o : $(SRCD)keyboard.c $(SRCI)keyboard.h | $(PATHB)
	$(CC) $(CFLAGS) -c $< -o $(PATHB)keyboard.o

$(PATHB)kernel.elf : $(PATHB)kernel.o $(PATHB)console.o $(PATHB)ports.o $(PATHB)idt.o $(PATHB)kernal.o $(PATHB)keyboard.o
	$(LINK) -T src/link.ld -o $@ $(PATHB)kernel.o $(PATHB)console.o $(PATHB)ports.o $(PATHB)idt.o $(PATHB)kernal.o $(PATHB)keyboard.o
{% endhighlight %}

## Note sur la taille du kernel

La taille du code du kernel étant passée au-dessus de 1 Ko, j'ai du modifier
le nombre de secteurs chargés pour chaque segment dans le loader :

fichier src/boot/loader.nasm
{% highlight nasm %}
read_sector:
  ...
  mov al, 3    ; 3 secteurs FIXME hack provisoire
  ...
{% endhighlight %}

Il devient de plus en plus urgent de mettre en place une solution définitive à ce
problème.

## Vérification

    make clean && make run

On tape sur le clavier. Plusieurs `*` apparaîssent à chaque appui de touche. Le kernel
réagit au matériel \o/

### Pourquoi plusieurs * par touche

L'appui d'une touche provoque l'envoi d'un _make code_, et le relâchement de cette
touche envoie un _break code_. De plus, certaines touches ont des codes composés.

## Conclusion

On a franchi un cap : BLONK! gère désormais les interruptions matérielles. Le
PIC transmet les signaux, l'IDT les dispatche, et le pilote clavier les traite.
Pour l'instant le gestionnaire affiche juste `*`, quelle que soit la touche.
L'étape suivante sera de traduire le scancode en caractère ASCII.

## Glossaire

**IRQ** — Interrupt Request

_Signal envoyé par un périphérique au PIC pour demander l'attention du
processeur._

**Scancode** — Code de touche

_Numéro envoyé par le contrôleur clavier quand une touche est pressée ou
relâchée. Chaque touche a un scancode unique._

**EOI** — End of Interrupt

_Mot envoyé au PIC pour lui signaler qu'on a fini de traiter l'interruption.
Sans EOI le PIC ne transmet plus aucune interruption._

## Références

- [Code complet de BLONK! v0.0.18](https://github.com/lkdjiin/blonk/tree/v0.0.18)
- [Keyboard Input](https://wiki.osdev.org/Keyboard_Input)
- [IRQ](https://wiki.osdev.org/IRQ)
- [Writing My Own Keyboard Driver](https://dev.to/frosnerd/writing-my-own-keyboard-driver-16kh)
- [Spurious IRQ](https://wiki.osdev.org/8259_PIC#Spurious_IRQs)


{% include serie_blonk.md %}
