---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-21
updated: 2026-12-21
chapters: [6]
source: ["Analyse_Avancée_Pour_Ingénieurs_----_(I_Analyse_vectorielle).pdf"]
tags: [divergence, gauss-ostrogradski, flux, normale-exterieure, volume, identites-de-green, laplacien]
---

# 06 — Théorème de la divergence

> [!info] Scope
> Chapitre 6 du livre (pp. 63-84) : domaines réguliers de $\mathbb R^3$, théorème de la divergence (Gauss-Ostrogradski), formule du volume (Cor. 6.3), identités de Green (Exercice 6.12, à savoir démontrer), applications (problème de Neumann, Ex. 6.13-6.15). Tout est examinable ; les exercices 6.1-6.10 sont des « vérifications » qui servent d'entraînement aux calculs de flux.
> Prérequis : $\operatorname{div}$, $\Delta$ ([[01_Operateurs_Differentiels]]), intégrales de surface et flux ([[05_Integrales_De_Surface]]), coordonnées cylindriques/sphériques. Suite : [[07_Theoreme_De_Stokes]]. Index : [[_MATH-203]].

## Intuition

> [!tip] Le bilan d'un fluide
> $F$ = vitesse d'un fluide. $\operatorname{div}F(x)$ = **taux de création de fluide par unité de volume** au point $x$ (source si $>0$, puits si $<0$, $0$ si le fluide est incompressible).
> Dans un volume $\Omega$ : ce qui sort par le bord (flux extérieur) $=$ ce qui est produit à l'intérieur (somme des sources).
> $$\text{flux sortant par }\partial\Omega=\iiint_\Omega\operatorname{div}F .$$
> Les sources internes se compensent entre elles aux frontières des petits cubes ; il ne reste que ce qui traverse le bord.

> [!tip] Pourquoi c'est utile
> Un flux à travers une surface fermée (calcul 2D souvent pénible : plusieurs morceaux, normales à vérifier) devient une intégrale triple (souvent immédiate si $\operatorname{div}F$ est simple ou nulle). Et inversement : une intégrale triple devient une intégrale de surface (volume, identités de Green).

## Définitions & formules

**Définition 6.1 (domaine régulier).** $\Omega\subset\mathbb R^3$ est un domaine régulier s'il existe des ouverts bornés $\Omega_0,\Omega_1,\dots,\Omega_m$ avec
$$\Omega=\Omega_0\setminus\bigcup_{j=1}^m\overline{\Omega_j},\qquad \overline{\Omega_j}\subset\Omega_0\ (j\ge1),\qquad \overline{\Omega_i}\cap\overline{\Omega_j}=\emptyset\ (i\ne j),$$
$\partial\Omega_j=\Sigma_j$ surfaces régulières par morceaux, orientables, **sans bord** ($\partial\Sigma_j=\emptyset$), et il existe un champ (continu par morceaux) de **normales extérieures unitaires** $\nu$ à $\Omega$. C'est : un « corps » avec éventuellement des trous (cavités $\Omega_j$) ; $\partial\Omega=\Sigma_0\cup\Sigma_1\cup\dots\cup\Sigma_m$.
Convention : $\nu$ pointe **hors** de $\Omega$ ; sur une cavité $\Sigma_j$ ($j\ge1$), « hors de $\Omega$ » veut dire **vers l'intérieur de la cavité**, donc vers le centre du trou.

**Théorème 6.2 (divergence).** $\Omega$, $\nu$ comme ci-dessus, $F\in C^1(\overline\Omega;\mathbb R^3)$ :
$$\boxed{\iiint_\Omega\operatorname{div}F\,dx\,dy\,dz=\iint_{\partial\Omega}(F\cdot\nu)\,ds}$$
Hypothèse essentielle : $F$ de classe $C^1$ **sur tout** $\overline\Omega$ (pas de singularité dans $\Omega$).

**Corollaire 6.3 (volume).** Avec $F=(x,y,z)$ ($\operatorname{div}F=3$) et $G_1=(x,0,0)$, $G_2=(0,y,0)$, $G_3=(0,0,z)$ ($\operatorname{div}G_i=1$) :
$$\operatorname{vol}(\Omega)=\frac13\iint_{\partial\Omega}(F\cdot\nu)\,ds=\iint_{\partial\Omega}(G_i\cdot\nu)\,ds,\quad i=1,2,3.$$
(Démonstration : théorème 6.2 appliqué à chaque champ.) Test : boule de rayon $R$, $F\cdot\nu=R$, $\frac13R\cdot4\pi R^2=\frac43\pi R^3$.

