---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-21
updated: 2026-12-21
chapters: [2]
source: ["Analyse_Avancée_Pour_Ingénieurs_----_(I_Analyse_vectorielle).pdf"]
tags: [integrale-curviligne, courbe-parametree, travail, longueur-arc, orientation]
---

# 02 — Intégrales curvilignes

> [!info] Scope
> Chapitre 2 du livre (pp. 15-22) : intégrale d'un champ scalaire le long d'une courbe $\int_\Gamma f\,dl$ et d'un champ vectoriel (circulation, travail) $\int_\Gamma F\cdot dl$ (Déf. 2.1), longueur, courbes régulières par morceaux ; exemples 2.2-2.3. Calcul à maîtriser parfaitement : il revient dans les chapitres 3, 4 et 7.
> Prérequis : paramétrage de courbes, intégrales simples, [[01_Operateurs_Differentiels]]. La définition précise de « courbe simple régulière » est au chapitre 8 : [[08_Appendice_Topologie_Courbes_Surfaces]]. Suite : [[03_Champs_Derivant_Potentiel]]. Index : [[_MATH-203]].

## Intuition

> [!tip] Deux intégrales très différentes
> - **Scalaire $\int_\Gamma f\,dl$** : on « pèse » la courbe. Si $f$ est une densité linéique (kg/m), l'intégrale est la masse du fil. Avec $f\equiv1$ : la **longueur**. Aucune direction ne compte.
> - **Vectoriel $\int_\Gamma F\cdot dl$** : on additionne, pas à pas, la composante de $F$ **le long de la tangente**. Si $F$ est une force, c'est le **travail** ; si $F$ est une vitesse de fluide, c'est la **circulation**. Ici le **sens de parcours compte**.

> [!tip] D'où viennent les formules ?
> Un petit morceau de courbe entre $t$ et $t+dt$ est le petit vecteur $\gamma'(t)\,dt$. Sa longueur est $\|\gamma'(t)\|dt=:dl$ (élément d'arc). Donc
> - $\int f\,dl=\int f(\gamma)\,\|\gamma'\|\,dt$ (valeur $\times$ longueur du morceau),
> - $\int F\cdot dl=\int F(\gamma)\cdot\gamma'\,dt$ (produit scalaire de $F$ avec le petit vecteur déplacement).
> On remplace donc toute la courbe par un simple intégrale en $t$.

> [!tip] Travail et énergie
> Pour une particule de masse $m$ soumise à $F$ avec $F(\gamma(t))=m\gamma''(t)$ (Newton), le travail de $A$ à $B$ est
> $$\int_\Gamma F\cdot dl=\int_a^bm\gamma''\cdot\gamma'\,dt=\int_a^b\frac{d}{dt}\left(\tfrac m2\|\gamma'\|^2\right)dt=\tfrac m2\|\gamma'(b)\|^2-\tfrac m2\|\gamma'(a)\|^2,$$
> c'est-à-dire la **variation d'énergie cinétique** (Ex. 2.5). Le travail dépend a priori du chemin ; il n'en dépend pas pour un champ dérivant d'un potentiel ([[03_Champs_Derivant_Potentiel]]).

## Définitions & formules

**Définition 2.1.** $\Gamma\subset\mathbb R^n$ courbe simple régulière, paramétrée par $\gamma:[a,b]\to\Gamma$, $\gamma(t)=(\gamma_1(t),\dots,\gamma_n(t))$, $\gamma\in C^1$, $\gamma'(t)\neq0$ pour tout $t$, injective (sauf éventuellement $\gamma(a)=\gamma(b)$ pour une courbe fermée). Notation : $\gamma'=(\gamma_1',\dots,\gamma_n')$, $\|\gamma'\|=\sqrt{\sum_j\gamma_j'^2}$.

