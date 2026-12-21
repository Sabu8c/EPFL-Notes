---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-21
updated: 2026-12-21
chapters: [8]
source: ["Analyse_Avancée_Pour_Ingénieurs_----_(I_Analyse_vectorielle).pdf"]
tags: [topologie, ouvert, ferme, connexe, simplement-connexe, courbes, surfaces, orientabilite, moebius, jacobien, coordonnees-polaires, coordonnees-spheriques]
---

# 08 — Appendice : topologie, courbes, surfaces, changements de variables

> [!info] Scope
> Chapitre 8 du livre (pp. 103-122) : 8.1 topologie (Déf. 8.1, 8.4, Prop. 8.2, Ex. 8.3, 8.5), 8.2 espaces de fonctions (Déf. 8.6, 8.7), 8.3 courbes (Déf. 8.8, 8.9, Ex. 8.10-8.11), 8.4 surfaces (Déf. 8.12-8.14, Ex. 8.15-8.22), 8.5 changements de variables (Ex. 8.23-8.25).
> **Examinable** : vocabulaire (ouvert, fermé, connexe, simplement connexe, convexe), orientation positive du bord, normale et bord des surfaces usuelles, orientabilité (Möbius), jacobiens polaire/cylindrique/sphérique. **Pour lecture** : convergence uniforme, détails des définitions $C^k(\overline\Omega)$.
> Utilisé partout : [[03_Champs_Derivant_Potentiel]] (simplement connexe), [[04_Theoreme_De_Green]], [[05_Integrales_De_Surface]], [[06_Theoreme_De_La_Divergence]], [[07_Theoreme_De_Stokes]]. Index : [[_MATH-203]].

## Intuition

> [!tip] Le dictionnaire visuel
> - **Ouvert** : « sans sa peau » ; de chaque point on peut faire un petit pas dans toutes les directions sans sortir. **Fermé** : « avec sa peau » ; il contient son bord.
> - **Convexe** : le segment entre deux points reste dedans (pas de creux). **Connexe** : d'un seul morceau (on relie deux points par un chemin dans $A$). **Simplement connexe** : d'un seul morceau et **sans trou qui empêche de contracter une boucle** ; dans $\mathbb R^2$ : « pas de trou ».
> - Pourquoi on s'en soucie : « $\operatorname{rot}F=0\Rightarrow F$ dérive d'un potentiel » n'est vrai que si le domaine est simplement connexe ([[03_Champs_Derivant_Potentiel]]).
> - **Surface orientable** : on peut choisir un côté « haut » de façon continue partout (sphère : dedans/dehors). **Möbius** : un seul côté, pas orientable, donc pas de flux ni de Stokes dessus.
> - **Jacobien** : facteur d'étirement local de l'aire (ou du volume) quand on change de coordonnées ; c'est lui qui apparaît dans $r\,dr\,d\theta$.

## Définitions & formules

### Topologie (Déf. 8.1, Prop. 8.2)

Boule : $B_R(x)=\{y\in\mathbb R^n:\Vert y-x\Vert<R\}$, $\Vert z\Vert=\big(\sum z_i^2\big)^{1/2}$. Soit $A\subset\mathbb R^n$.

| Notion | Définition | Image |
|---|---|---|
| ouvert (open) | $\forall x\in A,\ \exists\varepsilon>0,\ B_\varepsilon(x)\subset A$ | disque sans son cercle |
| complémentaire | $A^c=\mathbb R^n\setminus A$ | |
| fermé (closed) | $A^c$ ouvert | disque avec son cercle |
| frontière / bord $\partial A$ | $x$ tel que $\forall\varepsilon>0$, $B_\varepsilon(x)$ rencontre $A$ **et** $A^c$ | le cercle autour du disque |
| adhérence $\overline A$ | plus petit fermé contenant $A$ | $A$ + sa frontière |
| intérieur $\operatorname{int}A$ | plus grand ouvert contenu dans $A$ | $A$ privé de sa frontière |

Prop. 8.2 : $\operatorname{int}A\subset A\subset\overline A$ et $\overline A=A\cup\partial A$ (et $\operatorname{int}A=A\setminus\partial A$).