**Identités de Green (Exercice 6.12).** $\Omega$ régulier, $u,v\in C^2(\overline\Omega)$, $\dfrac{\partial u}{\partial\nu}=\operatorname{grad}u\cdot\nu$ :
$$\text{(G1)}\ \iiint_\Omega\big[v\,\Delta u+\operatorname{grad}u\cdot\operatorname{grad}v\big]=\iint_{\partial\Omega}v\frac{\partial u}{\partial\nu}\,ds,$$
$$\text{(G2)}\ \iiint_\Omega(v\,\Delta u-u\,\Delta v)=\iint_{\partial\Omega}\Big(v\frac{\partial u}{\partial\nu}-u\frac{\partial v}{\partial\nu}\Big)ds.$$
Preuve : Théorème 1.2 (iii) $\operatorname{div}(v\operatorname{grad}u)=v\Delta u+\operatorname{grad}u\cdot\operatorname{grad}v$, puis Th. 6.2 avec $F=v\operatorname{grad}u$ ; (G2) = (G1) $-$ (G1) avec $u\leftrightarrow v$ (les termes $\operatorname{grad}u\cdot\operatorname{grad}v$ se simplifient).
Cas utiles : $v=1$ : $\iiint\Delta u=\iint\partial_\nu u\,ds$ ; $v=u=w$ : $\iiint w\Delta w+\iiint\lVert\operatorname{grad}w\rVert^2=\iint w\,\partial_\nu w$.

**Autres applications du livre.**
- *Problème de Neumann* $(N)$ : $\Delta u=f$ dans $\Omega$, $\partial_\nu u=\varphi$ sur $\partial\Omega$. Condition nécessaire (G1 avec $v=1$) : $\iiint_\Omega f=\iint_{\partial\Omega}\varphi\,ds$. Unicité à une constante près : si $u_1,u_2$ solutions, $w=u_1-u_2$ vérifie $0=\iiint w\Delta w=-\iiint\lVert\operatorname{grad}w\rVert^2+\iint w\partial_\nu w=-\iiint\lVert\operatorname{grad}w\rVert^2$, donc $\operatorname{grad}w=0$, $w$ constante (Ex. 6.13).
- Ex. 6.14 : si $G$ vérifie $\operatorname{div}G=0$, $\operatorname{rot}G=0$ dans $\Omega$ simplement connexe et $G\cdot\nu=0$ sur $\partial\Omega$, alors $G\equiv0$ (en écrivant $G=\operatorname{grad}g$ et en prenant $f=g$ dans $\iiint\langle\operatorname{grad}f,G\rangle=0$, on obtient $\iiint\lVert G\rVert^2=0$).
- Ex. 6.15 : $\operatorname{div}u+\langle\operatorname{grad}a,u\rangle=f$, $u=0$ sur $\partial\Omega$ $\Rightarrow\iiint e^af=0$, car $e^af=\operatorname{div}(e^au)$.

### Champs singuliers (au programme de l'esprit du cours, pas du livre)