| | Intégrale scalaire | Intégrale vectorielle |
|---|---|---|
| Donnée | $f:\Gamma\to\mathbb R$ continue | $F:\Gamma\to\mathbb R^n$ continu |
| Définition | $\displaystyle\int_\Gamma f\,dl=\int_a^bf(\gamma(t))\,\Vert \gamma'(t)\Vert \,dt$ | $\displaystyle\int_\Gamma F\cdot dl=\int_a^bF(\gamma(t))\cdot\gamma'(t)\,dt=\int_a^b\sum_jF_j(\gamma)\gamma_j'\,dt$ |
| Résultat | nombre | nombre |
| Interprétation | masse d'un fil, longueur ($f\equiv1$) | travail, circulation |
| Changement d'orientation | **inchangé** | **change de signe** |
| Paramétrisation | indépendante | indépendante **au signe près** |

- **Courbe régulière par morceaux** (Déf. 2.1(iii)) : $\gamma:[a,b]\to\Gamma$ continue, avec $a=a_1<a_2<\dots<a_{N+1}=b$ et $\gamma'\in C([a_i,a_{i+1}])$ sur chaque morceau. Alors on **additionne** :
$$\int_\Gamma f\,dl=\sum_{i=1}^N\int_{a_i}^{a_{i+1}}f(\gamma)\|\gamma'\|\,dt,\qquad\int_\Gamma F\cdot dl=\sum_{i=1}^N\int_{a_i}^{a_{i+1}}F(\gamma)\cdot\gamma'\,dt.$$
  Typique : chemin « polygonal » (segment puis arc), bord d'un carré/triangle/secteur. Les coins sont autorisés (la tangente saute) ; les points anguleux sont donc des points de découpe.
- **Longueur** (Rem. 2.1(ii)) : $\operatorname{long}(\Gamma)=\int_\Gamma dl=\int_a^b\|\gamma'(t)\|\,dt$.
- **Indépendance de la paramétrisation** (Rem. 2.1(iii)) : pour deux paramétrisations de la même courbe, $\int f\,dl$ est identique ; $\int F\cdot dl$ est identique si elles parcourent $\Gamma$ dans le même sens, de signe opposé sinon : $\int_{-\Gamma}F\cdot dl=-\int_\Gamma F\cdot dl$.
- **Orientation** : une courbe orientée est la donnée de $\Gamma$ et d'un sens de parcours ; $\gamma(a)$ = départ, $\gamma(b)$ = arrivée. Pour un cercle, sens **trigonométrique** (anti-horaire) = $t\mapsto(\cos t,\sin t)$ croissant.
- **Formules de longueur utiles** (Ex. 2.1) :
  - graphe $y=f(x)$, $x\in[a,b]$ : $\gamma(t)=(t,f(t))$, $\operatorname{long}=\int_a^b\sqrt{1+f'(t)^2}\,dt$ ;
  - polaires $x=r(t)\cos t$, $y=r(t)\sin t$ : $\|\gamma'\|^2=r'^2+r^2$, $\operatorname{long}=\int_a^b\sqrt{r'(t)^2+r(t)^2}\,dt$.
- **Paramétrisations standard**

| Courbe | Paramétrisation | $\gamma'$ | $\Vert \gamma'\Vert $ |
|---|---|---|---|
| segment $A\to B$ | $A+t(B-A)$, $t\in[0,1]$ | $B-A$ | $\Vert B-A\Vert $ |
| graphe $y=g(x)$ | $(t,g(t))$ | $(1,g'(t))$ | $\sqrt{1+g'^2}$ |
| cercle rayon $R$ centre $(x_0,y_0)$ | $(x_0+R\cos t,\,y_0+R\sin t)$, $t\in[0,2\pi]$ | $R(-\sin t,\cos t)$ | $R$ |
| ellipse $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ | $(a\cos t,b\sin t)$ | $(-a\sin t,b\cos t)$ | $\sqrt{a^2\sin^2t+b^2\cos^2t}$ |
| hélice | $(R\cos t,R\sin t,ct)$ | $(-R\sin t,R\cos t,c)$ | $\sqrt{R^2+c^2}$ |

- **Paramétrisation par longueur d'arc** (Ex. 2.7*, hors programme d'examen) : on peut toujours reparamétrer pour avoir $\|\gamma'\|\equiv1$ (on pose $s=\eta(t)=\int_a^t\|\delta'\|$ et $\gamma=\delta\circ\eta^{-1}$) ; alors $dl=ds$ et $\operatorname{long}=b-a$.

