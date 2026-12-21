---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-21
updated: 2026-12-21
chapters: [5]
source: ["Analyse_Avancée_Pour_Ingénieurs_----_(I_Analyse_vectorielle).pdf"]
tags: [integrale-de-surface, flux, parametrisation, normale, aire, sphere, cylindre, cone]
---

# 05 — Intégrales de surface

> [!info] Scope
> Chapitre 5 du livre (pp. 53-62) : surfaces paramétrées, intégrale d'un champ scalaire sur une surface (aire, masse, moyenne), intégrale d'un champ vectoriel = **flux**. Tout est examinable (calculs de $\sigma_u\wedge\sigma_v$, d'aire, de flux). La théorie fine des surfaces orientables est au chapitre 8 (lecture seule).
> Prérequis : produit vectoriel, intégrales doubles, coordonnées polaires/sphériques, [[02_Integrales_Curvilignes]] (même philosophie : paramétrer, puis intégrer). Suite : [[06_Theoreme_De_La_Divergence]], [[07_Theoreme_De_Stokes]]. Index : [[_MATH-203]].

## Intuition

> [!tip] Idée centrale
> Une surface $\Sigma$ est une « feuille » courbée dans $\mathbb R^3$ que l'on décrit avec **deux** paramètres $(u,v)$ dans un domaine plat $A\subset\mathbb R^2$. Un petit rectangle $du\,dv$ de $A$ est envoyé sur un petit parallélogramme de $\Sigma$ engendré par $\sigma_u\,du$ et $\sigma_v\,dv$.
> - Son **aire** vaut $\lVert\sigma_u\wedge\sigma_v\rVert\,du\,dv$, d'où $ds=\lVert\sigma_u\wedge\sigma_v\rVert\,du\,dv$ (c'est le « jacobien » de la surface).
> - Son **vecteur aire** (normal à la surface) est $\sigma_u\wedge\sigma_v\,du\,dv$, d'où $d\vec s=(\sigma_u\wedge\sigma_v)\,du\,dv$.

> [!tip] Scalaire vs flux
> - Intégrale scalaire $\iint_\Sigma f\,ds$ : on **additionne** une quantité $f$ (masse avec densité, charge, aire si $f=1$). Aucune orientation : le résultat ne dépend pas du sens de la normale.
> - Flux $\iint_\Sigma F\cdot d\vec s$ : on compte **combien de fluide traverse** la surface par unité de temps ($F$ = vitesse). Seule la composante de $F$ **perpendiculaire** à la surface compte ; le signe dépend du côté choisi (orientation).

Analogie avec les courbes ([[02_Integrales_Curvilignes]]) : $\int f\,dl=\int f\,\lVert\gamma'\rVert dt$ (scalaire) $\leftrightarrow$ $\iint f\,\lVert\sigma_u\wedge\sigma_v\rVert$ ; $\int F\cdot dl=\int F\cdot\gamma'\,dt$ (travail) $\leftrightarrow$ $\iint F\cdot(\sigma_u\wedge\sigma_v)$ (flux).

## Définitions & formules

**Surface régulière (rappel, §5.1).** $\Sigma\subset\mathbb R^3$ est régulière s'il existe un ouvert borné $A\subset\mathbb R^2$ (de bord $\partial A$ courbe simple fermée régulière par morceaux) et une paramétrisation $\sigma:A\to\Sigma=\sigma(A)$ **injective**, $\sigma\in C^1(\overline A;\mathbb R^3)$, avec
$$\sigma_u\wedge\sigma_v=\begin{vmatrix}e_1&e_2&e_3\\ \sigma^1_u&\sigma^2_u&\sigma^3_u\\ \sigma^1_v&\sigma^2_v&\sigma^3_v\end{vmatrix}\neq0\quad\forall (u,v)\in A.$$
Régulière **par morceaux** = union finie de surfaces régulières disjointes (cf. Déf. 8.13). Dans le livre toutes les surfaces sont régulières par morceaux et orientables ; on les traite comme régulières.

**Définition 5.2 (champ scalaire).** $f:\Sigma\to\mathbb R$ continue :
$$\iint_\Sigma f\,ds=\iint_A f(\sigma(u,v))\,\lVert\sigma_u\wedge\sigma_v\rVert\,du\,dv ,$$
et si $\Sigma=\bigcup_{i=1}^m\Sigma_i$ : $\iint_\Sigma f\,ds=\sum_i\iint_{\Sigma_i}f\,ds$.