> [!warning] « Ouvert » et « fermé » ne sont pas contraires
> $[a,b)$ n'est **ni ouvert ni fermé**. $\mathbb R^n$ et $\emptyset$ sont **à la fois** ouverts et fermés (et ce sont les seuls en $\mathbb R^n$, Ex. 8.3 (i)).

Exemples du livre (Ex. 8.3) :
- $n=1$ : $[a,b]$ fermé ; $(a,b)$ ouvert ; $[a,b)$, $(a,b]$ ni l'un ni l'autre ; le bord de chacun est $\{a,b\}$.
- $n\ge2$ : $\mathbb R^n$ ouvert et fermé ; $\{x\}$ fermé ; $B_R(x)$ et $\mathbb R^n\setminus\{0\}$ ouverts ; $\overline B_R(x)=\{\Vert x-y\Vert\le R\}$ fermé ; $\partial B_R(x)$ = la sphère de rayon $R$.

> [!example] Mini-exemple : tout calculer sur un ensemble
> $A=(0,1]\cup\{2\}\subset\mathbb R$. Intérieur : $(0,1)$ (le point isolé $2$ n'a pas de petite boule dans $A$, et $1$ non plus car $1+\varepsilon\notin A$). Adhérence : $[0,1]\cup\{2\}$. Frontière : $\{0,1,2\}$. $A$ n'est ni ouvert ($1\in A$ sans boule) ni fermé ($0\notin A$ mais $0\in\overline A$). Contrôle : $\overline A=A\cup\partial A=(0,1]\cup\{2\}\cup\{0,1,2\}=[0,1]\cup\{2\}$.

### Convexe, connexe, simplement connexe (Déf. 8.4)

| Notion | Définition | Contre-exemple type |
|---|---|---|
| convexe | $\forall x,y\in A,\ \forall t\in[0,1]:(1-t)x+ty\in A$ (segment $[x,y]\subset A$) | un croissant ; $[0,1]\cup[2,3]$ |
| connexe (par arcs) | $\forall x,y\in A$ il existe une courbe continue $\gamma:[a,b]\to A$ reliant $x$ à $y$ | $[0,1]\cup[2,3]$ ; deux disques disjoints |
| domaine | ouvert **et** connexe | |
| simplement connexe | connexe, et deux courbes simples de mêmes extrémités dans $A$ se déforment continûment l'une en l'autre **sans sortir de $A$** | disque percé, couronne |

Remarques (livre) :
- $\text{convexe}\Rightarrow\text{simplement connexe}\Rightarrow\text{connexe}$ (aucune réciproque).
- En $n=1$ : connexe $\Leftrightarrow$ convexe $\Leftrightarrow$ intervalle ; « simplement connexe » n'a pas d'intérêt.
- Dans $\mathbb R^2$ : simplement connexe $\approx$ « sans trou ». **Attention en $\mathbb R^3$ ce n'est plus vrai** (voir ci-dessous : $\mathbb R^3\setminus\{0\}$ a un « trou » mais est simplement connexe, car on contourne un point).
- Certains auteurs n'incluent pas « connexe » dans « simplement connexe ».
- Connexe par arcs $\Rightarrow$ connexe ; équivalents pour un ouvert.

Exemples (Ex. 8.5) :

| Ensemble | convexe | simplement connexe | connexe |
|---|---|---|---|
| intervalles, $\mathbb R$, $B_R(x)$, $\mathbb R^n$ | oui | oui | oui |
| $\mathbb R^2\setminus\{(0,0)\}$ | non | **non** | oui |
| $\mathbb R^2\setminus\{y=0,\ x\le0\}$ (plan fendu) | non | **oui** | oui |
| $\mathbb R^3\setminus\{(0,0,0)\}$ | non | **oui** | oui |
| $\mathbb R^3\setminus\{x=y=0\}$ (privé de l'axe $Oz$) | non | **non** | oui |
| couronne $\{1<\Vert x\Vert<2\}\subset\mathbb R^2$ | non | non | oui |
| deux disques disjoints | non | non | **non** |

Le contre-exemple classique : $F=\dfrac{(-y,x)}{x^2+y^2}$ sur $\mathbb R^2\setminus\{0\}$ (ou $\dfrac{(-y,x,0)}{x^2+y^2}$ sur $\mathbb R^3\setminus Oz$) vérifie $\operatorname{rot}F=0$ mais $\oint_{\text{cercle}}F\cdot dl=2\pi\neq0$ : pas de potentiel.

### Espaces de fonctions (Déf. 8.6-8.7)

- $C^k(\Omega)$ : fonctions $k$ fois continûment dérivables sur l'ouvert $\Omega$ ($C^0$ = continues). $C^k(\Omega;\mathbb R^m)$ : champs dont chaque composante est $C^k$.
- $f\in C^0(\overline\Omega)$ : $f$ continue sur $\Omega$ et se **prolonge continûment (et de façon bornée)** à $\overline\Omega$.
- $f\in C^k(\overline\Omega)$, $k\ge1$ : il existe un ouvert $A\supset\overline\Omega$ et $g\in C^k(A)$ avec $g\vert_{\overline\Omega}=f$ (c'est la définition du livre ; d'autres exigent seulement un prolongement continu des dérivées, équivalent si $\Omega$ est régulier, par ex. convexe).
- $f$ **continue par morceaux** sur $[a,b]$ : subdivision $a=a_0<\dots<a_{n+1}=b$, $f$ continue sur chaque $(a_i,a_{i+1})$ avec limites finies à gauche et à droite en chaque $a_i$.
- Convergence ponctuelle ($\varepsilon$ dépend de $x$) vs **uniforme** ($\varepsilon$ ne dépend pas de $x$) : $\forall\varepsilon\,\exists k_\varepsilon\,\forall k\ge k_\varepsilon\,\forall x:\vert f_k-f\vert\le\varepsilon$. Uniforme $\Rightarrow$ ponctuelle.

> [!tip] Pourquoi $C^1(\overline\Omega)$ dans Green / Gauss
> Les théorèmes intègrent sur $\Omega$ **et** sur son bord : le champ doit rester $C^1$ jusqu'au bord (donc se prolonger un peu au-delà).

### Courbes (Déf. 8.8, 8.9, Ex. 8.10-8.11), $n\ge2$

| Notion | Définition |
|---|---|
| courbe simple | $\Gamma=\gamma(I)$, $\gamma:I\to\mathbb R^n$ continue, injective sur $\operatorname{int}I$ (et $\gamma(t_1)\ne\gamma(t_2)$ si $t_1\ne t_2$ et l'un est intérieur) : la courbe ne se recoupe pas |
| courbe simple fermée | $I=[a,b]$ et $\gamma(a)=\gamma(b)$ (le seul point double autorisé) |
| courbe régulière | $\gamma\in C^1([a,b];\mathbb R^n)$ et $\Vert\gamma'(t)\Vert\neq0$ partout (vitesse jamais nulle, tangente définie) |
| régulière par morceaux | $\gamma$ continue, $C^1$ avec $\gamma'\ne0$ sur chaque $[a_i,a_{i+1}]$ (coins permis) |
| courbe opposée $-\Gamma$ | $\tilde\gamma(t)=\gamma(a+b-t)$ : même trace, sens inversé |

Théorème de Jordan (notation) : une courbe simple fermée $\Gamma\subset\mathbb R^2$ borde un unique ouvert borné $\Omega=\operatorname{int}\Gamma$ avec $\partial\Omega=\Gamma$.

**Orientation positive (Déf. 8.9).** $\Gamma=\gamma([a,b])$ est orientée positivement si $\nu=(\gamma_2',-\gamma_1')$ est normale **extérieure** à $\Omega=\operatorname{int}\Gamma$ : pour $\varepsilon$ petit, $x+\varepsilon\nu\notin\Omega$ ($\in\Omega^c$) et $x-\varepsilon\nu\in\Omega$. Version courte : en avançant sur $\Gamma$, **$\Omega$ est à gauche** (sens trigonométrique pour un cercle).

> [!tip] Vérifier en 5 secondes
> Cercle $\gamma(\theta)=(\cos\theta,\sin\theta)$, $\gamma'=(-\sin\theta,\cos\theta)$, $\nu=(\gamma_2',-\gamma_1')=(\cos\theta,\sin\theta)=\gamma$ : pointe vers l'extérieur $\Rightarrow$ sens $\theta:0\to2\pi$ positif. La normale extérieure = tangente tournée de $90^\circ$ dans le sens horaire.

Ex. 8.10 : le graphe $\{(x,u(x))\}$ d'une $u\in C^1$ est une courbe simple régulière. Ex. 8.11 : le cercle unité est simple, fermée, régulière avec $\gamma(\theta)=(\cos\theta,\sin\theta)$, $\theta\in[0,2\pi]$.

### Surfaces (Déf. 8.12-8.14)

**Surface régulière (Déf. 8.12).** Il existe un domaine $A\subset\mathbb R^2$ dont le bord $\partial A$ est une courbe simple fermée régulière par morceaux, et $\sigma=(\sigma^1,\sigma^2,\sigma^3):\overline A\to\mathbb R^3$ avec
- $\sigma\in C^1(\overline A;\mathbb R^3)$ ;
- $\sigma(\overline A)=\Sigma$ et $\sigma$ injective dans $A$ ;
- $\sigma_u\wedge\sigma_v\neq0$ partout (soit $\Vert\sigma_u\wedge\sigma_v\Vert\ne0$), où
$\sigma_u\wedge\sigma_v=(\sigma^2_u\sigma^3_v-\sigma^3_u\sigma^2_v,\ \sigma^3_u\sigma^1_v-\sigma^1_u\sigma^3_v,\ \sigma^1_u\sigma^2_v-\sigma^2_u\sigma^1_v)$.
Normale unité : $\nu=\dfrac{\sigma_u\wedge\sigma_v}{\Vert\sigma_u\wedge\sigma_v\Vert}$. Bord : $\partial\Sigma=\sigma(\partial A)$.
Remarque : $\nu$ est unique au signe près ; échanger $(u,v)\to(v,u)$ change le signe ($\sigma_v\wedge\sigma_u=-\sigma_u\wedge\sigma_v$). $\partial\Sigma$ est indépendant de la paramétrisation.

**Surface régulière par morceaux (Déf. 8.13).** Réunion de morceaux réguliers $\Sigma_1,\dots,\Sigma_m$ sans recouvrement d'intérieur, dont les bords communs sont des points ou des courbes simples régulières par morceaux, 2 morceaux quelconques reliables par une courbe, et le bord $\partial\Sigma$ = union des courbes appartenant à **un seul** $\partial\Sigma_i$ (finie, disjointe, fermées). Exemple : le cube.

**Orientable (Déf. 8.14).** $\Sigma$ orientable $\Leftrightarrow$ il existe un champ de normales unitaires **continu** sur tout $\Sigma$ (par morceaux continu pour les surfaces par morceaux). Le choix s'appelle une orientation, noté $(\Sigma,\nu)$. Avec $\nu=\sigma_u\wedge\sigma_v/\Vert\cdot\Vert$, le sens de $\partial\Sigma$ induit est celui obtenu en parcourant $\partial A$ **positivement**. Règle pratique : observateur sur $\partial\Sigma$, tête dans le sens de $\nu$, la surface est **à sa gauche**.

**Astuce du livre pour le bord.** Si $\sigma:A\to\Sigma$ est une paramétrisation globale, $\partial\Sigma=\sigma(\partial A)$ où on retire les morceaux parcourus **deux fois en sens opposés** et les **points** ; le sens est celui de $\partial A$ positif.

### Catalogue des surfaces (Ex. 8.15-8.22)

| Surface | Paramétrisation | $\sigma_a\wedge\sigma_b$ / normale | Bord et sens |
|---|---|---|---|
| Graphe $z=f(x,y)$, $f\in C^1(\overline A)$ | $\sigma(x,y)=(x,y,f)$ | $(-f_x,-f_y,1)$, normale **vers le haut** ; $\nu=\dfrac{(-f_x,-f_y,1)}{\sqrt{1+f_x^2+f_y^2}}$ | $\{(x,y,f):(x,y)\in\partial A\}$, positif |
| Sphère $\Vert x\Vert=1$ | $(\cos\theta\sin\varphi,\sin\theta\sin\varphi,\cos\varphi)$, $A=(0,2\pi)\times(0,\pi)$ | $-\sin\varphi\,\sigma$ : **intérieure** ($\nu=-\sigma$) | $\partial\Sigma=\emptyset$ ($\Gamma_1,\Gamma_3$ = pôles, $\Gamma_4=-\Gamma_2$) |
| Demi-sphère $z\ge0$ | idem, $\varphi\in(0,\pi/2)$ | $-\sin\varphi\,\sigma$ (intérieure) | cercle $z=0$, sens **négatif** ; en graphe $\tilde\sigma=(x,y,\sqrt{1-x^2-y^2})$ : sens positif |
| Cylindre $0\le z\le1$ | $(\cos\theta,\sin\theta,z)$, $A=(0,2\pi)\times(0,1)$ | $(\cos\theta,\sin\theta,0)$ : **extérieure**, déjà unitaire | $\Gamma_1$ ($z=0$) positif, $\Gamma_3$ ($z=1$) négatif ; couture $x=1,y=0$ s'annule |
| Tore $0<a<R$ | $((R+a\cos\varphi)\cos\theta,(R+a\cos\varphi)\sin\theta,a\sin\varphi)$, $A=(0,2\pi)^2$ | $a(R+a\cos\varphi)(\cos\theta\cos\varphi,\sin\theta\cos\varphi,\sin\varphi)$ : **extérieure** | $\emptyset$ (les 4 côtés s'annulent deux à deux) |
| Cône $z^2=x^2+y^2$, $0\le z\le1$ | $(z\cos\theta,z\sin\theta,z)$, $A=(0,2\pi)\times(0,1)$ | $(z\cos\theta,z\sin\theta,-z)$ : vers le bas / l'extérieur | cercle $z=1$, sens **négatif** ; en graphe $(x,y,\sqrt{x^2+y^2})$ pas $C^1$ en $0$ |
| Cube $\partial[0,1]^3$ | 6 faces planes | $C^1$ par morceaux, extérieure : $(0,0,-1),(0,0,1),(0,-1,0),(0,1,0),(-1,0,0),(1,0,0)$ pour $z=0,z=1,y=0,y=1,x=0,x=1$ | $\emptyset$ |
| Ruban de Möbius | $\sigma(\theta,r)=\big((1+r\sin\tfrac\theta2)\cos\theta,\ (1+r\sin\tfrac\theta2)\sin\theta,\ r\cos\tfrac\theta2\big)$, $A=(0,2\pi)\times(-\tfrac12,\tfrac12)$ | voir ci-dessous | **non orientable** |

> [!warning] Convention sphérique du livre
> Le livre écrit $\sigma(\theta,\varphi)=(\cos\theta\sin\varphi,\sin\theta\sin\varphi,\cos\varphi)$ : **$\theta\in[0,2\pi]$ est l'azimut** (autour de $Oz$) et **$\varphi\in[0,\pi]$ est l'angle polaire** (mesuré depuis $Oz$). C'est l'inverse de la convention « physique » ISO où $\theta$ est polaire. Toujours relire quelle lettre est laquelle dans un énoncé.
> De plus, $(\theta,\varphi)$ dans cet ordre donne la normale **intérieure** ; si on veut l'extérieure, on utilise $(\varphi,\theta)$ ou on prend $-\sigma_\theta\wedge\sigma_\varphi=\sin\varphi\,\sigma$.

> [!example] Möbius n'est pas orientable (Ex. 8.22)
> $\sigma(0,r)=(1,0,r)=\sigma(2\pi,-r)$ : le bord gauche et le bord droit de $A$ sont recollés avec un retournement ($r\to-r$).
> En $r=0$ : $\sigma_\theta=(-\sin\theta,\cos\theta,0)$, $\sigma_r=(\sin\tfrac\theta2\cos\theta,\sin\tfrac\theta2\sin\theta,\cos\tfrac\theta2)$, donc
> $\sigma_\theta\wedge\sigma_r\big\vert_{r=0}=\big(\cos\theta\cos\tfrac\theta2,\ \sin\theta\cos\tfrac\theta2,\ -\sin\tfrac\theta2\big)$ (norme $1$).
> $\theta=0$ : $\nu=(1,0,0)$ ; $\theta=2\pi$ : $\nu=(-1,0,0)$. Pourtant $\sigma(0,0)=\sigma(2\pi,0)=(1,0,0)$ : deux normales différentes au **même point**. Donc aucun champ de normales continu : non orientable. Aucun côté « haut » global ; si on glisse une normale tout le tour, elle revient inversée.

### Changements de variables (§ 8.5)

Soit $\Omega\subset\mathbb R^n$ ouvert, $u:\Omega\to u(\Omega)$ de classe $C^1$, injective, avec $\det\nabla u(x)\ne0$ partout (matrice jacobienne $(\partial u^i/\partial x_j)$). Le **jacobien** est $\vert\det\nabla u(x)\vert$ et
$$\int_{u(\Omega)}f(y)\,dy=\int_\Omega f(u(x))\,\vert\det\nabla u(x)\vert\,dx .$$
Les trois exemples classiques ne remplissent pas toutes les hypothèses (singularités sur des ensembles de mesure nulle, ex. $r=0$) mais la formule reste valable.

| Coordonnées | Transformation | Jacobien | Élément de volume / d'aire |
|---|---|---|---|
| polaires ($n=2$) $r\ge0,\theta\in[0,2\pi]$ | $x_1=r\cos\theta,\ x_2=r\sin\theta$ | $\det\begin{pmatrix}\cos\theta&-r\sin\theta\\ \sin\theta&r\cos\theta\end{pmatrix}=r$ | $dx\,dy=r\,dr\,d\theta$ |
| cylindriques ($n=3$) $r\ge0,\theta\in[0,2\pi],z\in\mathbb R$ | $x_1=r\cos\theta,\ x_2=r\sin\theta,\ x_3=z$ | $r$ | $dV=r\,dr\,d\theta\,dz$ |
| sphériques ($n=3$) $r\ge0,\theta\in[0,2\pi],\varphi\in[0,\pi]$ | $x_1=r\cos\theta\sin\varphi,\ x_2=r\sin\theta\sin\varphi,\ x_3=r\cos\varphi$ | $\vert\det\nabla u\vert=r^2\sin\varphi$ | $dV=r^2\sin\varphi\,dr\,d\theta\,d\varphi$ |

Liens avec les surfaces ([[05_Integrales_De_Surface]]) : sphère de rayon $R$ : $\Vert\sigma_\theta\wedge\sigma_\varphi\Vert=R^2\sin\varphi$ ; cylindre de rayon $R$ : $R$ ; tore : $a(R+a\cos\varphi)$.

> [!tip] Pourquoi $\sin\varphi\ge0$ dans le jacobien
> $\varphi\in[0,\pi]$ donc $\sin\varphi\ge0$ et la valeur absolue est inutile. Si on utilisait la convention physique ($\theta$ polaire), on aurait $r^2\sin\theta$ avec $\theta$ polaire : le facteur $\sin$ porte toujours sur **l'angle polaire**.

Variante utile (non dans le livre, se redémontre) : ellipse $x=ar\cos\theta,\ y=br\sin\theta$ : jacobien $abr$.

## Méthode

> [!tip] Recettes
> **A. Classer un ensemble** : (1) dessiner ; (2) repérer les points frontière ; (3) ouvert si aucun point frontière n'appartient à $A$, fermé si tous y sont ; (4) convexe : tester deux points « éloignés » ; (5) simplement connexe : en $\mathbb R^2$ chercher un trou (point enlevé, couronne) ; en $\mathbb R^3$ : un **point** enlevé ne casse pas, une **droite/axe** enlevé casse.
> **B. Normale et bord d'une surface** : (1) paramétrer ; (2) calculer $\sigma_u\wedge\sigma_v$ ; (3) écrire les 4 côtés de $\partial A$ ($A$ rectangle) ou $\partial A$ ; (4) éliminer les côtés opposés $\Gamma_i=-\Gamma_j$ et les points ; (5) lire sens de parcours et normale ; (6) contrôler à la main droite.
> **C. Orientabilité** : chercher une paramétrisation globale injective dont $\sigma_u\wedge\sigma_v$ se recolle continûment aux points identifiés ; sinon, comparer la normale en deux paramètres identifiant le même point (Möbius).
> **D. Changement de variables** : (1) choisir les coordonnées adaptées à la symétrie ($x^2+y^2$ $\Rightarrow$ polaires/cylindriques, $x^2+y^2+z^2$ $\Rightarrow$ sphériques) ; (2) réécrire le domaine en bornes de $(r,\theta,\dots)$ ; (3) réécrire $f$ ; (4) multiplier par le jacobien ; (5) intégrer (souvent séparable).

## Exemples

> [!example] Intégrale gaussienne en polaires
> $\iint_{\mathbb R^2}e^{-(x^2+y^2)}\,dx\,dy=\int_0^{2\pi}\!\!\int_0^\infty e^{-r^2}\,r\,dr\,d\theta=2\pi\Big[-\tfrac12e^{-r^2}\Big]_0^\infty=2\pi\cdot\tfrac12=\pi$. Le jacobien $r$ rend l'intégrale élémentaire.

> [!example] Volume d'un cône en cylindriques
> $K=\{x^2+y^2\le z^2,\ 0\le z\le1\}$ : $0\le\theta\le2\pi$, $0\le r\le z\le1$, soit $r\le z\le1$ pour $r\in[0,1]$.
> $\operatorname{vol}=\int_0^{2\pi}\!\!\int_0^1\!\!\int_r^1r\,dz\,dr\,d\theta=2\pi\int_0^1r(1-r)\,dr=2\pi\left(\tfrac12-\tfrac13\right)=\tfrac\pi3$ (c'est $\tfrac13\pi R^2h$ avec $R=h=1$ : cohérent).

> [!example] Moment d'inertie d'une boule en sphériques
> $\iiint_{B_R}(x^2+y^2+z^2)\,dV=\int_0^{2\pi}\!\!\int_0^\pi\!\!\int_0^Rr^2\cdot r^2\sin\varphi\,dr\,d\varphi\,d\theta=2\pi\cdot2\cdot\tfrac{R^5}5=\tfrac{4\pi R^5}5$.
> (Sanity check : avec $f\equiv1$ on trouve $2\pi\cdot2\cdot\tfrac{R^3}3=\tfrac{4\pi R^3}3$, le volume de la boule.)

> [!example] Normale et bord de la demi-sphère, deux paramétrisations
> $\Sigma=\{\Vert x\Vert=1,z\ge0\}$.
> (a) $\sigma(\theta,\varphi)$, $A=(0,2\pi)\times(0,\pi/2)$. $\sigma_\theta\wedge\sigma_\varphi=-\sin\varphi\,\sigma$ (intérieure). Côtés : $\Gamma_1=\sigma(\theta,0)=(0,0,1)$ point ; $\Gamma_2=\sigma(2\pi,\varphi)=(\sin\varphi,0,\cos\varphi)$ ($\varphi:0\to\pi/2$) et $\Gamma_4=\sigma(0,\varphi)$ ($\varphi:\pi/2\to0$) $=-\Gamma_2$ ; $\Gamma_3=\sigma(\theta,\pi/2)=(\cos\theta,\sin\theta,0)$ avec $\theta:2\pi\to0$. Donc $\partial\Sigma=\Gamma_3$, sens **négatif**.
> (b) $\tilde\sigma(x,y)=(x,y,\sqrt{1-x^2-y^2})$ : $\tilde\sigma_x\wedge\tilde\sigma_y=(-f_x,-f_y,1)=\big(\tfrac x{z},\tfrac yz,1\big)$ pointe vers le haut ; $\partial\Sigma=\tilde\sigma(\partial B)$, sens **positif**.
> Les deux sont corrects : normale opposée $\Leftrightarrow$ sens opposé (main droite). ($\tilde\sigma$ n'est pas $C^1$ sur $\overline B$ : $f_x$ explose en $\partial B$, mais le livre accepte.)

> [!example] Normale du tore, vérification
> $\sigma_\theta=(-(R+a\cos\varphi)\sin\theta,(R+a\cos\varphi)\cos\theta,0)$, $\sigma_\varphi=(-a\sin\varphi\cos\theta,-a\sin\varphi\sin\theta,a\cos\varphi)$.
> Composante $e_1$ : $(R+a\cos\varphi)\cos\theta\cdot a\cos\varphi-0$. Composante $e_2$ : $e_2=\sigma^3_\theta\sigma^1_\varphi-\sigma^1_\theta\sigma^3_\varphi=0+(R+a\cos\varphi)\sin\theta\cdot a\cos\varphi$. Composante $e_3$ : $\sigma^1_\theta\sigma^2_\varphi-\sigma^2_\theta\sigma^1_\varphi=(R+a\cos\varphi)a\sin\varphi(\sin^2\theta+\cos^2\theta)$.
> Total : $a(R+a\cos\varphi)(\cos\theta\cos\varphi,\sin\theta\cos\varphi,\sin\varphi)$, de norme $a(R+a\cos\varphi)>0$ car $a<R$ ; la parenthèse est le vecteur unité radial du petit cercle : normale **extérieure**, aire totale $\int_0^{2\pi}\!\int_0^{2\pi}a(R+a\cos\varphi)\,d\theta\,d\varphi=4\pi^2aR$.

## Réflexes QCM

- Disque ouvert : ouvert, pas fermé ; $\overline B_R$ : fermé, pas ouvert ; $[a,b)$ : ni l'un ni l'autre ; $\mathbb R^n$, $\emptyset$ : les deux.
- $\partial B_R(x)$ = sphère ; $\partial(a,b)=\{a,b\}$ ; frontière de $\mathbb R^n$ = $\emptyset$.
- Chaîne : convexe $\Rightarrow$ simplement connexe $\Rightarrow$ connexe. Toute réciproque est fausse.
- $\mathbb R^2\setminus\{0\}$ : pas simplement connexe. $\mathbb R^3\setminus\{0\}$ : simplement connexe. $\mathbb R^3\setminus$ axe : pas simplement connexe. Plan privé d'une demi-droite : simplement connexe.
- Surface fermée (sphère, tore, cube) : $\partial\Sigma=\emptyset$. Cylindre : 2 cercles de sens opposés. Demi-sphère, cône : 1 cercle.
- Möbius : seule surface « classique » non orientable ; une bande ordinaire (cylindre) est orientable.
- Sphère en $(\theta,\varphi)$ : normale intérieure ; tore, cylindre en $(\theta,\cdot)$ : extérieure ; cône : vers le bas.
- Jacobiens à connaître par cœur : polaires $r$ ; cylindriques $r$ ; sphériques $r^2\sin\varphi$ ($\varphi$ polaire) ; surfaces : sphère $R^2\sin\varphi$, cylindre $R$.
- Positif = domaine à gauche = normale extérieure $(\gamma_2',-\gamma_1')$.
- Un bord $\Gamma_4=-\Gamma_2$ : à ignorer ; un côté réduit à un point : à ignorer.

## Pièges

> [!warning] À éviter
> - Croire que « non ouvert » $\Rightarrow$ fermé (et vice versa).
> - Confondre frontière $\partial A$ d'un ensemble de $\mathbb R^n$ (Déf. 8.1, tous les points tout proches de $A$ et de $A^c$) avec le bord $\partial\Sigma=\sigma(\partial A)$ d'une surface (Déf. 8.12) : deux notions distinctes, même symbole. La frontière topologique d'un disque dans $\mathbb R^3$ est tout le disque ; son « bord de surface » est le cercle.
> - Dire « simplement connexe = sans trou » en $\mathbb R^3$ (faux : un point enlevé ne compte pas ; un axe enlevé oui).
> - Oublier $r$ ou $r^2\sin\varphi$ dans les changements de variables ; mettre $\sin\theta$ au lieu de $\sin\varphi$ avec la convention du livre.
> - Bornes d'angle : $\theta\in[0,2\pi]$, $\varphi\in[0,\pi]$ (pas $[0,2\pi]$ pour $\varphi$, ce qui compterait deux fois la sphère).
> - Donner pour la sphère la normale extérieure sans vérifier l'ordre des paramètres (en $(\theta,\varphi)$ elle est **intérieure**).
> - Oublier que le sens du bord dépend de $\nu$ (donc de l'ordre $(u,v)$) : inverser les paramètres inverse le bord.
> - Appliquer un théorème (Green, Gauss, Stokes, potentiel) sans contrôler la régularité $C^1(\overline\Omega)$, l'orientabilité ou le caractère simplement connexe.
> - Croire que $\sigma_\theta\wedge\sigma_z$ du cylindre est toujours unitaire : c'est vrai pour le cylindre de rayon 1 ; pour rayon $R$ la norme vaut $R$.

## Liens

- [[01_Operateurs_Differentiels]], [[02_Integrales_Curvilignes]], [[03_Champs_Derivant_Potentiel]] (simplement connexe, potentiel)
- [[04_Theoreme_De_Green]] (orientation positive, $C^1(\overline\Omega)$), [[05_Integrales_De_Surface]] (paramétrisations, $\sigma_u\wedge\sigma_v$), [[06_Theoreme_De_La_Divergence]] (normale extérieure), [[07_Theoreme_De_Stokes]] (bord induit, main droite)
- Index : [[_MATH-203]]