## Méthode

**Calculer $\int_\Gamma f\,dl$**
1. Choisir une paramétrisation $\gamma:[a,b]\to\Gamma$ (adaptée à la géométrie : cercle $\to$ $\cos,\sin$ ; graphe $\to$ $(t,g(t))$).
2. Calculer $\gamma'(t)$ puis $\|\gamma'(t)\|$.
3. Substituer : $f(\gamma(t))\cdot\|\gamma'(t)\|$ ; simplifier.
4. Intégrer sur $[a,b]$. Le sens de parcours n'importe pas ; il faut seulement $a<b$.

**Calculer $\int_\Gamma F\cdot dl$**
1. Fixer l'**orientation** (sens donné par l'énoncé ; s'il n'est pas donné, choisir et le dire — le résultat change de signe si on inverse).
2. Paramétrer **dans ce sens** ; calculer $\gamma'(t)$.
3. Évaluer $F(\gamma(t))$ puis le produit scalaire $F(\gamma(t))\cdot\gamma'(t)$ (une fonction de $t$ seul).
4. Intégrer en $t$. Pas de norme à calculer : c'est l'avantage sur l'intégrale scalaire.

**Chemin par morceaux**
1. Découper aux coins : $\Gamma=\Gamma_1\cup\dots\cup\Gamma_N$, chacun paramétré **dans le sens de parcours**.
2. Calculer chaque intégrale puis **additionner**.
3. Pour parcourir un segment dans l'autre sens : $\gamma(t)=A+t(B-A)$ devient $B+t(A-B)$, ou changer le signe de l'intégrale.

**Raccourcis**
- $F\perp\gamma'$ partout (ex. $F$ radial sur un cercle) $\Rightarrow\int F\cdot dl=0$.
- $F=\operatorname{grad}\varphi$ : $\int_\Gamma F\cdot dl=\varphi(B)-\varphi(A)$ (chap. 3). Penser à le tester avant de calculer.
- $F$ constant sur segment : $F\cdot(B-A)$.
- Par symétrie, une intégrale scalaire $\int f\,dl$ sur un cercle peut se réduire à une longueur.

## Exemples

> [!example] Ex. 2.2 — Longueur du cercle unité
> $\gamma(t)=(\cos t,\sin t)$, $t\in[0,2\pi]$. $\gamma'(t)=(-\sin t,\cos t)$, $\|\gamma'\|=\sqrt{\sin^2t+\cos^2t}=1$. Donc $\operatorname{long}=\int_0^{2\pi}1\,dt=2\pi$.

> [!example] Ex. 2.3(i) — Intégrale scalaire sur une parabole
> $f(x,y)=\sqrt{x^2+4y^2}$, $\Gamma=\{2y=x^2,\ x\in[0,1]\}$. Paramétrisation $\gamma(t)=(t,t^2/2)$, $t\in[0,1]$ ; $\gamma'=(1,t)$, $\|\gamma'\|=\sqrt{1+t^2}$.
> $f(\gamma(t))=\sqrt{t^2+4\cdot t^4/4}=\sqrt{t^2+t^4}=t\sqrt{1+t^2}$ (car $t\ge0$).
> $$\int_\Gamma f\,dl=\int_0^1t\sqrt{1+t^2}\cdot\sqrt{1+t^2}\,dt=\int_0^1t(1+t^2)\,dt=\tfrac12+\tfrac14=\tfrac34.$$

> [!example] Ex. 2.3(ii) — Intégrale vectorielle sur une chaînette
> $F(x,y)=(x^2,0)$, $\Gamma=\{y=\cosh x,\ x\in[0,1]\}$ (parcourue de gauche à droite). $\gamma(t)=(t,\cosh t)$, $\gamma'=(1,\sinh t)$.
> $F(\gamma)\cdot\gamma'=(t^2,0)\cdot(1,\sinh t)=t^2$, donc $\int_\Gamma F\cdot dl=\int_0^1t^2\,dt=\tfrac13$.
> Remarque : seule la composante $F_1$ compte car $F_2=0$ ; le résultat ne dépend que de la projection de $\Gamma$ sur l'axe $x$, ici $[0,1]$, donc $\int_0^1x^2dx$.

