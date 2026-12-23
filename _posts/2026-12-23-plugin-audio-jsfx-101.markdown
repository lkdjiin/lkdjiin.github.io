---
layout: post
title: "Plugin audio JSFX 101"
date: 2026-12-23 7:00
comments: true
tags: [ jsfx ]
---

{% img center /images/plugin_guitar_tone.png %}

Dans cette courte série d'articles on va développer un plugin audio JSFX pour
REAPER. J'ai choisi quelque chose de simple : simuler des potards de volume et
de tonalité, comme ceux que l'on trouve dans une guitare électrique.

<!-- more -->

## Le plugin minimal

Pour commencer, je vous propose d'étudier le plus petit plugin JSFX auquel je
puisse penser, tout en ayant quand même un effet sur le son qu'on puisse
entendre : un atténuateur fixe. Autrement dit : on va simplement abaisser le
volume.

### Le code

Un plugin JSFX est un fichier texte qui sera compilé automatiquement par
REAPER.  Vous pouvez lui donner n'importe quelle extension, ou pas d'extension
du tout. Je vais le nommer `guitar_tone.jsfx` :

{% highlight c %}
desc: Guitar Tone

@sample
spl0 = spl0 * 0.5;
spl1 = spl1 * 0.5;
{% endhighlight %}

Au début (`desc: Guitar Tone`) on trouve le nom du plugin tel qu'il sera affiché
par REAPER. C'est important car c'est comme ça qu'on pourra trouver votre plugin
dans la liste des plugins.

Ensuite vient la section `@sample`. Dans cette section on mettra les traitements
qu'on devra faire pour chaque échantillon. Ici un échantillon (ou _sample_) ne
désigne pas un extrait sonore piqué dans une musique existante. C'est la valeur
discrète à un moment précis d'un signal numérique. On aura une valeur par canal :
un seul canal en mono, deux en stéréo, etc.

REAPER fournit les variables normalisées `spl0` (gauche) et `spl1` (droit).

- «normalisé» signifie entre 0 et 1
- le signal est stéréo, même si la piste vous semble mono

Ces variables sont en lecture **et** en écriture, comme
illustré ici avec `spl0 = spl0 * 0.5;`. À chaque échantillon on prend la valeur
fournie par REAPER, on la divise par deux, et on la réinjecte en sortie. Cela
va avoir pour effet de diminuer le volume du signal.  L'oreille humaine ne
perçoit pas le volume de manière linéaire, mais logarithmique (exponentielle).
Diviser par deux comme ici fait chuter le volume d'environ -6dB (vous n'aurez
pas la sensation que le volume a été divisé par deux, mais seulement qu'il est
moins fort).

### Lancement dans REAPER

{% img center /images/jsfx-101-01.png %}

On place le fichier texte dans le dossier `~/.config/REAPER/Effects/` et il
sera découvert automatiquement au prochain démarrage de REAPER. Je vous
conseille de ne pas placer vos plugins directement à la racine de
`~/.config/REAPER/Effects/`, mais dans un dossier spécial, comme par exemple
`~/.config/REAPER/Effects/tests/`.

Ensuite il n'y a plus qu'à le charger comme vous le feriez avec n'importe quel
autre plugin.


{% include serie_jsfx.md %}
