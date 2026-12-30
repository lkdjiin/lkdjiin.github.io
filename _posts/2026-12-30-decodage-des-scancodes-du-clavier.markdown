---
layout: post
title: "Décodage des scancodes du clavier"
date: 2026-12-30 6:00
comments: true
tags: [ blonk! ]
---


{% img center /images/blonk-019-01.png %}

On décode les codes de touche (_scancode_)  que nous envoie le clavier AZERTY. On se concentre
uniquement sur les 26 lettres minuscules, plus quelques symboles et signes de
ponctuation.

<!-- more -->

##  Déchiffrage des codes de touche

On ne lit qu'un octet à la fois. Les valeurs de 0 à 127 correspondent à des
touches enfoncées (_make code_). Celles de 128 à 255 indiquent des touches relachées (_break code_).
On ne s'intéresse qu'aux touches enfoncées. Chaque valeur correspond à une touche précise,
16 pour `a`, 20 pour `t`, 50 pour `,`, etc.
On ne gère pas les accents, je remplace simplement un `é` par un `e`. Toute touche
non gérée est remplacée par un `?`.

fichier src/includes/azerty.h
{% highlight c %}
// AZERTY keyboard
const unsigned char keymap[128] =
{
  0,
  '?',
  '&',
  'e',
  '"',
  '\'',
  '(',
  '-',
  'e',
  '_',
  'c', // 10
  'a',
  ')',
  '=',
  '?', // '\b'
  '?', // '\t'
  'a',
  'z',
  'e',
  'r',
  't', // 20
  'y',
  'u',
  'i',
  'o',
  'p',
  '^',
  '$',
  '\n',
  '?', /* 29   - Control */
  'q', // 30
  's',
  'd',
  'f',
  'g',
  'h',
  'j',
  'k',
  'l',
  'm',
  '%', // 40
  '`',
  '?', /* Left shift */
  '*',
  'w',
  'x',
  'c',
  'v',
  'b',
  'n',
  ',', // 50
  ';',
  ':',
  '!',
  '?', /* Right shift */
  '*',
  '?', /* Alt */
  ' ', /* Space bar */
  '?',/* Caps lock */
  '?',/* 59 - F1 key ... > */
  '?', // 60
  '?',
  '?',
  '?',
  '?',
  '?',
  '?',
  '?',
  '?',	/* < ... F10 */
  '?',	/* 69 - Num lock*/
  '?',	/* Scroll Lock */
  '?',	/* Home key */
  '?',	/* Up Arrow */
  '?',	/* Page Up */
  '-',
  '?',	/* Left Arrow */
  '?',
  '?',	/* Right Arrow */
  '+',
  '?',	/* 79 - End key*/
  '?',	/* Down Arrow */
  '?',	/* Page Down */
  '?',	/* Insert Key */
  '?',	/* Delete Key */
  '?',
  '?',
  '?',
  '?',	/* F11 Key */
  '?',	/* F12 Key */
  '?',	/* All other keys are undefined */
  // ...
};
{% endhighlight %}

## Affichage

fichier src/includes/keyboard.h
{% highlight c %}
#define KEYBOARD_STATUS_PORT 0x64
{% endhighlight %}

fichier src/drivers/keyboard.c
{% highlight c %}
#include "azerty.h"

void keyboard_handler_main(void)
{
  char ch[] = " ";
  uint8_t status = port_read_8(KEYBOARD_STATUS_PORT);

  if (!(status & 1)) { // Le buffer clavier est vide
    port_write_8(PIC1_COMMAND, 0x20); // Fin de l'interruption
    return;
  }

  uint8_t scan_code = port_read_8(KEYBOARD_DATA_PORT);
  port_write_8(PIC1_COMMAND, 0x20); // Fin de l'interruption

  if (scan_code > 127) {
    return;
  }
  ch[0] = keymap[(uint8_t)scan_code];
  print(ch);
}
{% endhighlight %}

Le gestionnaire clavier fait cinq choses :

1. **Vérifier le buffer** : on lit le registre de statut (port 0x64). Le bit 0 indique
   si le buffer de lecture contient des données. Si le bit est à 0, le buffer est vide :
   on envoie l'EOI (_End Of Interrupt_) et on retourne immédiatement.

2. **Lire le scancode** : on lit l'octet depuis le port 0x60, qui contient le scancode
   de la dernière touche enfoncée.

3. **Envoyer l'EOI** : on signale au PIC qu'on a fini de traiter l'interruption.

4. **Filtrer les _break codes_** : les valeurs supérieures à 127 correspondent au
   relâchement d'une touche. On les ignore.

5. **Traduire et afficher** : on utilise le scancode comme index dans le tableau `keymap`
   pour obtenir le caractère ASCII correspondant, puis on l'affiche à l'écran avec
   `print()`.

## Préservation des registres

{% highlight nasm %}
keyboard_handler:
  pusha
  mov ax, ds
  push eax
  mov ax, 0x10
  mov ds, ax
  mov es, ax
  mov fs, ax
  mov gs, ax
  call keyboard_handler_main
  pop eax
  mov ds, ax
  mov es, ax
  mov fs, ax
  mov gs, ax
  popa
  iretd
{% endhighlight %}

`pusha` sauvegarde les huit registres généraux (EAX, ECX, EDX, EBX, ESP, EBP, ESI,
EDI) sur la pile en une seule instruction. Le handler sauvegarde ensuite le registre
de segment DS : on le copie dans EAX, puis on le pousse sur la pile. Ensuite, on charge
`0x10` (le sélecteur du segment de données du kernel) dans DS, ES, FS et GS. Sans ça, le
code C utiliserait le segment de données du programme interrompu, ce qui causerait un
plantage. Même si à ce stade, BLONK! n'a pas encore d'espace
utilisateur.

On appelle `keyboard_handler_main` en C. À son retour, on restaure DS depuis la pile
(on le met dans tous les registres de segment), puis `popa` restaure les huit registres
généraux. Enfin, `iretd` restaure EIP, CS et EFLAGS (poussés automatiquement
sur la pile par le CPU) et retourne au programme interrompu.

## Conclusion

Le pilote clavier est désormais fonctionnel : on lit les scancodes, on les
traduit en caractères grâce à la table AZERTY, et on les affiche à l'écran. Les
26 lettres minuscules et les principaux signes de ponctuation sont gérés. Les
limitations restantes pourront être levées plus tard au cas où.

## Glossaire

**Make code** — Scancode d'appui

_Code envoyé par le contrôleur clavier quand une touche est enfoncée. Les
valeurs vont de 0 à 127._

**Break code** — Scancode de relâchement

_Code envoyé quand une touche est relâchée. C'est le make code plus 128 (ou
make code OR 0x80)._

**EOI** — End Of Interrupt

## Références

- [Code complet de BLONK! v0.0.19](https://github.com/lkdjiin/blonk/tree/v0.0.19)
- [Keyboard Input](https://wiki.osdev.org/Keyboard_Input)
- [PS/2 Keyboard](https://wiki.osdev.org/PS/2_Keyboard)


{% include serie_blonk.md %}