> [!example] Ex. 2.2 (corrigé) — Même champ, trois chemins différents
> $F(x,y)=(xy,\ y^2-x)$.
> **$\Gamma_1$ : segment $(t,t)$, $t\in[0,1]$.** $\gamma'=(1,1)$, $F(\gamma)=(t^2,t^2-t)$ : produit scalaire $2t^2-t$, intégrale $\tfrac23-\tfrac12=\tfrac16$.
> **$\Gamma_2$ : $(t,e^t)$, $t\in[0,1]$.** $\gamma'=(1,e^t)$, $F(\gamma)=(te^t,\,e^{2t}-t)$ ; produit : $te^t+e^{3t}-te^t=e^{3t}$ ; intégrale $\frac{e^3-1}3$.
> **$\Gamma_3$ : $(\sqrt t,t^2)$, $t\in[1,2]$.** $\gamma'=\left(\frac1{2\sqrt t},2t\right)$, $F(\gamma)=(t^{5/2},\,t^4-\sqrt t)$ ; produit : $\frac{t^2}2+2t^5-2t^{3/2}$ ; $\int_1^2=\frac76+21-\frac45(4\sqrt2-1)=\frac{689}{30}-\frac{16\sqrt2}{5}$.
> Les trois chemins ont des extrémités et des résultats différents : ici $F$ n'est pas un gradient ($\partial_xF_2=-1\ne x=\partial_yF_1$).

> [!example] Ex. 2.3 (corrigé) — Orientation et symétrie
> (i) $F(x,y,z)=(x,z,y)$ sur le cercle $x^2+y^2=1$, $z=0$. $\gamma(t)=(\cos t,\sin t,0)$, $t\in[0,2\pi]$ ; $F(\gamma)=(\cos t,0,\sin t)$, $\gamma'=(-\sin t,\cos t,0)$ ; produit : $-\sin t\cos t$ ; $\int_0^{2\pi}-\sin t\cos t\,dt=-\tfrac12\left[\sin^2t\right]_0^{2\pi}=0$. Comme le résultat est $0$, le sens de parcours ne change rien ici (en général il change le signe).
> (ii) $F=(x,y,z)$, $\Gamma:\ y=e^x,\ z=x,\ x\in[0,1]$. $\gamma(t)=(t,e^t,t)$, $\gamma'=(1,e^t,1)$ ; produit $=t+e^{2t}+t=2t+e^{2t}$ ; $\int_0^1=1+\frac{e^2-1}2=\frac{1+e^2}2$.
> Contrôle par potentiel : $F=\operatorname{grad}\frac{\|x\|^2}2$, donc $\int=\frac12\left(\|B\|^2-\|A\|^2\right)$ avec $A=(0,1,0)$, $B=(1,e,1)$ : $\frac12(2+e^2-1)=\frac{1+e^2}2$ ✓.

> [!example] Chemin par morceaux : bord d'un triangle
> $F(x,y)=(-y,x)$ sur le bord $\Gamma$ du triangle de sommets $O=(0,0)$, $A=(1,0)$, $B=(0,1)$ parcouru $O\to A\to B\to O$.
> $\Gamma_1$ : $(t,0)$, $t\in[0,1]$ ; $F=(0,t)$, $\gamma'=(1,0)$ ; produit $0$.
> $\Gamma_2$ : $(1-t,t)$, $t\in[0,1]$ ; $F=(-t,1-t)$, $\gamma'=(-1,1)$ ; produit $t+1-t=1$ ; intégrale $1$.
> $\Gamma_3$ : $(0,1-t)$, $t\in[0,1]$ ; $F=(-(1-t),0)$, $\gamma'=(0,-1)$ ; produit $0$.
> Total $=1$ ($=2\times$ aire du triangle, voir [[04_Theoreme_De_Green]] : $\operatorname{rot}F=2$, aire $\frac12$). Dans l'autre sens, on obtient $-1$.

