---
layout: post
title: "Le code de chargement du fichier ELF"
date: 2026-12-02 8:00
comments: true
tags: [ blonk! ]
---

Dans le dernier article on a vu ce qui se cachait derrière le format ELF et
pourquoi on allait l'utiliser pour BLONK! Mais je n'avais pas eu la place de
montrer le code. Le voici.

Tout se passe dans le fichier `loader.nasm`. Vous pouvez [le trouver sur github](https://github.com/lkdjiin/blonk/tree/v0.0.11).

<!-- more -->

## Charger l'entête ELF

L'entête se trouve au début du fichier ELF et est situé dans le troisième
secteur du disque dur.  Comme il faudra charger plusieurs secteurs à plusieurs
endroits, j'ai fait une routine `read_sector`.  On réutilise `BOOT_ADDRESS`,
qui contient toujours le code du boot sector mais ne sert plus à rien.

{% highlight nasm %}
mov ax, BOOT_ADDRESS / 16
mov es, ax
xor bx, bx
mov cl, 3
call read_sector
{% endhighlight %}

## Point d'entrée

Trouver le point d'entrée du kernel est simple, on le lit au bon offset.
Ensuite on l'enregistre dans la variable `kernel_entry_point`.

{% highlight nasm %}
mov eax, [BOOT_ADDRESS + ELF_ENTRY_OFFSET]
mov [kernel_entry_point], eax
{% endhighlight %}

## Le segment exécutable

Trouver le segment exécutable et ses données est un peu plus exigeant.
`ELF_PHT` contient l'offset de la `Program Header Table`, la table qui contient
les descriptions des segments. À la première entrée dans la boucle `find_exec`
on est donc positionné sur la première description et on lit ses _flags_. Si le
bit 0 est allumé (`and eax, 1`) on a trouvé le segment exécutable et on saute à
l'extraction des données (`jnz .extract_data`). Sinon on avance à la prochaine
description et on recommence.

{% highlight nasm %}
mov bx, ELF_PHT
find_exec:
  mov eax, [es:bx+ELF_PHT_FLAGS_OFFSET]
  and eax, 1
  jnz .extract_data
  add bx, ELF_PHT_ENTRY_SIZE
  jmp find_exec
.extract_data:
  mov eax, [es:bx+ELF_PHT_START_OFFSET]
  mov [kernel_image_start], eax
  mov eax, [es:bx+ELF_PHT_ADDRESS_OFFSET]
  mov [kernel_address], eax
  mov eax, [es:bx+ELF_PHT_SIZE_OFFSET]
  mov [kernel_size], eax ; Inutilisé actuellement
{% endhighlight %}

## Trouver le code sur le disque

À l'étape précédente on a trouvé où est situé le code dans le fichier ELF.
Maintenant il faut calculer où il se trouve sur le disque dur.
La formule est un peu longue à expliquer, mais elle sera courte à coder.

On sait que `kernel_image_start` est toujours un multiple de 512 puisque le linker
aligne tous les segments sur 4 Ko par défaut.

- Sx : le secteur du disque à trouver, le 1er du kernel
- Se : 1er secteur du fichier ELF (codé en dur, c'est 3)
- So = `kernel_image_start` / 512, l'offset en secteur dans le fichier ELF
- Sx = So + Se

{% highlight nasm %}
mov eax, [kernel_image_start]
shr eax, 9 ; Division par 512
add eax, 3 ; Sx est trouvé
mov [kernel_start_sector], al ; On le sauvegarde
{% endhighlight %}

## Charger le kernel

Finalement on possède toutes les données utiles pour charger le kernel.

{% highlight nasm %}
mov eax, [kernel_address]
shr eax, 4 ; Division par 16 pour trouver le segment
mov es, ax
xor bx, bx
mov cl, [kernel_start_sector]
call read_sector
{% endhighlight %}

Il faudrait maintenant regarder la taille du kernel et charger les
autres secteurs si besoin. Mais actuellement on sait que le kernel
tient dans un seul secteur. Alors ça peut encore attendre…

## Lancer le kernel

Il ne reste plus qu'à plonger dans le kernel à la toute fin du fichier `loader.nasm`,
après être passé en mode protégé.

{% highlight nasm %}
jmp [kernel_entry_point]
{% endhighlight %}

## Conclusion

Voilà, le kernel n'est plus chargé à un emplacement codé en dur : c'est le
fichier ELF qui décide de l'adresse de chargement et du point d'entrée.
Le chargeur lit l'entête, trouve le segment exécutable, calcule son secteur sur
le disque et s'y rend. Pas si mal ;)
C'est vrai qu'on a un peu triché, surtout sur la taille ignorée, mais chaque
chose en son temps.


## Glossaire

**ELF** — Executable and Linkable Format

_Le format de fichier produit par gcc : code, données, symboles, sections._

## Références

- [Code complet de BLONK! v0.0.11](https://github.com/lkdjiin/blonk/tree/v0.0.11)
- [ELF](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format)


{% include serie_blonk.md %}