**Définition 5.3 (champ vectoriel, flux).** $\Sigma$ régulière **orientable**, $F:\Sigma\to\mathbb R^3$ continu, direction $\nu=\sigma_u\wedge\sigma_v$ :
$$\iint_\Sigma F\cdot d\vec s=\iint_A F(\sigma(u,v))\cdot(\sigma_u\wedge\sigma_v)\,du\,dv ,$$
additif sur les morceaux. Si l'on choisit la normale opposée $-\sigma_u\wedge\sigma_v$, le flux change de signe.

**Remarque 5.3.** (i) $f\equiv1$ : $\operatorname{aire}(\Sigma)=\iint_\Sigma ds$. (ii) $\iint F\cdot d\vec s$ s'appelle le **flux** à travers $\Sigma$ dans la direction $\nu$. (iii) Les définitions ne dépendent pas de la paramétrisation (au signe près pour le flux : changer l'ordre de $u,v$ inverse la normale).

Relation entre les deux : avec $n=\dfrac{\sigma_u\wedge\sigma_v}{\lVert\sigma_u\wedge\sigma_v\rVert}$ la normale unité,
$$\iint_\Sigma F\cdot d\vec s=\iint_\Sigma (F\cdot n)\,ds .$$

### Paramétrisations standard (à connaître par cœur)