> [!example] Travail = variation d'énergie cinétique (Ex. 2.5)
> Soit $\gamma:[a,b]\to\Gamma$ avec $\gamma(a)=A$, $\gamma(b)=B$ et $F(\gamma(t))=m\gamma''(t)$. Alors $\int_\Gamma F\cdot dl=m\int_a^b\gamma''\cdot\gamma'\,dt$. Comme $\frac d{dt}\frac12\|\gamma'\|^2=\gamma''\cdot\gamma'$, on obtient $\frac m2\|\gamma'(b)\|^2-\frac m2\|\gamma'(a)\|^2$ : le travail ne dépend que des vitesses en $A$ et en $B$.

## Réflexes QCM

- Scalaire ou vectoriel ? S'il y a un point (produit scalaire) $F\cdot dl$ : intégrale vectorielle, **signe dépend de l'orientation** ; sinon $f\,dl$ : toujours positive si $f\ge0$.
- $\int_\Gamma f\,dl\ge0$ si $f\ge0$ ; $\left|\int_\Gamma F\cdot dl\right|\le\max\|F\|\cdot\operatorname{long}(\Gamma)$.
- Inverser le sens : $\int_{-\Gamma}F\cdot dl=-\int_\Gamma F\cdot dl$ ; $\int_{-\Gamma}f\,dl=\int_\Gamma f\,dl$.
- Intervalle de $t$ : toujours $a<b$ ; pour inverser le sens, changer la paramétrisation, pas l'ordre des bornes (sauf en connaissance de cause).
- $\int_\Gamma dl=\operatorname{long}(\Gamma)$ : cercle de rayon $R$ $\to2\pi R$ ; segment $\to\|B-A\|$ ; hélice $\to\sqrt{R^2+c^2}(b-a)$.
- Cercle, $F=(-y,x)$ : $\oint F\cdot dl=2\pi R^2$ (sens trigo) ; $F=(x,y)$ ou $F$ radial : $0$.
- Si $F=\operatorname{grad}\varphi$ : le résultat ne dépend que des extrémités, $\varphi(B)-\varphi(A)$. Réciproquement, deux chemins de mêmes extrémités donnant des résultats différents $\Rightarrow F$ n'est **pas** un gradient.
- Une paramétrisation « plus rapide » ($t\mapsto2t$) ne change pas l'intégrale ; une paramétrisation à contre-sens change le signe de $\int F\cdot dl$.

## Pièges

> [!warning] À éviter
> - **Oublier $\|\gamma'\|$** dans l'intégrale scalaire, ou l'ajouter dans l'intégrale vectorielle (là on a le produit scalaire $F\cdot\gamma'$, pas la norme).
> - **Mauvais sens de parcours** : signe faux. Si l'énoncé ne précise pas, annoncer le choix.
> - **Mauvais $f(\gamma(t))$** : substituer **toutes** les variables ($x=\gamma_1(t)$, $y=\gamma_2(t)$, ...).
> - Simplifier $\sqrt{t^2}$ en $t$ sans vérifier le signe ($=|t|$).
> - **Courbe par morceaux** : intégrer comme si $\gamma'$ était continue ; chaque morceau doit être paramétré **dans le bon sens** et on additionne.
> - Paramétrisation non injective ou $\gamma'=0$ (on repasse deux fois sur la courbe, on compte deux fois) : $[0,4\pi]$ pour un cercle double le résultat.
> - Longueur d'arc d'un graphe : $\sqrt{1+f'^2}$ (pas $1+f'^2$).
> - Confondre $\int F\cdot dl$ (nombre) avec $F$ (champ) ; ne pas oublier les bornes de $t$ (pas celles de $x$).

## Liens

- Précédent : [[01_Operateurs_Differentiels]] (gradient, rotationnel).
- Suivant : [[03_Champs_Derivant_Potentiel]] (indépendance du chemin, potentiel), [[04_Theoreme_De_Green]] (circulation sur courbe fermée du plan).
- Définition rigoureuse de courbe simple régulière : [[08_Appendice_Topologie_Courbes_Surfaces]].
- Index : [[_MATH-203]].
