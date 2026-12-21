---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-21
updated: 2026-12-21
chapters: [7]
source: ["Analyse_Avancée_Pour_Ingénieurs_----_(I_Analyse_vectorielle).pdf"]
tags: [stokes, rotationnel, circulation, flux, orientation, surface, bord, regle-main-droite]
---

# 07 — Théorème de Stokes

> [!info] Scope
> Chapitre 7 du livre (pp. 85-102) : Théorème 7.1 (Stokes), rappel sur le bord et l'orientation induite, Exemple 7.2 (sphère, demi-sphère, cylindre), Exemples 7.3-7.4 (vérifications). Les exercices 7.1-7.10 du livre sont à faire plus tard avec le livre ; ici on garde la théorie, la méthode et des cas résolus.
> **Examinable** : calculer le flux de $\operatorname{rot}F$ et la circulation sur $\partial\Sigma$, choisir la surface la plus simple, orientation, cas $\partial\Sigma=\emptyset$.
> **Prérequis** : [[01_Operateurs_Differentiels]] (rotationnel), [[02_Integrales_Curvilignes]] (circulation), [[05_Integrales_De_Surface]] (flux, $\sigma_u\wedge\sigma_v$), [[04_Theoreme_De_Green]] (cas plan), [[08_Appendice_Topologie_Courbes_Surfaces]] (bord, orientabilité). Index : [[_MATH-203]].

## Intuition

> [!tip] Le rotationnel mesure la rotation locale, Stokes les additionne
> $\operatorname{rot}F$ en un point = « vitesse de rotation » (tourbillon) du champ autour de ce point. Si on met une petite roue à aubes dans un fluide de champ de vitesse $F$, elle tourne d'autant plus vite que $\operatorname{rot}F\cdot\nu$ est grand ($\nu$ = axe de la roue).
> Recouvrons une surface $\Sigma$ de milliers de petites roues. À l'intérieur, la circulation de chaque petit contour est annulée par celle du voisin (on parcourt chaque arête commune **deux fois en sens opposés**). Il ne reste que la circulation le long du bord $\partial\Sigma$.
> **Stokes : (somme des tourbillons à travers $\Sigma$) = (circulation le long du bord).**

> [!tip] Stokes = Green en 3D
> Si $\Sigma$ est plane dans $\{z=0\}$ avec $\nu=e_3$, alors $\operatorname{rot}F\cdot e_3=\partial_xF_2-\partial_yF_1$ : on retrouve exactement Green ([[04_Theoreme_De_Green]]). Stokes est Green pour une surface « gauchie » dans l'espace.