> [!tip] Champ $F(x)=\dfrac{x}{\lVert x\rVert^3}$ (champ de Coulomb / gravité)
> Sur $\mathbb R^3\setminus\{0\}$ : $\operatorname{div}F=\dfrac{3}{\lVert x\rVert^3}+x\cdot\Big(-3\dfrac{x}{\lVert x\rVert^5}\Big)=0$.
> Le théorème 6.2 **ne s'applique pas** directement si $0\in\Omega$ (F n'est pas $C^1$ en $0$).
> - Si $0\notin\overline\Omega$ : $F\in C^1(\overline\Omega)$, $\operatorname{div}F=0$, flux sortant total $=0$.
> - Si $0\in\Omega$ : on retire une petite boule $B_\varepsilon$ ; $\Omega\setminus\overline{B_\varepsilon}$ est un domaine régulier avec cavité, $\operatorname{div}F=0$ dedans, donc flux sortant par $\partial\Omega$ $+$ flux par la sphère $\partial B_\varepsilon$ orientée **vers le centre** $=0$. Sur la sphère, avec $\nu=-x/\varepsilon$ : $F\cdot\nu=-\dfrac{1}{\varepsilon^2}$, aire $4\pi\varepsilon^2$, flux $=-4\pi$. Donc
> $$\iint_{\partial\Omega}F\cdot\nu\,ds=4\pi\quad\text{pour toute surface fermée entourant l'origine.}$$
> (la source est ponctuelle, concentrée en $0$ : $\operatorname{div}F=4\pi\delta_0$ au sens des distributions.) De même $F=x/\lVert x\rVert^{p}$ a $\operatorname{div}F=(3-p)/\lVert x\rVert^p$, nul seulement pour $p=3$.

## Méthode

**A. Calculer un flux sortant à travers une surface fermée**
1. Vérifier que $\partial\Omega$ est fermée, $F\in C^1$ sur $\overline\Omega$ (attention aux singularités).
2. Calculer $\operatorname{div}F$ (souvent simplifie énormément).
3. Choisir les coordonnées (sphériques, cylindriques, ou bornes cartésiennes) et intégrer $\iiint_\Omega\operatorname{div}F\,dV$ (jacobien : $r$ en cylindriques, $r^2\sin\varphi$ en sphériques ; utiliser la parité en $x,y$ pour annuler des termes).
4. Conclure : flux sortant $=\iiint\operatorname{div}F$. Si on demande le flux **entrant**, changer de signe.

**B. Vérifier le théorème (calculer les deux côtés)**
1. Côté volume : comme ci-dessus.
2. Côté surface : décomposer $\partial\Omega=\Sigma_1\cup\dots$ ; pour chaque morceau, paramétrer, calculer $N=\sigma_u\wedge\sigma_v$, **déterminer si $N$ est extérieure ou intérieure** (test sur un point), prendre $\pm N$, calculer $\iint F\cdot(\pm N)$.
3. Sommer ; comparer.

**C. Astuce « fermer la surface puis soustraire »** (surface ouverte $S$ ou calcul pénible)
1. Compléter $S$ par une surface simple $S'$ (disque, plan) pour obtenir $\partial\Omega=S\cup S'$.
2. Flux sortant total $=\iiint_\Omega\operatorname{div}F$.
3. $\displaystyle\iint_S F\cdot\nu_{\text{ext}}=\iiint_\Omega\operatorname{div}F-\iint_{S'}F\cdot\nu_{\text{ext}}$ ; si $F\cdot\nu\equiv0$ sur $S'$, ou si $S'$ est plate, c'est très facile.
4. Adapter l'orientation finale à la direction demandée.

**D. Volume par le bord** : $\operatorname{vol}(\Omega)=\frac13\iint_{\partial\Omega}x\cdot\nu\,ds$ (ou avec $G_i$) quand la paramétrisation du bord est plus simple que celle du volume.

**E. Domaine avec trou / champ singulier** : retirer la singularité par une petite sphère $S_\varepsilon$ (normale vers le centre), appliquer le théorème sur le domaine troué.

## Exemples

> [!example] Exemple 6.4 — Boule unité, $F=(xy,y,z)$
> **Volume.** $\operatorname{div}F=y+2$. En sphériques $y=r\sin\theta\sin\varphi$ ; le terme en $y$ est impair donc d'intégrale $0$ :
> $$\iiint_\Omega(y+2)=2\operatorname{vol}(B_1)=2\cdot\tfrac43\pi=\tfrac83\pi .$$
> (Le livre le calcule explicitement : $\int_0^1\!\int_0^{2\pi}\!\int_0^\pi(2+r\sin\theta\sin\varphi)r^2\sin\varphi\,d\varphi\,d\theta\,dr=\frac83\pi$.)
> **Surface.** $\sigma_\theta\wedge\sigma_\varphi=-\sin\varphi\,\sigma$ est **intérieure**, donc $\nu=-(\sigma_\theta\wedge\sigma_\varphi)=\sin\varphi\,\sigma$ (avec $\nu\,ds=\sigma\sin\varphi\,d\theta\,d\varphi$). Sur la sphère unité $F\cdot\sigma=x^2y+y^2+z^2$.
> $\iint x^2y\,ds=0$ (impair en $y$) ; $\iint(y^2+z^2)\,ds=\frac23\cdot4\pi=\frac83\pi$ (par symétrie $\iint x^2=\iint y^2=\iint z^2=\frac{4\pi}3$). Total $\frac83\pi$ : les deux côtés coïncident.

> [!example] Exemple 6.5 — Cylindre, $F=(x^2,0,0)$
> $\Omega=\{x^2+y^2<1,\ 0<z<1\}$, $\operatorname{div}F=2x$. Cylindriques : $\int_0^1\!\int_0^{2\pi}\!\int_0^1 2r\cos\theta\,r\,dr\,d\theta\,dz=0$ (car $\int_0^{2\pi}\cos\theta=0$).
> Surface : trois morceaux. Disques $z=0$ ($N=(0,0,r)$, intérieure donc $\nu=(0,0,-1)$) et $z=1$ ($\nu=(0,0,1)$) : $F\cdot\nu=0$ car $F_3=0$. Cylindre latéral : $\nu=(\cos\theta,\sin\theta,0)$, $F\cdot\nu=\cos^3\theta$, $\int_0^{2\pi}\cos^3\theta\,d\theta=0$. Total $0$ des deux côtés.

> [!example] Exercice 6.1 corrigé — Boule unité, $F=(xz,y,y)$
> $\operatorname{div}F=z+1$ ; $z=r\cos\varphi$ impair, donc $\iiint=\operatorname{vol}=\frac{4\pi}3$ (explicite : $\int_0^1\!\int_0^{2\pi}\!\int_0^\pi(r\cos\varphi+1)r^2\sin\varphi=\frac{4\pi}3$).
> Surface : $\nu=\sigma$, $F\cdot\sigma=x^2z+y^2+yz$ ; $\iint x^2z=0$ (impair en $z$), $\iint yz=0$, $\iint y^2=\frac{4\pi}3$. Total $\frac{4\pi}3$.

> [!example] Fermer la surface — flux sur le cône (Exercice 5.2 revisité)
> $F=(x^2,y^2,z^2)$, $S=\{z=\sqrt{x^2+y^2},\ 0\le z\le1\}$, flux **ascendant** (cf. [[05_Integrales_De_Surface]] : réponse directe $\frac\pi2$).
> Fermer par le disque $S'=\{z=1,\ x^2+y^2\le1\}$ : $\Omega=\{r<z<1\}$. $\operatorname{div}F=2(x+y+z)$ ; $x,y$ impairs, donc $\iiint_\Omega\operatorname{div}F=2\iiint z=2\int_0^1z\cdot\pi z^2\,dz=\frac\pi2$ (la tranche à hauteur $z$ est un disque d'aire $\pi z^2$).
> Sur $S'$ : $\nu=(0,0,1)$ extérieure, $F\cdot\nu=z^2=1$, flux $=\pi$.
> Flux sortant par le cône $=\frac\pi2-\pi=-\frac\pi2$. Or la normale **extérieure** du cône est dirigée vers le bas/extérieur ($z$ négatif), tandis que « ascendante » est l'opposée : flux ascendant $=+\frac\pi2$ ✓ (cohérent avec le calcul direct).

> [!example] Exercice 6.3 corrigé — Tétraèdre unité, $F=(xy,yz,xz)$
> $\operatorname{div}F=x+y+z$. Le tétraèdre est $0<x,y,z$, $x+y+z<1$. Volume $\frac16$, barycentre $(\frac14,\frac14,\frac14)$, donc $\iiint(x+y+z)=\frac34\cdot\frac16=\frac18$.
> Surface : sur $x=0$ : $F\cdot\nu=-F_1=0$ ; sur $y=0$ : $-F_2=0$ ; sur $z=0$ : $-F_3=0$ ; sur la face oblique $x+y+z=1$, $N=(1,1,1)$ (extérieure), $F\cdot N=xy+y(1-x-y)+x(1-x-y)$, intégré sur le triangle : $\frac18$ ✓.

> [!example] Exercice 6.5 corrigé — Cylindre de rayon $2$, hauteur $2$, $F=(x^2,-y^2,z^2)$
> $\operatorname{div}F=2x-2y+2z$ ; seul $2z$ survit : $\iiint2z\,dV=\int_0^2 2z\cdot\pi\cdot4\,dz=16\pi$ (aire de la tranche $4\pi$, $\int_0^22z=4$).
> Surface : couvercle $z=2$ : $F\cdot\nu=z^2=4$, aire $4\pi$, flux $16\pi$ ; base $z=0$ : $F\cdot\nu=-z^2=0$ ; latéral : $\int(4\cos^3\theta+\dots)$ nul par symétrie. Total $16\pi$.

> [!example] Champ singulier — flux de $x/\lVert x\rVert^3$ à travers un cube centré à l'origine
> Calcul direct pénible (6 faces). Par la méthode E : le flux sortant d'un cube (ou de tout domaine contenant $0$) vaut $4\pi$ ; par symétrie chaque face du cube porte $4\pi/6=\frac{2\pi}3$.

## Réflexes QCM

- **Calculer $\operatorname{div}F$ d'abord.** Si $\operatorname{div}F=0$ : flux sortant nul pour toute surface fermée bornant un domaine où $F$ est $C^1$ (et la singularité de $x/\lVert x\rVert^3$ donne $4\pi$ dès que $0$ est à l'intérieur).
- Flux sortant de $x$ (position) : $3\operatorname{vol}(\Omega)$ ; de $(x,0,0)$ : $\operatorname{vol}$.
- Parité : sur un domaine symétrique, $\iiint x\,dV=0$ si $\Omega$ est symétrique en $x\mapsto-x$ ; de même pour $y,z$ et pour des produits impairs.
- $\iiint c\,dV=c\cdot\operatorname{vol}$ ; boule : $\frac43\pi R^3$ ; cylindre : $\pi R^2H$ ; cône : $\frac13\pi R^2H$.
- Si $F\cdot\nu=0$ sur une face (face plane perpendiculaire à une composante nulle de $F$), cette face ne contribue pas.
- Flux d'un champ **constant** $c$ à travers une surface fermée : $0$.
- Surface non fermée + flux demandé ? Penser à fermer, mais surveiller les faces ajoutées.
- Signe : normale **extérieure** pour le théorème ; le flux « entrant » $=-$flux sortant.
- (G1) avec $v=1$ : $\iiint\Delta u=\iint\partial_\nu u$ ; harmonique ($\Delta u=0$) $\Rightarrow\iint\partial_\nu u=0$.