| Surface | Paramétrisation $\sigma$ | Domaine $A$ | $\sigma_u\wedge\sigma_v$ | $\lVert\cdot\rVert$ = élément $ds/(du\,dv)$ | Sens de la normale |
|---|---|---|---|---|---|
| Graphe $z=g(x,y)$ | $(x,y,g(x,y))$ | $(x,y)\in D$ | $(-g_x,-g_y,1)$ | $\sqrt{1+g_x^2+g_y^2}$ | vers le haut ($z$ croissant) |
| Plan $z=c$ | $(x,y,c)$ | $D$ | $(0,0,1)$ | $1$ | haut |
| Plan $ax+by+cz=d$, $c\ne0$ | graphe, $g=(d-ax-by)/c$ | $D$ | $(a,b,c)/c$ | $\sqrt{a^2+b^2+c^2}/\lvert c\rvert$ | selon signe de $c$ |
| Sphère rayon $R$ | $(R\cos\theta\sin\varphi,\,R\sin\theta\sin\varphi,\,R\cos\varphi)$ | $\theta\in(0,2\pi)$, $\varphi\in(0,\pi)$ | $\sigma_\theta\wedge\sigma_\varphi=-R\sin\varphi\,\sigma$ | $R^2\sin\varphi$ | **intérieure** (vers l'origine) |
| Cylindre rayon $R$ | $(R\cos\theta,R\sin\theta,z)$ | $\theta\in(0,2\pi)$, $z\in(a,b)$ | $\sigma_\theta\wedge\sigma_z=(R\cos\theta,R\sin\theta,0)$ | $R$ | **extérieure** |
| Cône $z=r$ (demi-angle $45^\circ$) | $(z\cos\theta,z\sin\theta,z)$ | $\theta\in(0,2\pi)$, $z\in(0,h)$ | $\sigma_\theta\wedge\sigma_z=(z\cos\theta,z\sin\theta,-z)$ | $\sqrt2\,z$ | **vers le bas**, s'éloigne de l'axe (extérieure au cône plein $\{r<z\}$) |
| Cône (autre param.) | $(r\cos\theta,r\sin\theta,r)$ | $r\in(0,h)$ | $\sigma_r\wedge\sigma_\theta=(-r\cos\theta,-r\sin\theta,r)$ | $\sqrt2\,r$ | **vers le haut**, vers l'axe (intérieure au cône plein) |
| Paraboloïde $z=r^2$ | $(r\cos\theta,r\sin\theta,r^2)$ | $r\in(0,1)$ | $\sigma_r\wedge\sigma_\theta=(-2r^2\cos\theta,-2r^2\sin\theta,r)$ | $r\sqrt{1+4r^2}$ | haut |
| Tore ($R>a$) | $((R+a\cos\varphi)\cos\theta,\,(R+a\cos\varphi)\sin\theta,\,a\sin\varphi)$ | $\theta,\varphi\in[0,2\pi]$ | $a(R+a\cos\varphi)(\cos\varphi\cos\theta,\cos\varphi\sin\theta,\sin\varphi)$ | $a(R+a\cos\varphi)$ | **extérieure** |

> [!tip] Moyen mnémotechnique
> Pour une surface de révolution/cylindrique, $ds=(\text{rayon})\times(\text{longueur d'arc dans le plan méridien})\,d\theta$. Sphère : rayon $R\sin\varphi$, arc $R\,d\varphi$ $\Rightarrow R^2\sin\varphi$. Cylindre : $R\,d\theta\,dz$. Tore : rayon $R+a\cos\varphi$, arc $a\,d\varphi$.

### Scalaire vs flux

| | Intégrale scalaire | Flux |
|---|---|---|
| Notation | $\iint_\Sigma f\,ds$ | $\iint_\Sigma F\cdot d\vec s$ |
| Intégrande | $f(\sigma)\,\lVert\sigma_u\wedge\sigma_v\rVert$ | $F(\sigma)\cdot(\sigma_u\wedge\sigma_v)$ |
| Résultat de l'intégrande | scalaire $\ge0$ si $f\ge0$ | scalaire de signe quelconque |
| Dépend de l'orientation | non | oui (signe) |
| Cas particulier | $f=1$ : aire ; $f=\rho$ : masse | $F=$ vitesse : débit |
| Version surfacique de | $\int_\gamma f\,dl$ | $\int_\gamma F\cdot dl$ |

Formules dérivées : masse $=\iint\rho\,ds$ ; valeur moyenne de $f$ $=\frac1{\operatorname{aire}}\iint f\,ds$ ; flux à travers un graphe $z=g(x,y)$ vers le haut, $F=(P,Q,R)$ :
$$\iint_D\big(-P\,g_x-Q\,g_y+R\big)\,dx\,dy .$$

## Méthode

**A. Intégrale scalaire $\iint_\Sigma f\,ds$ / aire / masse**
1. Dessiner $\Sigma$ ; choisir la paramétrisation adaptée à la symétrie (sphérique, cylindrique, graphe).
2. Écrire $\sigma(u,v)$ et son domaine $A$ (bornes explicites).
3. Calculer $\sigma_u$, $\sigma_v$, puis $\sigma_u\wedge\sigma_v$ (déterminant), puis sa **norme**.
4. Remplacer $f$ par $f(\sigma(u,v))$ et intégrer $f(\sigma)\,\lVert\sigma_u\wedge\sigma_v\rVert$ sur $A$.
5. Surface composée (cône + disque, etc.) : une paramétrisation par morceau, sommer.

**B. Flux $\iint_\Sigma F\cdot d\vec s$ dans une direction donnée**
1. Paramétrer, calculer $N=\sigma_u\wedge\sigma_v$.
2. **Test d'orientation** : choisir un point simple de $\Sigma$ et regarder la direction de $N$ (composante en $z$ positive = vers le haut ; $N\cdot x>0$ = s'éloigne de l'origine pour une surface étoilée ; $N$ vers l'axe ou vers l'extérieur du cylindre : signe de $N\cdot(x,y,0)$). Si $N$ est opposée à la direction voulue, utiliser $-N$ (ou intégrer avec un signe $-$).
3. Calculer $F(\sigma(u,v))\cdot N$ (simplifier avant d'intégrer : les termes en $\cos\theta\sin\theta$, $\cos^3\theta$, $\sin^3\theta$ s'annulent sur $[0,2\pi]$).
4. Intégrer sur $A$.

**C. Cas d'un graphe** : prendre $\sigma(x,y)=(x,y,g(x,y))$, $N=(-g_x,-g_y,1)$ (vers le haut) ; $A$ = projection de $\Sigma$ sur le plan $xy$.

## Exemples

> [!example] Exemple 5.1 / 5.4 — Aire de la sphère de rayon $R$
> $\sigma(\theta,\varphi)=(R\cos\theta\sin\varphi,R\sin\theta\sin\varphi,R\cos\varphi)$, $A=(0,2\pi)\times(0,\pi)$.
> $\sigma_\theta\wedge\sigma_\varphi=-R^2\sin\varphi\,(\cos\theta\sin\varphi,\sin\theta\sin\varphi,\cos\varphi)$ ; le vecteur entre parenthèses est unitaire, donc $\lVert\sigma_\theta\wedge\sigma_\varphi\rVert=R^2\sin\varphi$ ($\sin\varphi\ge0$ sur $(0,\pi)$).
> $$\operatorname{aire}=\int_0^{2\pi}\!\!\int_0^\pi R^2\sin\varphi\,d\varphi\,d\theta=2\pi R^2\,[-\cos\varphi]_0^\pi=4\pi R^2 .$$
> Remarque : la normale $\sigma_\theta\wedge\sigma_\varphi$ pointe vers **l'intérieur**.

> [!example] Exemple 5.5 — Intégrale scalaire sur un cylindre
> $f=x^2+y^2+2z$, $\Sigma=\{x^2+y^2=1,\ 0\le z\le1\}$. $\sigma(\theta,z)=(\cos\theta,\sin\theta,z)$, $\sigma_\theta\wedge\sigma_z=(\cos\theta,\sin\theta,0)$, norme $1$. Sur $\Sigma$, $f=1+2z$.
> $$\iint_\Sigma f\,ds=\int_0^1\!\!\int_0^{2\pi}(1+2z)\,d\theta\,dz=2\pi\Big[z+z^2\Big]_0^1=4\pi .$$

> [!example] Exemple 5.6 — Flux à travers un cône, direction ascendante
> $F=(y,-x,z^2)$, $\Sigma=\{z^2=x^2+y^2,\ 0\le z\le1\}$.
> $\sigma(\theta,z)=(z\cos\theta,z\sin\theta,z)$, $\sigma_\theta=(-z\sin\theta,z\cos\theta,0)$, $\sigma_z=(\cos\theta,\sin\theta,1)$, d'où
> $\sigma_\theta\wedge\sigma_z=(z\cos\theta,z\sin\theta,-z)$.
> **Test d'orientation** : la 3e composante est $-z<0$, donc cette normale pointe vers le bas ; on veut vers le haut, on prend $\nu=-(\sigma_\theta\wedge\sigma_z)=(-z\cos\theta,-z\sin\theta,z)$.
> Sur $\Sigma$ : $F=(z\sin\theta,-z\cos\theta,z^2)$. Alors
> $$F\cdot\nu=-z^2\sin\theta\cos\theta+z^2\sin\theta\cos\theta+z^3=z^3 .$$
> $$\iint_\Sigma F\cdot d\vec s=\int_0^1\!\!\int_0^{2\pi}z^3\,d\theta\,dz=2\pi\cdot\tfrac14=\frac{\pi}{2}.$$
> Le champ $(y,-x,0)$ est tangentiel (rotation autour de $z$) et ne traverse pas la surface : seule $z^2$ contribue.

> [!example] Intégrale scalaire sur le cône (Exercice 5.1 corrigé)
> $f=xy+z^2$ sur le même cône. $\lVert\sigma_\theta\wedge\sigma_z\rVert=\sqrt{z^2\cos^2\theta+z^2\sin^2\theta+z^2}=\sqrt2\,z$. Sur $\Sigma$ : $f=z^2\cos\theta\sin\theta+z^2$.
> $$\iint f\,ds=\sqrt2\int_0^1\!\!\int_0^{2\pi}z\,(z^2\cos\theta\sin\theta+z^2)\,d\theta\,dz=\sqrt2\cdot2\pi\int_0^1z^3dz=\frac{\pi\sqrt2}{2}=\frac{\pi}{\sqrt2}.$$
> (le terme $\cos\theta\sin\theta$ s'intègre à $0$). Même cône avec $\rho=\sqrt{x^2+y^2}=z$ : masse $=\sqrt2\cdot2\pi\int_0^1z^2\,dz=\frac{2\pi\sqrt2}{3}$.

> [!example] Flux à travers un plan (Exercice 5.4 corrigé)
> $F=(0,z,z)$, $\Sigma=\{z=6-3x-2y,\ x,y,z\ge0\}$, direction « s'éloigne de l'origine ».
> Graphe : $\sigma(x,y)=(x,y,6-3x-2y)$, $\sigma_x\wedge\sigma_y=(3,2,1)$ (composantes positives : s'éloigne de l'origine, OK). Domaine : triangle $0\le x\le2$, $0\le y\le(6-3x)/2$.
> $F\cdot N=2z+z=3z=3(6-3x-2y)$.
> $$\iint=3\int_0^2\!\!\int_0^{(6-3x)/2}(6-3x-2y)\,dy\,dx=18 .$$
> Vérification rapide : $\iint_D(6-3x-2y)\,dA$ = volume du tétraèdre d'intercepts $2,3,6$ $=2\cdot3\cdot6/6=6$, fois $3$.

> [!example] Aire du bord d'un paraboloïde fermé (Exercice 5.5 corrigé)
> $\Omega=\{x^2+y^2\le z\le1\}$, $\partial\Omega=\Sigma_1\cup\Sigma_2$.
> - $\Sigma_1$ (paraboloïde) : $\alpha(r,\theta)=(r\cos\theta,r\sin\theta,r^2)$, $\alpha_r\wedge\alpha_\theta=(-2r^2\cos\theta,-2r^2\sin\theta,r)$, norme $r\sqrt{1+4r^2}$ (car $4r^4+r^2=r^2(1+4r^2)$).
> $\operatorname{aire}(\Sigma_1)=2\pi\int_0^1r\sqrt{1+4r^2}\,dr=2\pi\cdot\frac1{12}\big[(1+4r^2)^{3/2}\big]_0^1=\frac\pi6(5\sqrt5-1)$.
> - $\Sigma_2$ : disque unité, aire $\pi$.
> - $\operatorname{aire}(\partial\Omega)=\frac\pi6(5\sqrt5-1)+\pi$.

> [!example] Tore (Exercice 5.6 corrigé)
> Avec $\sigma(\theta,\varphi)$ du tableau : $\lVert\sigma_\theta\wedge\sigma_\varphi\rVert=a(R+a\cos\varphi)$, donc
> $\operatorname{aire}(\partial\Omega)=\int_0^{2\pi}\!\!\int_0^{2\pi}a(R+a\cos\varphi)\,d\theta\,d\varphi=4\pi^2Ra$ (le terme en $\cos\varphi$ s'annule). Volume du tore plein (jacobien $r(R+r\cos\varphi)$) : $2\pi^2Ra^2$.

## Réflexes QCM

- **Typage** : $\iint f\,ds$ avec $f$ scalaire donne un nombre ; $\iint F\cdot d\vec s$ demande un produit scalaire $F\cdot N$. Ne jamais oublier la norme dans le cas scalaire, ne jamais la mettre dans le cas flux.
- $f\ge0$ $\Rightarrow\iint f\,ds\ge0$ ; $f=1$ donne l'aire (sphère $4\pi R^2$, cylindre $2\pi RH$, disque $\pi R^2$, cône latéral $\pi R\sqrt{R^2+H^2}$).
- **Symétrie** : intégrales de $\cos\theta$, $\sin\theta$, $\cos\theta\sin\theta$, $\cos^3\theta$ sur $[0,2\pi]$ valent $0$ ; $\int_0^{2\pi}\cos^2\theta=\pi$.
- **Flux nul** si $F$ est tangent à $\Sigma$ ($F\cdot N\equiv0$), p.ex. $F=(y,-x,0)$ sur un cylindre ou un cône d'axe $z$.
- **Flux d'un champ radial** $F=x$ (position) à travers la sphère de rayon $R$ vers l'extérieur : $F\cdot n=R$, flux $=R\cdot4\pi R^2=4\pi R^3$.
- **Changer de sens** de la normale change le signe du flux, jamais celui de l'aire.
- Plan incliné : $ds=\dfrac{\sqrt{a^2+b^2+c^2}}{\lvert c\rvert}\,dx\,dy$ ; pour le flux, la composante $c$ de la normale élimine ce facteur.
- Pour $z=g(x,y)$, ne pas oublier $\sqrt{1+g_x^2+g_y^2}$ en scalaire.

## Pièges

> [!warning] À éviter
> - **Orientation** : $\sigma_\theta\wedge\sigma_\varphi$ pour la sphère pointe vers l'**intérieur** ; $\sigma_\theta\wedge\sigma_z$ du cône pointe vers le **bas**. Toujours tester sur un point avant d'intégrer.
> - Confondre $\sigma_u\wedge\sigma_v$ et $\sigma_v\wedge\sigma_u$ (signe opposé).
> - Oublier la norme dans $ds$ (scalaire) ou la garder dans le flux.
> - Sphère : le facteur est $\sin\varphi$ (non $\cos$) avec $\varphi\in(0,\pi)$ = angle depuis l'axe $z$ ; si on prend la latitude, c'est $\cos$.
> - Oublier $R^2$ sur la sphère ou $R$ sur le cylindre.
> - Bornes du domaine $A$ : cône $0\le z\le h$ avec $r=z$ ; ne pas intégrer $r$ jusqu'à un mauvais rayon.
> - Surface « fermée » (cône + disque couvercle) : traiter chaque morceau séparément avec sa propre normale.
> - Ne pas confondre $dl$ (courbe), $ds$ (surface) et $d\vec s$ (élément vectoriel).

## Liens

- [[01_Operateurs_Differentiels]] — $\operatorname{div}$, $\operatorname{rot}$ (qui apparaissent dans les théorèmes qui utilisent ces flux).
- [[02_Integrales_Curvilignes]] — analogue 1D.
- [[06_Theoreme_De_La_Divergence]] — flux à travers une surface fermée $=\iiint\operatorname{div}F$.
- [[07_Theoreme_De_Stokes]] — flux de $\operatorname{rot}F$ à travers $\Sigma$ $=$ circulation sur $\partial\Sigma$.
- [[08_Appendice_Topologie_Courbes_Surfaces]] — surfaces régulières, orientables.
- [[_MATH-203]]