> [!tip] Deux conséquences immédiates à connaître
> 1. **Surface fermée** (sphère, tore, cube, ...) : $\partial\Sigma=\emptyset$, donc $\iint_\Sigma\operatorname{rot}F\cdot ds=0$ (circulation sur l'ensemble vide).
> 2. **Deux surfaces, même bord** (même courbe, même sens) : $\iint_{\Sigma_1}\operatorname{rot}F\cdot ds=\iint_{\Sigma_2}\operatorname{rot}F\cdot ds$. On remplace donc une surface compliquée par une plus simple (disque plat). Cela revient à dire que le flux de $\operatorname{rot}F$ sur la surface fermée $\Sigma_1\cup(-\Sigma_2)$ est nul, cohérent avec $\operatorname{div}\operatorname{rot}F=0$ ([[06_Theoreme_De_La_Divergence]]).

> [!tip] Règle de la main droite (orientation compatible)
> Normale $\nu$ et sens de parcours de $\partial\Sigma$ sont liés : **pouce dans le sens de $\nu$, les doigts se referment dans le sens de parcours du bord.** Équivalent du livre (Rem. 8.14 (ii)) : un observateur qui marche sur $\partial\Sigma$, la tête dans le sens de $\nu$, a la surface **à sa gauche**.
> Changer $\nu$ en $-\nu$ change le sens du bord ET le signe des deux membres : l'égalité reste vraie.

## Définitions & formules

### Théorème 7.1 (Stokes)

Soit $\Sigma\subset\mathbb R^3$ une surface **régulière par morceaux et orientable**, et $F=(F_1,F_2,F_3)$ avec $F_i\in C^1$ sur un **ouvert contenant $\Sigma\cup\partial\Sigma$**. Alors
$$\iint_\Sigma \operatorname{rot}F\cdot ds=\oint_{\partial\Sigma}F\cdot dl .$$
Hypothèses à vérifier : $F$ de classe $C^1$ **partout** sur et autour de la surface (pas de singularité de $F$ sur $\Sigma$), $\Sigma$ orientable, $\partial\Sigma$ orienté de façon compatible avec $\nu$.

Rappel : $\operatorname{rot}F=\nabla\wedge F=\begin{pmatrix}\partial_yF_3-\partial_zF_2\\ \partial_zF_1-\partial_xF_3\\ \partial_xF_2-\partial_yF_1\end{pmatrix}$ ; $F_i\in C^1$ est exactement ce qu'il faut pour que $\operatorname{rot}F$ soit continu.

### Calcul des deux membres (Rappel du livre p. 86)

Soit $\sigma=\sigma(u,v):A\to\Sigma$ une paramétrisation, $A\subset\mathbb R^2$ de bord $\partial A$ courbe simple fermée.

| Objet | Formule |
|---|---|
| Normale induite | $\sigma_u\wedge\sigma_v$ (normale unité $\nu=\sigma_u\wedge\sigma_v/\Vert\sigma_u\wedge\sigma_v\Vert$) |
| Flux du rotationnel | $\iint_\Sigma\operatorname{rot}F\cdot ds=\iint_A\operatorname{rot}F(\sigma(u,v))\cdot(\sigma_u\wedge\sigma_v)\,du\,dv$ |
| Bord | $\partial\Sigma=\sigma(\partial A)$, **en retirant** les morceaux parcourus deux fois en sens opposés et les points |
| Sens de parcours de $\partial\Sigma$ | celui induit par $\sigma$ : on parcourt $\partial A$ **positivement** (antihoraire dans le plan $(u,v)$) |
| Circulation | $\oint_{\partial\Sigma}F\cdot dl=\sum_i\pm\int F(\gamma_i(t))\cdot\gamma_i'(t)\,dt$ ; signe $-$ si le morceau est parcouru à paramètre décroissant |

> [!warning] Pas de $\Vert\sigma_u\wedge\sigma_v\Vert$ dans le flux vectoriel
> $ds=\nu\,d\sigma=(\sigma_u\wedge\sigma_v)\,du\,dv$ : on met le vecteur $\sigma_u\wedge\sigma_v$ **non normalisé**. Le résultat est le même que $\iint(\operatorname{rot}F\cdot\nu)\,d\sigma$ avec $d\sigma=\Vert\sigma_u\wedge\sigma_v\Vert\,du\,dv$.

### Surfaces types (Exemple 7.2, avec les conventions du livre)

Convention sphérique du livre : $\sigma(\theta,\varphi)=(\cos\theta\sin\varphi,\ \sin\theta\sin\varphi,\ \cos\varphi)$ avec $\theta\in(0,2\pi)$ = **angle azimutal** (autour de $Oz$) et $\varphi\in(0,\pi)$ = **angle polaire** (depuis $Oz$). Attention : c'est l'inverse de la convention « physique ».

| Surface | Paramétrisation | $\sigma_a\wedge\sigma_b$ | Bord $\partial\Sigma$ et sens induit |
|---|---|---|---|
| Sphère unité | $\sigma(\theta,\varphi)$, $A=(0,2\pi)\times(0,\pi)$ | $-\sin\varphi\,\sigma(\theta,\varphi)$ : normale **intérieure** | $\partial\Sigma=\emptyset$ (les 4 côtés de $\partial A$ s'annulent ou sont des points) |
| Demi-sphère $z\ge0$ | idem, $A=(0,2\pi)\times(0,\pi/2)$ | $-\sin\varphi\,\sigma$ (intérieure) | cercle $x^2+y^2=1,z=0$ parcouru **négativement** ($\theta:2\pi\to0$) |
| Demi-sphère $z\ge0$ (graphe) | $\tilde\sigma(x,y)=(x,y,\sqrt{1-x^2-y^2})$, $B$ = disque unité | $(-f_x,-f_y,1)$, normale vers le haut | même cercle, **positivement** (et $\tilde\sigma\notin C^1(\overline B)$ mais pas de problème ici) |
| Cylindre $0\le z\le1$ | $\sigma(\theta,z)=(\cos\theta,\sin\theta,z)$, $A=(0,2\pi)\times(0,1)$ | $(\cos\theta,\sin\theta,0)$ : **extérieure** | $\Gamma_0$ ($z=0$) **positif** ; $\Gamma_1$ ($z=1$) **négatif** |

Les deux versions de la demi-sphère montrent que **le sens du bord dépend de la paramétrisation** (donc de la normale), pas de la surface seule : normale intérieure (vers le bas au sommet) donne bord horaire vu d'en haut, normale vers le haut donne bord antihoraire.

## Méthode

> [!tip] Recette complète « vérifier / calculer avec Stokes »
> 1. **Choisir** : calculer le flux (côté surface) ou la circulation (côté bord), selon le plus simple. Si on peut remplacer $\Sigma$ par une surface plus simple de même bord, le faire.
> 2. Calculer $\operatorname{rot}F$ (déterminant, ne pas se tromper de signe sur la composante en $e_2$).
> 3. **Côté surface** : paramétrer $\Sigma$ (graphe, cylindrique, sphérique, $\dots$), calculer $\sigma_u\wedge\sigma_v$, puis $\iint_A\operatorname{rot}F(\sigma)\cdot(\sigma_u\wedge\sigma_v)\,du\,dv$.
> 4. **Côté bord** : écrire les 4 côtés de $\partial A$ (rectangle $A$) ou $\partial A$ entier, calculer $\sigma$ sur chacun avec le sens de $\partial A$ positif, éliminer les côtés qui se compensent ($\Gamma_4=-\Gamma_2$) et les côtés dégénérés (points). Il reste $\partial\Sigma$ avec son sens induit.
> 5. Circulation : $\int_{\partial\Sigma}F\cdot dl=\pm\int F(\gamma(t))\cdot\gamma'(t)\,dt$ avec $-$ si $t$ décroît.
> 6. **Vérifier la cohérence** : règle de la main droite entre $\nu=\sigma_u\wedge\sigma_v$ et le sens trouvé ; les deux nombres doivent être égaux.

> [!tip] Remplacer la surface par une plus simple
> Pour une surface $\Sigma$ de bord $\Gamma$ (courbe fermée) donnée : prendre le disque / la région plane $D$ qui s'appuie sur $\Gamma$, avec la normale compatible avec le sens de $\Gamma$ (main droite). Alors $\iint_\Sigma\operatorname{rot}F\cdot ds=\iint_D\operatorname{rot}F\cdot\nu\,d\sigma$, souvent un simple $\text{aire}\times\text{constante}$.

> [!tip] Orientation sans paramétrisation (pour les QCM)
> Normale vers le haut ($\nu_z>0$) $\Rightarrow$ bord antihoraire vu d'en haut ; normale vers le bas $\Rightarrow$ bord horaire. Normale extérieure d'un cylindre : appliquer la main droite point par point (pouce $=\nu$).

## Exemples

> [!example] Exemple 7.3 — cône, vérification complète
> $F(x,y,z)=(z,x,y)$, $\Sigma=\{z^2=x^2+y^2,\ 0<z<1\}$.
> **Rotationnel.** $\operatorname{rot}F=(\partial_yF_3-\partial_zF_2,\ \partial_zF_1-\partial_xF_3,\ \partial_xF_2-\partial_yF_1)=(1-0,\ 1-0,\ 1-0)=(1,1,1)$.
> **Flux.** $\sigma(\theta,z)=(z\cos\theta,z\sin\theta,z)$, $A=(0,2\pi)\times(0,1)$.
> $\sigma_\theta=(-z\sin\theta,z\cos\theta,0)$, $\sigma_z=(\cos\theta,\sin\theta,1)$, donc
> $\sigma_\theta\wedge\sigma_z=(z\cos\theta,\ z\sin\theta,\ -z\sin^2\theta-z\cos^2\theta)=(z\cos\theta,z\sin\theta,-z)$.
> $\iint\operatorname{rot}F\cdot ds=\int_0^{2\pi}\!\!\int_0^1(z\cos\theta+z\sin\theta-z)\,dz\,d\theta=-2\pi\int_0^1z\,dz=-\pi$ (les termes en $\cos\theta,\sin\theta$ s'intègrent à $0$).
> **Bord.** $\sigma(\partial A)=\Gamma_1\cup\Gamma_2\cup\Gamma_3\cup\Gamma_4$ avec $\Gamma_1=\{(0,0,0)\}$ (point, $z=0$), $\Gamma_2=\sigma(2\pi,z)=(z,0,z)$ ($z:0\to1$), $\Gamma_4=\sigma(0,z)=(z,0,z)$ ($z:1\to0$) $=-\Gamma_2$ (la « couture » du cône, parcourue deux fois), $\Gamma_3=\sigma(\theta,1)=(\cos\theta,\sin\theta,1)$ avec $\theta:2\pi\to0$.
> Donc $\partial\Sigma=\Gamma_3$, parcouru **négativement**. $\gamma_3'=(-\sin\theta,\cos\theta,0)$, $F(\gamma_3)=(1,\cos\theta,\sin\theta)$ :
> $\oint F\cdot dl=-\int_0^{2\pi}(-\sin\theta+\cos^2\theta)\,d\theta=-\pi$. **Les deux valent $-\pi$.**
> Contrôle main droite : $\nu=(z\cos\theta,z\sin\theta,-z)$ pointe vers le bas et l'extérieur ; pouce vers le bas, les doigts tournent dans le sens horaire vu d'en haut : cohérent avec $\Gamma_3$ négatif.

> [!example] Variante de 7.3 — même bord, surface plus simple (disque)
> Le bord de l'exemple 7.3 est le cercle $\{x^2+y^2=1,\ z=1\}$ parcouru horairement vu d'en haut. Prenons le disque $D=\{x^2+y^2\le1,\ z=1\}$ avec la normale qui donne ce sens : main droite, doigts horaires vus d'en haut $\Rightarrow$ pouce vers le bas, $\nu=(0,0,-1)$.
> $\iint_D\operatorname{rot}F\cdot\nu\,d\sigma=\iint_D(1,1,1)\cdot(0,0,-1)\,d\sigma=-\text{aire}(D)=-\pi$.
> Même résultat que le cône en une ligne : c'est la puissance du « changer de surface » (aire $\times$ constante).

> [!example] Exemple 7.4 — demi-sphère inférieure, résultat nul
> $F=(0,0,y^2)$, $\Sigma=\{x^2+y^2+z^2=1,\ z\le0\}$.
> $\operatorname{rot}F=(\partial_y(y^2)-0,\ 0-\partial_x(y^2),\ 0)=(2y,0,0)$.
> $\sigma(\theta,\varphi)=(\cos\theta\sin\varphi,\sin\theta\sin\varphi,\cos\varphi)$, $A=(0,2\pi)\times(\pi/2,\pi)$, $\sigma_\theta\wedge\sigma_\varphi=-\sin\varphi\,\sigma$.
> $\operatorname{rot}F(\sigma)=(2\sin\theta\sin\varphi,0,0)$ donc
> $\operatorname{rot}F\cdot(\sigma_\theta\wedge\sigma_\varphi)=-\sin\varphi\cdot2\sin\theta\sin\varphi\cdot\cos\theta\sin\varphi=-2\sin\theta\cos\theta\sin^3\varphi$.
> $\int_0^{2\pi}\sin\theta\cos\theta\,d\theta=0$, donc le flux vaut $0$.
> **Bord** : côtés $\Gamma_1=\sigma(\theta,\pi/2)=(\cos\theta,\sin\theta,0)$ ($\theta:0\to2\pi$), $\Gamma_2=(\sin\varphi,0,\cos\varphi)$ ($\varphi:\pi/2\to\pi$) et $\Gamma_4=-\Gamma_2$ (couture), $\Gamma_3=\{(0,0,-1)\}$ (pôle sud). Donc $\partial\Sigma=\Gamma_1$, **positif**. Sur l'équateur $F=(0,0,\sin^2\theta)$ et $\gamma_1'=(-\sin\theta,\cos\theta,0)$ : $F\cdot\gamma_1'=0$, la circulation vaut $0$. **$0=0$**.
> Main droite : $\nu=-\sigma$ pointe vers l'intérieur de la sphère, donc **vers le haut** sur l'hémisphère sud ; pouce vers le haut, doigts antihoraires : bord positif. Cohérent.

> [!example] Surface plane : Stokes se réduit à Green
> $F=(0,x^2,0)$, $\Sigma$ = triangle de sommets $A=(1,0,0)$, $B=(2,2,0)$, $C=(1,1,0)$ dans $\{z=0\}$ (sommets parcourus $A\to B\to C$ dans le sens antihoraire).
> $\operatorname{rot}F=(0,0,2x)$. Paramétrisation $\sigma(x,y)=(x,y,0)$, $\sigma_x\wedge\sigma_y=(0,0,1)$, domaine $A'=\{1<x<2,\ 2x-2<y<x\}$.
> Flux : $\int_1^2\!\int_{2x-2}^{x}2x\,dy\,dx=\int_1^2 2x(2-x)\,dx=\left[2x^2-\tfrac23x^3\right]_1^2=\tfrac83-\tfrac43=\tfrac43$.
> Circulation : $F\cdot dl=x^2\,dy$.
> $AB$ : $y=2x-2$, $dy=2dx$, $\int_1^2 2x^2dx=\tfrac{14}3$. $BC$ : $y=x$, $x:2\to1$, $\int_2^1x^2dx=-\tfrac73$. $CA$ : $x=1$, $y:1\to0$, $\int_1^0 1\,dy=-1$.
> Somme $\tfrac{14}3-\tfrac73-1=\tfrac43$. **Égalité vérifiée.**

> [!example] Cas non nul avec un graphe sur un disque (rappel de technique)
> $F=(z,y,0)$, $\Sigma=\{z=f(x,y)\}$ graphe quelconque $C^1$ sur $A$ (Exercice 7.9 du livre). Alors $\sigma(x,y)=(x,y,f)$, $\sigma_x\wedge\sigma_y=(-f_x,-f_y,1)$ (vers le haut), $\operatorname{rot}F=(0,1,0)$ ; le flux vaut $\iint_A(-f_y)\,dx\,dy$. Le bord est $\sigma(\partial A)$, **antihoraire** vu d'en haut : on parcourt $\partial A$ positivement. (Le livre le chiffre dans l’Exercice 7.9.)

## Réflexes QCM

- **Surface fermée** (sphère complète, tore, cube, bord du cube) $\Rightarrow$ $\iint\operatorname{rot}F\cdot ds=0$ (et pas besoin de calculer !).
- Flux de $\operatorname{rot}F$ ne dépend pas de la surface, seulement du **bord** (et de son sens). Deux surfaces de même bord $\Rightarrow$ même flux.
- Si $\operatorname{rot}F=0$ sur un domaine contenant $\Sigma$ : circulation de $F$ sur $\partial\Sigma$ nulle ; si $F=\nabla f$ alors $\operatorname{rot}F=0$ ([[03_Champs_Derivant_Potentiel]]).
- Types : $\operatorname{rot}F$ est un **champ de vecteurs** ; $\operatorname{rot}F\cdot\nu$ est un scalaire ; l'intégrale de surface de $\operatorname{rot}F\cdot ds$ est un nombre ; la circulation est aussi un nombre.
- $\partial\Sigma$ est une **courbe** (ou vide) ; sa circulation est une intégrale curviligne, pas de surface.
- Inverser $\nu$ $\Rightarrow$ inverser le sens du bord $\Rightarrow$ les deux membres changent de signe.
- Surface plane dans $\{z=0\}$, $\nu=e_3$ $\Rightarrow$ Green ; flux $=\iint(\partial_xF_2-\partial_yF_1)\,dx\,dy$.
- Sphère en $(\theta,\varphi)$ : $\sigma_\theta\wedge\sigma_\varphi=-\sin\varphi\,\sigma$ pointe **vers l'intérieur** ; avec $(\varphi,\theta)$ dans l'autre ordre on aurait $+\sin\varphi\,\sigma$ (extérieure).
- Si $\Sigma$ est un cylindre/cône avec deux bords, circulation $=$ somme sur les deux courbes, de **sens opposés** (ex. cylindre : $\Gamma_0$ positif, $\Gamma_1$ négatif).

## Pièges

> [!warning] À éviter
> - **Oublier de retirer la couture** : les côtés $\sigma(0,\cdot)$ et $\sigma(2\pi,\cdot)$ d'un cylindre/cône/sphère se compensent ; ne pas les compter dans $\partial\Sigma$.
> - **Mauvais sens de parcours** : un côté de $\partial A$ où le paramètre diminue donne un signe $-$ devant l'intégrale. Toujours vérifier avec la main droite.
> - **Confondre la normale** $\sigma_u\wedge\sigma_v$ (dépend de l'ordre des paramètres) avec « la normale extérieure » : pour la sphère en $(\theta,\varphi)$ elle est intérieure.
> - Utiliser $\Vert\sigma_u\wedge\sigma_v\Vert$ dans le flux $\iint\operatorname{rot}F\cdot ds$ au lieu du vecteur $\sigma_u\wedge\sigma_v$.
> - Appliquer Stokes quand $F$ n'est pas $C^1$ sur une surface contenant le bord (ex. $F=\dfrac{(-y,x,0)}{x^2+y^2}$ avec $\Sigma$ rencontrant l'axe $Oz$).
> - Erreur de signe sur la composante $e_2$ de $\operatorname{rot}F$ (le déterminant donne $-(\partial_xF_3-\partial_zF_1)$).
> - Dire que la circulation vaut $0$ parce que $\operatorname{rot}F\neq0$ est « petit » : seul $\operatorname{rot}F\equiv0$ ou $\partial\Sigma=\emptyset$ ou compensation de signes l'implique.
> - Confondre bord de la surface $\partial\Sigma$ (courbe) et bord/frontière d'un ensemble ouvert ([[08_Appendice_Topologie_Courbes_Surfaces]]).

## Liens

- Amont : [[01_Operateurs_Differentiels]], [[02_Integrales_Curvilignes]], [[03_Champs_Derivant_Potentiel]], [[05_Integrales_De_Surface]]
- Théorèmes cousins : [[04_Theoreme_De_Green]] (plan), [[06_Theoreme_De_La_Divergence]] (volume)
- Appendice (bord, orientabilité, paramétrisations) : [[08_Appendice_Topologie_Courbes_Surfaces]]
- Index : [[_MATH-203]]

## Tableau comparatif Green / Gauss / Stokes

| | Green | Gauss (divergence) | Stokes |
|---|---|---|---|
| Dimension | $\mathbb R^2$ | $\mathbb R^3$ | $\mathbb R^3$ |
| Objet « intérieur » | domaine plan $\Omega$ | volume $\Omega\subset\mathbb R^3$ | surface orientée $\Sigma$ |
| Objet « bord » | courbe $\partial\Omega$ (positive : $\Omega$ à gauche) | surface fermée $\partial\Omega$ (normale extérieure) | courbe $\partial\Sigma$ (main droite) |
| Opérateur | $\partial_xF_2-\partial_yF_1$ (ou $\operatorname{div}$ en 2D) | $\operatorname{div}F$ | $\operatorname{rot}F$ |
| Formule | $\iint_\Omega(\partial_xF_2-\partial_yF_1)\,dx\,dy=\oint_{\partial\Omega}F\cdot dl$ | $\iiint_\Omega\operatorname{div}F\,dV=\iint_{\partial\Omega}F\cdot\nu\,d\sigma$ | $\iint_\Sigma\operatorname{rot}F\cdot ds=\oint_{\partial\Sigma}F\cdot dl$ |
| Flux ou circulation | circulation | flux sortant | circulation |
| Hypothèse sur $F$ | $C^1$ sur $\overline\Omega$ | $C^1$ sur $\overline\Omega$ | $C^1$ sur ouvert $\supset\Sigma\cup\partial\Sigma$ |
| Cas « fermé » | | $\partial\Omega$ fermée | $\partial\Sigma=\emptyset\Rightarrow$ flux de $\operatorname{rot}$ nul |

Même idée partout : **(intégrale d'une dérivée sur l'intérieur) = (intégrale de la fonction sur le bord)**, comme le théorème fondamental $\int_a^bf'=f(b)-f(a)$.