## Pièges

> [!warning] À éviter
> - **Singularité à l'intérieur** (p. ex. $x/\lVert x\rVert^3$ avec $0\in\Omega$) : $F\notin C^1(\overline\Omega)$, le théorème ne s'applique pas ; $\iiint\operatorname{div}F=0$ mais le flux vaut $4\pi$.
> - **Normale extérieure** : $\sigma_\theta\wedge\sigma_\varphi$ de la sphère est intérieure ; celles du couvercle inférieur ($z=0$, $N=(0,0,r)$) aussi. Vérifier chaque morceau.
> - Pour un domaine avec **trou**, la normale sur la cavité pointe vers l'intérieur de la cavité (extérieure à $\Omega$) : le flux sur cette partie compte avec ce signe.
> - Oublier une face (cône + couvercle, tétraèdre à 4 faces).
> - Jacobiens : cylindriques $r$, sphériques $r^2\sin\varphi$ ; ne pas les oublier dans $\iiint\operatorname{div}F$.
> - $\Omega$ doit être borné et le bord fermé ; le théorème ne vaut pas pour une surface ouverte (utiliser Stokes ou fermer).
> - Dans (G1), $\operatorname{grad}u\cdot\operatorname{grad}v$ et non $\Delta u\Delta v$ ; dans (G2) le signe est $v\partial_\nu u-u\partial_\nu v$.
> - Théorème 6.2 : $F$ de classe $C^1$ requise ; $u,v\in C^2$ pour Green.

## Liens

- [[01_Operateurs_Differentiels]] — $\operatorname{div}$, $\Delta=\operatorname{div}\operatorname{grad}$, Th. 1.2 (formule du produit).
- [[04_Theoreme_De_Green]] — version plane du même principe (flux de $F$ à travers $\partial D$ $=\iint\operatorname{div}F$).
- [[05_Integrales_De_Surface]] — calculs de flux, paramétrisations, orientation.
- [[07_Theoreme_De_Stokes]] — l'autre grand théorème (rotationnel).
- [[08_Appendice_Topologie_Courbes_Surfaces]] — surfaces, orientabilité, domaines réguliers.
- [[_MATH-203]]
