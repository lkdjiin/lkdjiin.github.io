---
layout: post
title: "Plugin audio JSFX 102"
date: 2026-12-23 8:00
comments: true
tags: [ jsfx ]
---

{% img center /images/jsfx-102-01.png %}

L'objectif est à présent de pouvoir faire varier le volume en temps réel avec un _slider_,
élément de base de l'UI des pluging JSFX.

<!-- more -->


## Un slider de volume

{% highlight c %}
slider1:volume=1<0,1,0.01>Volume
{% endhighlight %}

Les différentes composantes de la déclaration du _slider_ de volume :

- `slider1` : La référence interne pour REAPER. On pourra créer jusqu'à 256 sliders.
- `volume` : Un nom alternatif à utiliser dans notre code (il sera plus clair d'utiliser volume que slider1).
- `1` : La valeur par défaut du slider.
- `<0,1,0.01>` : L'étendue du slider `<minimum,maximum,incrément>`.
- `Volume` : Le nom affiché dans l'UI.

### Volume linéaire

On place la déclaration des sliders juste après la description.

{% highlight c %}
desc: Guitar Tone

slider1:volume=1<0,1,0.01>Volume

@sample
spl0 = spl0 * volume;
spl1 = spl1 * volume;
{% endhighlight %}

Pour retrouver la même baisse de volume que dans l'article précédent (`spl0 *
0.5`) il faudra positioner le slider à mi-course.

### Exponentiel

Avec cette implémentation, notre volume baisse de manière linéaire. Autrement dit :
tourner le potard de X % fait chuter l'amplitude de X %. Sur le graphique suivant
on voit que le gain est à moitié quand le potard est lui aussi à moitié :

{% img center /images/jsfx-102-volume-lineaire.png %}

Mais l'oreille humaine perçoit le volume logarithmiquement plutôt que linéairement.
C'est pourquoi on conseille souvent d'utiliser des potards logarithmiques pour
contrôler le volume d'une guitare, et non pas des potards linéaires. Le graphique
suivant montre un potard logarithmique. On remarque comme le volume chute beaucoup plus vite :

{% img center /images/jsfx-102-volume-exp.png %}

On peut obtenir une bonne approximation d'un potard logarithmique en utilisant
les puissances :

{% highlight c %}
desc: Guitar Tone

slider1:volume=1<0,1,0.01>Volume

@sample
spl0 = spl0 * (volume ^ 2);
spl1 = spl1 * (volume ^ 2);
{% endhighlight %}

Vous pouvez expérimenter avec différentes valeurs, entre `volume ^ 1.2` et
`volume ^ 3`, pour trouver celle qui vous convient.

### @slider : une nouvelle section

Ça me donne l'occasion de parler de la section `@slider`. Dans le code
précédent `volume ^ 2` est calculé à chaque échantillon. Donc 48000 fois par
seconde si vous travaillez en 48 kHz. Le code placé dans la section `@slider`
n'est joué que lorsque les sliders sont modifiés. C'est une petite optimisation
qui ne coûte rien :

{% highlight c %}
desc: Guitar Tone

slider1:volume=1<0,1,0.01>Volume

@slider
gain = volume ^ 2;

@sample
spl0 = spl0 * gain;
spl1 = spl1 * gain;
{% endhighlight %}

### Linéaire ou exponentiel ?

D'après mon expérience c'est plus ou moins une moitié des guitares électriques qui
a des potards de volume linéaires, et l'autre moitié qui a des potards
logarithmiques. Ma préférence va plutôt vers le potard linéaire, mais c'est
très personel et ça dépend de toute la chaîne de matériel qu'on utilise.

Dans la suite de cette série d'articles, je me contenterai de la version avec
volume linéaire.


{% include serie_jsfx.md %}
