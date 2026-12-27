---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-23
updated: 2026-12-23
lectures: [2]
source: ["Contraintes et Déformations relatives en 3D Semaine2 CdM I 2026 après cours.pdf", "Contraintes et Déformations relatives en 3D Semaine2 CdM I 2026.pdf", "Solutions CdM1 Série 2a.pdf", "Solutions CdM1 Série 2b.pdf", "Quiz CdM Parties 1_2.pdf", "Examen DBriand CdM I 2022 Solutions.pdf"]
tags: [deformation-3d, loi-de-hooke, effet-de-poisson, tenseur-des-contraintes, tenseur-des-deformations, equilibre-3d, compressibilite]
---
# 03 — Déformations en 3D et loi de Hooke généralisée

> [!info] Scope
> **Semaine 2** : contraintes en 3D (Partie I, p. 9-50), déformations relatives (*strain*) en 3D (p. 4-26), effet de Poisson (p. 29-35), loi de Hooke généralisée (p. 36-53), équilibre en 3D (p. 54-61).
> **Séries** : [[#Exercices de la série|2a et 2b]]. **Examen** : quiz question 5 (Hooke 3D), examen 2022 Q2e (Poisson sur une jauge).
> **Prérequis** : [[01_Statique_Diagrammes_Des_Forces]], [[02_Contraintes_Deformations_1D]].
> Les numéros « p. » sont les pages du PDF de la semaine 2 « après cours » ; les renvois marqués « Partie I » sont les pages du fichier sans « après cours » (PDF complet).

## Intuition

> [!tip] Un petit cube en chaque point
> Imagine un cube minuscule découpé dans la pièce. Sur ses faces agissent des **contraintes** (*stress*) : des forces par unité de surface. Sous leur effet, le cube change de **longueurs d'arêtes** (déformations normales $\varepsilon$) et d'**angles** (déformations de cisaillement $\gamma$). La loi de Hooke est le dictionnaire entre les deux.

> [!tip] Poisson : on tire d'un côté, ça maigrit des deux autres
> Un élastique étiré s'amincit. Comprimé, un bloc gonfle sur les côtés. Cet effet crée une **déformation sans contrainte**. Si un mur empêche ce gonflement, on obtient l'inverse : une **contrainte sans déformation**.

> [!tip] Isotrope et linéaire : on superpose
> Pour la 3D, on fait trois essais de traction (selon $x$, puis $y$, puis $z$) et on additionne les déformations. C'est toute la démonstration de la loi de Hooke généralisée.

> [!tip] Trois familles d'équations
> **Équilibre** (forces vers contraintes), **constitutive** (contraintes vers déformations, le matériau), **cinématique** (déformations vers déplacements, la géométrie).

## Définitions & formules

### Rappel : contraintes en 1D (S2, p. 9-20, 25-27, Partie I)

**Pourquoi couper la pièce ?** Pour voir les forces internes, donc les contraintes, qui donnent la **déformation** et la **rupture** (contrainte trop élevée) (p. 9). Une même force n'a pas le même effet sur des sections différentes : on divise par l'aire.

$$\sigma=\frac{N}{A_\perp}\qquad\tau=\frac{V}{A_\parallel}\qquad[\text{Pa}=\text{N/m}^2]$$

- $N$ : force interne **normale** à la surface coupée ; $V$ : force interne **tangentielle** (*shear force*), parallèle à la surface (p. 19 écrit aussi $N$ pour elle, p. 20 écrit $V$). La slide 3D note la force interne $F_{int}$ (p. 28 ; complément Moodle « Stress 3D IAST UniColorado »).
- **Convention** : $N$ se dessine **sortant** de la face coupée. Traction : positive ; compression : négative (p. 25).
- **Validité de $\sigma=N/A$** (p. 11) : barre élancée, $L\gg b,t$. Figure à retenir : près du point d'application de $F$, la contrainte est très piquée au centre ; à une distance d'environ $b$, elle est uniforme et vaut $F/(bt)$ (principe de Saint-Venant). Sur la figure p. 10, $\sigma$ est la moyenne $\sigma_{avg}$ sur la section.
- **Force inclinée** d'un angle $\theta$ par rapport à la normale à la coupe (p. 20) : $\sigma=F\cos\theta/A$, $\tau=F\sin\theta/A$.
- **Effet du cisaillement** (p. 21-22) : un carré devient un parallélogramme (selon $x$ ou selon $y$), un cube un parallélépipède : les **angles** changent. Pour un déplacement $\Delta x$ de la face supérieure, à la hauteur $h$ : $\tan\theta=\Delta x/h\approx\gamma$.
- **Hooke 1D** (p. 26-27) : $\sigma=E\varepsilon$, $\tau=G\gamma$, avec $\varepsilon=\Delta L/L$. $E$ (module de Young ou d'élasticité) est la pente de la droite $\sigma(\varepsilon)$ ; $G$ module de cisaillement ou de rigidité. La linéarité n'est valable que jusqu'à une certaine valeur ; au-delà, réponse non linéaire, éventuellement avec hystérèse.
- La mécanique des structures cherche contraintes et déformations d'une structure chargée : elles renseignent sur la rigidité (déformation) et la robustesse (rupture) (p. 27).

### Contraintes en 3D : forces internes et indices (S2, p. 29-37, Partie I)

Les objets réels sont en 3D : il faut des contraintes, des déformations et des modules en 3D, reliés par la **loi de Hooke généralisée**, notée $[\sigma]=[E][\varepsilon]$. Les lois 2D et 1D en sont des cas particuliers (p. 29).

**Construction au point $Q$** (p. 32-35), corps en équilibre statique :
1. Couper par un plan passant par $Q$, de normale **sortante** $\vec n\parallel x$. On garde un morceau et on remplace la partie enlevée par des forces internes réparties, variables en norme et en direction.
2. Prendre une aire $\Delta A$ autour de $Q$, de résultante $\Delta\vec F_{int}$.
3. Projeter : $\Delta F_x$ est normale à la face, $\Delta F_y$ et $\Delta F_z$ sont tangentielles.
4. Diviser par l'aire et passer à la limite :

$$\boxed{\sigma_{xx}=\lim_{\Delta A\to0}\frac{\Delta F_{x,int}}{\Delta A},\qquad\tau_{xy}=\lim_{\Delta A\to0}\frac{\Delta F_{y,int}}{\Delta A},\qquad\tau_{xz}=\lim_{\Delta A\to0}\frac{\Delta F_{z,int}}{\Delta A}}$$

**Indices** (p. 31, 36) : **1er** = orientation du plan coupé (sa normale sortante), **2e** = direction de la force. $\tau_{xy}$ agit sur la face $x$ et pointe selon $y$.

Deux autres coupes (p. 37), même procédure : $\vec n\parallel y$ donne $\sigma_{yy},\tau_{yx},\tau_{yz}$ ; $\vec n\parallel z$ donne $\sigma_{zz},\tau_{zx},\tau_{zy}$. Total : **9 composantes**, 3 normales et 6 de cisaillement (réduites à 3 par symétrie, p. 30). On note $\sigma_x=\sigma_{xx}$.

### Cube des contraintes et convention de signes (S2, p. 38-41, Partie I)

Le cube $dx\,dy\,dz$ (avec $Q$ au centre) a 3 faces positives ($+x,+y,+z$) et 3 faces négatives. Pour l'équilibre, les composantes sur les faces négatives sont **inversées** (p. 38-39).

| | Face $+$ | Face $-$ | Signe de la composante |
|---|---|---|---|
| pointe vers | axe $+$ | axe $-$ | **positif** |
| pointe vers | axe $-$ | axe $+$ | **négatif** |

(« axe » = direction du 2e indice, « face » = 1er indice.) Règle : **signe = (signe de la face) $\times$ (signe de la direction)**.

- **Normale** (p. 40) : $\sigma>0$ en traction (flèches sortantes sur les deux faces), $\sigma<0$ en compression (flèches entrantes).
- **Cisaillement** (p. 41), figure vue selon $-z$ : $\tau_{xy}>0$ monte sur la face $+x$ et descend sur la face $-x$ ; $\tau_{yx}>0$ va à droite sur la face $+y$ et à gauche sur la face $-y$. Les quatre flèches se rejoignent deux à deux aux coins $(+x,+y)$ et $(-x,-y)$. $\tau<0$ : toutes les flèches inversées.

### Matrice des contraintes, réciprocité, cas 2D et 1D (S2, p. 42-45, Partie I)

$$[\sigma]=\begin{pmatrix}\sigma_{x}&\tau_{xy}&\tau_{xz}\\ \tau_{yx}&\sigma_{y}&\tau_{yz}\\ \tau_{zx}&\tau_{zy}&\sigma_{z}\end{pmatrix}$$

Normales sur la diagonale ; ligne = face, colonne = direction de la force.

**Réciprocité** (*shear reciprocity*, p. 43-44), par équilibre des **moments** sur le cube infinitésimal :

$$\boxed{\tau_{xy}=\tau_{yx},\qquad\tau_{xz}=\tau_{zx},\qquad\tau_{yz}=\tau_{zy}}$$

Autour de $z$ : $(\tau_{xy}\,dy\,dz)\,dx=(\tau_{yx}\,dx\,dz)\,dy$. La matrice est donc symétrique : **6 composantes indépendantes** (3 $\sigma$ + 3 $\tau$). Forme vecteur utilisée dans Hooke : $\hat\sigma=(\sigma_x,\sigma_y,\sigma_z,\tau_{xy},\tau_{xz},\tau_{yz})^T$. Vérifie toujours l'ordre des cisaillements donné dans l'énoncé.

| Cas (p. 45) | Hypothèse | Composantes non nulles |
|---|---|---|
| 3D | général | 6 indépendantes |
| 2D, contrainte plane | plaque mince dans $x,y$, chargée dans son plan : tout ce qui porte $z$ est nul | $\sigma_x,\sigma_y,\tau_{xy}$ |
| 1D, uniaxial | barre chargée axialement selon $x$ | $\sigma_x$ |

### État de contrainte en un point et tenseur (S2, p. 46-48, Partie I)

- Trois plans **orthogonaux** passant par un point $O$, avec le vecteur contrainte sur chacune des 3 faces, caractérisent complètement la contrainte en $O$ : c'est la matrice des contraintes (p. 46).
- En **tournant les axes**, on obtient les $\sigma$ et $\tau$ dans n'importe quelle direction (p. 47) : mêmes forces internes, autres nombres. Voir semaine 4, [[06_Transformation_Mohr_Defaillance]].
- La contrainte n'est ni un scalaire ni un vecteur : c'est un **tenseur d'ordre 2**, défini par une norme et **deux directions** (p. 48).
- Scalaires, vecteurs et tenseurs varient d'un point à l'autre : fonctions de la position = **champs**. Le cours utilise les tenseurs par une approche physique et des « recettes ».

### Rappel 1D (S2, p. 5-7)

$$\varepsilon=\frac{L-L_0}{L_0}=\frac{\delta}{L_0}\qquad\text{(moyenne, macroscopique)}$$

Sans unité (m/m ou %). $\varepsilon>0$ en traction, $\varepsilon<0$ en compression.

**En un point** : chaque section se déplace de $u(x)$. Un segment $dx$ devient $dx+u(x+dx)-u(x)$. Avec Taylor au 1er ordre, $u(x+dx)\approx u(x)+u'(x)\,dx$, donc

$$\varepsilon=\lim_{\Delta x\to0}\frac{\Delta u}{\Delta x}=\frac{du}{dx}$$

Un déplacement uniforme ($u$ constant) est un mouvement de corps rigide : aucune déformation. Seul le **gradient** déforme.

### Champ de déplacement et déformations normales (S2, p. 8-14)

Un point $P(x,y,z)$ va en $P'(x+u,\,y+v,\,z+w)$. Les fonctions $u,v,w$ de $(x,y,z)$ forment le **champ de déplacement** (*displacement field*).

$$\boxed{\varepsilon_{x}=\frac{\partial u}{\partial x},\qquad\varepsilon_{y}=\frac{\partial v}{\partial y},\qquad\varepsilon_{z}=\frac{\partial w}{\partial z}}$$

(On note $\varepsilon_x=\varepsilon_{xx}$.) La dérivée devient partielle car $u$ dépend de trois variables.

**Figure à retenir** (p. 13-14) : un rectangle $PQRS$ de côtés $dx,dy$ se transforme en parallélogramme $P'Q'R'S'$ :

| Coin | Nouvelle position |
|---|---|
| $P'$ | $(x+u,\; y+v)$ |
| $Q'$ | $(x+dx+u+\frac{\partial u}{\partial x}dx,\; y+v+\frac{\partial v}{\partial x}dx)$ |
| $R'$ | $(x+u+\frac{\partial u}{\partial y}dy,\; y+dy+v+\frac{\partial v}{\partial y}dy)$ |
| $S'$ | $(x+dx+u+\frac{\partial u}{\partial x}dx+\frac{\partial u}{\partial y}dy,\; y+dy+v+\frac{\partial v}{\partial x}dx+\frac{\partial v}{\partial y}dy)$ |

Alors $\varepsilon_x=(u_{Q'}-u_{P'})/dx$ et $\varepsilon_y=(v_{R'}-v_{P'})/dy$.

### Changement de volume (S2, p. 15)

$$V_f=(1+\varepsilon_x)(1+\varepsilon_y)(1+\varepsilon_z)\,dx\,dy\,dz$$

On néglige les produits de petites déformations :

$$\boxed{\frac{\Delta V}{V}=\varepsilon_x+\varepsilon_y+\varepsilon_z}$$

Les cisaillements ne changent **pas** le volume (au 1er ordre).

### Déformation de cisaillement (S2, p. 16-18, 23-24)

$\gamma$ = **diminution** de l'angle initialement droit, en **radians**.

- Angle pris par le côté horizontal : $\tan\alpha=\dfrac{(\partial v/\partial x)\,dx}{dx+(\partial u/\partial x)\,dx}\approx\dfrac{\partial v}{\partial x}\approx\alpha$
- Angle pris par le côté vertical : $\beta\approx\dfrac{\partial u}{\partial y}$
- Hypothèse : petites déformations ($\partial u/\partial x\ll1$, $\tan\alpha\approx\alpha$).

$$\boxed{\gamma_{xy}=\alpha+\beta=\frac{\partial v}{\partial x}+\frac{\partial u}{\partial y}},\quad\gamma_{xz}=\frac{\partial w}{\partial x}+\frac{\partial u}{\partial z},\quad\gamma_{yz}=\frac{\partial w}{\partial y}+\frac{\partial v}{\partial z}$$

L'angle final vaut $\pi/2-\gamma$. **Angle qui diminue : $\gamma>0$. Angle qui augmente : $\gamma<0$.** Si l'angle initial n'est pas droit, on compare toujours final et initial : $\gamma=\theta_i-\theta_f$.

### Matrice des déformations : tenseur vs ingénierie (S2, p. 19-22, 25-26)

Théorie **infinitésimale** : déplacements très petits devant les dimensions de la pièce. La déformation est un déplacement relatif entre deux points voisins.

$$\boxed{\varepsilon_{kl}=\frac12\left(\frac{\partial u_l}{\partial x_k}+\frac{\partial u_k}{\partial x_l}\right)},\qquad u_i\in\{u,v,w\},\;x_i\in\{x,y,z\}$$

$$[\varepsilon]_{\text{tenseur}}=\begin{pmatrix}\varepsilon_x&\tfrac12\gamma_{xy}&\tfrac12\gamma_{xz}\\ \tfrac12\gamma_{xy}&\varepsilon_y&\tfrac12\gamma_{yz}\\ \tfrac12\gamma_{xz}&\tfrac12\gamma_{yz}&\varepsilon_z\end{pmatrix}\qquad[\varepsilon]_{\text{ing}}=\begin{pmatrix}\varepsilon_x&\gamma_{xy}&\gamma_{xz}\\ \gamma_{yx}&\varepsilon_y&\gamma_{yz}\\ \gamma_{zx}&\gamma_{zy}&\varepsilon_z\end{pmatrix}$$

| | Tenseur | Ingénierie |
|---|---|---|
| Hors diagonale | $\varepsilon_{xy}=\gamma_{xy}/2$ | $\gamma_{xy}=2\varepsilon_{xy}$ |
| Sens physique | objet mathématique (se transforme par rotation) | changement d'angle mesuré |
| Loi de Hooke | $\tau_{xy}=2G\,\varepsilon_{xy}$ | $\tau_{xy}=G\,\gamma_{xy}$ |

9 composantes, **6 indépendantes** (symétrie).

### Hypothèses de la loi de Hooke simple (S2, p. 28)

1. **Homogène** : $E$, $G$ identiques en tout point.
2. **Isotrope** (*isotropic*) : $E$, $G$ identiques dans toutes les directions (invariants par rotation des axes).
3. **Pas d'effet de la température** sur $E$ et $G$.

Implicitement aussi : élasticité **linéaire** et petites déformations (nécessaire pour superposer). La dilatation thermique $\alpha\Delta T$ est traitée dans [[05_Deformation_Axiale_Thermique_Energie]].

### Effet de Poisson (S2, p. 29-31)

Une déformation axiale induit une déformation **latérale** dans les deux directions perpendiculaires.

$$\boxed{\nu=\left\lvert\frac{\varepsilon_{\text{lat}}}{\varepsilon_{\text{axial}}}\right\rvert},\qquad\varepsilon_{\text{lat}}=-\nu\,\varepsilon_{\text{axial}}$$

- Sans dimension, propriété du matériau : 0.25 à 0.35 pour la plupart (plage 0.1 à 0.5).
- Traction : la section rétrécit. Compression : elle gonfle (figure p. 30).
- $\varepsilon_{\text{lat}}=-\nu\varepsilon_{\text{axial}}$ n'est valable que pour une charge **uniaxiale** et des côtés libres.
- **L'effet de Poisson ne crée aucune contrainte, sauf si le déplacement latéral est empêché.**
- Souvent négligé en ingénierie, mais parfois important.

$$\boxed{G=\frac{E}{2(1+\nu)}}\qquad E=2G(1+\nu)\qquad\nu=\frac{E}{2G}-1$$

$E$ = module de Young (*Young's modulus*), $G$ = module de cisaillement ou de rigidité (*shear modulus*), en Pa. Pour un isotrope, seules **2 constantes sont indépendantes**.

### Loi de Hooke généralisée : origine et nombre de constantes (S2, p. 37-38)

En 1D : $\sigma=E\varepsilon$, $\tau=G\gamma$. En général : $\sigma_{ij}=C_{ijkl}\,\varepsilon_{kl}$, avec $C$ la **matrice de rigidité** (*stiffness*) et $C^{-1}$ la **matrice de souplesse** (*compliance*).

| Simplification | Constantes indépendantes |
|---|---|
| Tenseur général d'ordre 4 ($3\times3\times3\times3$) | 81 |
| Symétrie de $\sigma$ et $\varepsilon$ | 36 |
| Existence de l'énergie de déformation $U_0$ (cas anisotrope général) | 21 |
| Matériau isotrope | **2** |

### Dérivation isotrope par superposition (S2, p. 39-41)

| Essai | $\varepsilon_x$ | $\varepsilon_y$ | $\varepsilon_z$ |
|---|---|---|---|
| 1 : $\sigma_x$ seul | $\sigma_x/E$ | $-\nu\sigma_x/E$ | $-\nu\sigma_x/E$ |
| 2 : $\sigma_y$ seul | $-\nu\sigma_y/E$ | $\sigma_y/E$ | $-\nu\sigma_y/E$ |
| 3 : $\sigma_z$ seul | $-\nu\sigma_z/E$ | $-\nu\sigma_z/E$ | $\sigma_z/E$ |

La somme des colonnes donne :

$$\boxed{\begin{aligned}\varepsilon_x&=\frac1E\left[\sigma_x-\nu(\sigma_y+\sigma_z)\right]\\\varepsilon_y&=\frac1E\left[\sigma_y-\nu(\sigma_x+\sigma_z)\right]\\\varepsilon_z&=\frac1E\left[\sigma_z-\nu(\sigma_x+\sigma_y)\right]\end{aligned}}\qquad\gamma_{xy}=\frac{\tau_{xy}}{G},\;\gamma_{xz}=\frac{\tau_{xz}}{G},\;\gamma_{yz}=\frac{\tau_{yz}}{G}$$

**Découplage** : les $\sigma$ ne produisent aucun $\gamma$, les $\tau$ aucun $\varepsilon$ normal, et $\tau_{xy}$ ne produit que $\gamma_{xy}$.

### Matrices de souplesse et de rigidité (S2, p. 42-45, 47-48)

**Souplesse** (contraintes connues, on veut les déformations) :

$$\begin{pmatrix}\varepsilon_x\\\varepsilon_y\\\varepsilon_z\\\gamma_{xy}\\\gamma_{xz}\\\gamma_{yz}\end{pmatrix}=\frac1E\begin{pmatrix}1&-\nu&-\nu&0&0&0\\-\nu&1&-\nu&0&0&0\\-\nu&-\nu&1&0&0&0\\0&0&0&2(1+\nu)&0&0\\0&0&0&0&2(1+\nu)&0\\0&0&0&0&0&2(1+\nu)\end{pmatrix}\begin{pmatrix}\sigma_x\\\sigma_y\\\sigma_z\\\tau_{xy}\\\tau_{xz}\\\tau_{yz}\end{pmatrix}$$

Note : $2(1+\nu)/E=1/G$.

**Rigidité** (déformations connues, on veut les contraintes), avec $\hat E=\dfrac{E}{(1+\nu)(1-2\nu)}$ :

$$\begin{pmatrix}\sigma_x\\\sigma_y\\\sigma_z\end{pmatrix}=\hat E\begin{pmatrix}1-\nu&\nu&\nu\\\nu&1-\nu&\nu\\\nu&\nu&1-\nu\end{pmatrix}\begin{pmatrix}\varepsilon_x\\\varepsilon_y\\\varepsilon_z\end{pmatrix},\qquad\tau_{ij}=G\,\gamma_{ij}$$

Ligne 1 : $\sigma_x=\hat E\left[(1-\nu)\varepsilon_x+\nu\varepsilon_y+\nu\varepsilon_z\right]$.

### Contrainte moyenne et module de volume (S2, p. 46)

$$\sigma_{av}=\tfrac13(\sigma_x+\sigma_y+\sigma_z)$$

$$\boxed{\frac{\Delta V}{V}=\varepsilon_x+\varepsilon_y+\varepsilon_z=\frac{1-2\nu}{E}(\sigma_x+\sigma_y+\sigma_z)}$$

La slide écrit $\Delta V/V=(\sigma_x+\sigma_y+\sigma_z)/K$ avec $K=E/(1-2\nu)$.

> [!warning] Définition de $K$ non standard
> La définition usuelle (Gere, littérature) est $K=\sigma_{av}/(\Delta V/V)=\dfrac{E}{3(1-2\nu)}$. Le $K$ de la slide p. 46 est 3 fois plus grand, parce qu'il divise la **somme** et non la moyenne. La formule de $\Delta V/V$ en $(1-2\nu)/E$ est juste dans les deux cas. En QCM, regarde si $K$ est associé à la somme ou à la moyenne.

### Matériau incompressible (S2, p. 49-51)

$\Delta V=0$ pour toute charge si et seulement si $\nu=0.5$ (élastomères, silicone). Alors $\hat E\to\infty$ et $K\to\infty$, tandis que $G=E/3$. Un grand $E$ ne rend pas un matériau incompressible.

### Équilibre en 3D (S2, p. 54-60)

Cube $dx\,dy\,dz$ : entre deux faces opposées, chaque contrainte varie de sa dérivée fois l'épaisseur, par exemple $\sigma_x\to\sigma_x+\frac{\partial\sigma_x}{\partial x}dx$. $B_i$ = force volumique (N/m³, ex. gravité). Selon $x$ :

$$\left(\frac{\partial\sigma_x}{\partial x}dx\right)dy\,dz+\left(\frac{\partial\tau_{yx}}{\partial y}dy\right)dx\,dz+\left(\frac{\partial\tau_{zx}}{\partial z}dz\right)dx\,dy+B_x\,dx\,dy\,dz=0$$

$$\boxed{\begin{aligned}\frac{\partial\sigma_x}{\partial x}+\frac{\partial\tau_{yx}}{\partial y}+\frac{\partial\tau_{zx}}{\partial z}+B_x&=0\\\frac{\partial\tau_{xy}}{\partial x}+\frac{\partial\sigma_y}{\partial y}+\frac{\partial\tau_{zy}}{\partial z}+B_y&=0\\\frac{\partial\tau_{xz}}{\partial x}+\frac{\partial\tau_{yz}}{\partial y}+\frac{\partial\sigma_z}{\partial z}+B_z&=0\end{aligned}}$$

Notation indicielle : $x=x_1$, $y=x_2$, $z=x_3$, virgule = dérivée, indice répété = somme :

$$\sigma_{ij,j}+B_i=0,\qquad i,j=1,2,3$$

L'équilibre des **moments** est nécessaire aussi, mais il est déjà assuré par la symétrie $\tau_{ij}=\tau_{ji}$.

> [!warning] Coquille p. 59
> Le cadre écrit « $\tau_{xy}=\tau_{zy}$ ». Il faut lire $\tau_{yz}=\tau_{zy}$.

### Le système complet (S2, p. 61)

| Famille | Équations | Nombre |
|---|---|---|
| Équilibre | $\sigma_{ij,j}+B_i=0$ | 3 |
| Constitutive (matériau) | $\hat\varepsilon=C^{-1}\hat\sigma$ (avec $\gamma=2\varepsilon_{ij}$) | 6 |
| Cinématique (géométrie) | $\varepsilon_{kl}=\frac12(u_{l,k}+u_{k,l})$ | 6 |

15 équations pour 15 inconnues : 6 contraintes, 6 déformations, 3 déplacements.

## Méthodes

> [!abstract] 0a. Méthode des sections, barre chargée axialement (S2, p. 14-18, Partie I)
> 1. Diagramme de corps libre (*free body diagram*) de la barre entière.
> 2. Équations d'équilibre, puis réactions.
> 3. **Une coupe par segment** (entre deux charges), $N$ dessiné sortant ; équilibre du morceau gardé (gauche ou droite, même résultat : choisir le plus simple).
> 4. $\sigma=N/A$ avec l'aire du segment.
> 5. Signe : $+$ traction, $-$ compression. Tracer le profil $N(x)$ : constant par morceaux, saut à chaque charge ponctuelle.

> [!abstract] 0b. Lire ou écrire une matrice des contraintes à partir d'un cube
> 1. Se placer sur les faces **positives** $+x,+y,+z$.
> 2. Pour chaque flèche : 1er indice = face, 2e = direction ; signe positif si elle pointe vers l'axe positif.
> 3. Compléter par symétrie. Face libre de normale $i$ : la ligne et la colonne $i$ des contraintes agissant sur elle sont nulles.

> [!abstract] 1. Du champ de déplacement aux déformations
> 1. Écrire les 9 dérivées partielles de $u,v,w$.
> 2. Diagonale : $\varepsilon_x=\partial u/\partial x$, etc.
> 3. $\gamma_{xy}=\partial v/\partial x+\partial u/\partial y$, etc.
> 4. Matrice tenseur : mettre $\gamma/2$ hors diagonale.
> 5. Si demandé : $\Delta V/V$ = trace.

> [!abstract] 2. Contraintes vers déformations (le plus fréquent)
> 1. **Lister les 6 contraintes** avec leur signe (compression négative). Face libre : $\sigma$ normal à la face et $\tau$ sur la face sont nuls.
> 2. Appliquer les 3 équations normales, puis $\gamma=\tau/G$.
> 3. Allongement d'une arête : $\Delta L_x=\varepsilon_x L_x$.
> 4. Volume : $\Delta V=V(1-2\nu)(\sigma_x+\sigma_y+\sigma_z)/E$.

> [!abstract] 3. Problèmes mixtes avec blocages (type examen)
> Pour **chaque direction**, on connaît soit $\sigma$, soit $\varepsilon$ :
>
> | Situation dans la direction $i$ | Condition |
> |---|---|
> | Face libre | $\sigma_i=0$, $\varepsilon_i$ inconnu |
> | Charge imposée | $\sigma_i=F_i/A_i$ |
> | Entre parois rigides, sans jeu | $\varepsilon_i=0$, $\sigma_i$ inconnu (réaction) |
> | Jeu $j$ qui se ferme | $\varepsilon_i=j/L_i$, puis $\sigma_i$ inconnu |
> | Allongement mesuré | $\varepsilon_i=\Delta L_i/L_i$ |
>
> Écrire les 3 équations de Hooke, résoudre **analytiquement**, puis remplacer par les nombres. Vérifier les signes (une paroi qui retient un gonflement donne $\sigma<0$).

> [!abstract] 4. Identifier $E$, $\nu$, $G$ à partir de mesures
> 1. Écrire les équations de Hooke avec les $\sigma$ connus.
> 2. Une direction avec $\sigma_i=0$ donne directement le rapport $\nu/E$.
> 3. Combiner pour éliminer $\nu$ ou $E$.
> 4. $G=E/[2(1+\nu)]$. Contrôle : $0\le\nu\le0.5$ pour les matériaux du cours.

> [!abstract] 5. Jauge de déformation (*strain gauge*)
> $GF=\dfrac{\Delta R/R_0}{\varepsilon}$ ; à courant constant $\Delta R/R_0=\Delta V/V_0$ (tension). Donc $\varepsilon=\dfrac{\Delta V}{V_0\,GF}$ puis $\sigma=E\varepsilon$ (uniaxial). Sur un arbre tiré et tordu : $\varepsilon_x=F/(AE)$, $\varepsilon_y=-\nu\varepsilon_x$, puis transformation ([[06_Transformation_Mohr_Defaillance]], [[07_Torsion]]).

### Cas particuliers à reconnaître (déduits de la loi générale)

| Cas | Données | Résultat |
|---|---|---|
| Uniaxial | $\sigma_y=\sigma_z=0$ | $\varepsilon_x=\sigma_x/E$, $\varepsilon_y=\varepsilon_z=-\nu\sigma_x/E$ |
| Contrainte plane (*plane stress*) | $\sigma_z=0$ | $\varepsilon_z=-\nu(\sigma_x+\sigma_y)/E\neq0$ |
| Contrainte plane, inversée | $\sigma_z=0$ | $\sigma_x=\dfrac{E}{1-\nu^2}(\varepsilon_x+\nu\varepsilon_y)$ |
| Déformation plane | $\varepsilon_z=0$ | $\sigma_z=\nu(\sigma_x+\sigma_y)$ |
| Une direction bloquée | $\varepsilon_y=0$, $\sigma_z=0$ | $\sigma_y=\nu\sigma_x$, $\varepsilon_x=(1-\nu^2)\sigma_x/E$ |
| Deux directions bloquées | $\varepsilon_y=\varepsilon_z=0$ | $\sigma_y=\sigma_z=\dfrac{\nu}{1-\nu}\sigma_x$, $\varepsilon_x=\dfrac{(1+\nu)(1-2\nu)}{E(1-\nu)}\sigma_x$ |
| Pression hydrostatique | $\sigma_x=\sigma_y=\sigma_z=-p$ | $\varepsilon_i=-(1-2\nu)p/E$, $\Delta V/V=-3(1-2\nu)p/E$ |

## Exemples

> [!example] Barre à deux charges : méthode des sections (p. 15-18, Partie I)
> Barre $AC$ encastrée en $A$, force $F$ vers la droite en $B$ (milieu) et $F$ vers la droite en $C$ ; $AB=BC=L$.
> Réaction : $R+F+F=0\Rightarrow R=-2F$.
> Depuis la gauche : $N_{AB}+R=0\Rightarrow N_{AB}=2F$ ; $N_{BC}+R+F=0\Rightarrow N_{BC}=F$.
> Depuis la droite : $-N_{AB}+F+F=0$ et $-N_{BC}+F=0$ : mêmes valeurs.
> Profil $N(x)$ (p. 18) : palier $2F$ sur $[0,L]$, palier $F$ sur $[L,2L]$. Traction partout.

> [!example] Exemple 1 : longeron et goupille sur un mât (p. 23-24, Partie I)
> Cylindre plein $D=10$ cm comprimé par $F=1000\pi$ N, tenu par une goupille (boulon) $d=2$ cm traversant une chape (deux plans de cisaillement).
> **Normale** dans le cylindre : $N=-F$, $\sigma=-\dfrac{4F}{\pi D^2}=-400$ kPa (compression).
> **Cisaillement** dans la goupille : **double cisaillement**, chaque section porte $F/2$ :
> $$\lvert\tau\rvert=\frac{F}{2A}=\frac{2F}{\pi d^2}=5\ \text{MPa}$$
> La slide écrit $-5$ MPa : le signe n'a pas de sens sans axes définis.

> [!warning] Mot erroné p. 23-24 (Partie I)
> La slide demande le cisaillement « dans l'écrou » : il s'agit de la goupille (le boulon, *pin*), pas de l'écrou.

> [!example] Tenseur des contraintes sur un cube (p. 49, Partie I)
> L'exemple de la slide (cube de 1 mm, $E=200$ GPa, $\nu=0.25$) est l'exercice 2b.2, résolu plus bas. Figure : axe $z$ vertical ; face $x$ porte $\sigma_x,\tau_{xy},\tau_{xz}$, face $y$ porte $\sigma_y,\tau_{yx},\tau_{yz}$, face $z$ porte $\sigma_z,\tau_{zx},\tau_{zy}$.

> [!example] Cube sous contraintes combinées (p. 52-53)
> **Données** : $\sigma_z=-200$ MPa, $\sigma_y=+300$ MPa, $\tau_{yz}=50$ MPa, le reste nul. $\nu=0.25$, $E=5$ GPa, $G=2$ GPa.
> $$\varepsilon_x=\frac{\sigma_x}{E}-\frac{\nu}{E}(\sigma_y+\sigma_z)=-\frac{0.25}{5000}(300-200)=-5\cdot10^{-3}$$
> Les autres composantes (complément) : $\varepsilon_y=(300+0.25\cdot200)/5000=0.070$ ; $\varepsilon_z=(-200-0.25\cdot300)/5000=-0.055$ ; $\gamma_{yz}=50/2000=0.025$ ; $\Delta V/V=0.010$.
> Leçon : $\sigma_x=0$ n'implique pas $\varepsilon_x=0$. (La liste de réponses écrit E tantôt $-15\cdot10^{-3}$, tantôt $15\cdot10^{-3}$ ; sans effet sur la réponse D.)

> [!example] Bloc libre ou bloqué en $y$ (p. 32-35)
> Bloc comprimé selon $x$ par $F$, $\nu=0.3$, $\sigma_x=-F/A$, $\sigma_z=0$.
> **Cas 1, libre** : $\sigma_y=0$, $\varepsilon_y=-\nu\sigma_x/E=+\nu F/(AE)$. **Déformation sans contrainte.**
> **Cas 2, entre deux blocs fixes** : $\varepsilon_y=0=(\sigma_y-\nu\sigma_x)/E$, donc $\sigma_y=\nu\sigma_x=-0.3\,F/A$. **Contrainte sans déformation.**
> Lecture par superposition : $\varepsilon_{y,\text{Poisson}}+\varepsilon_{y,\text{réaction}}=0$.
> Conséquence : $\varepsilon_x=(1-\nu^2)\sigma_x/E=0.91\,\sigma_x/E$ : le bloc bloqué paraît plus raide.

> [!example] Série 2b.3 : plaque biaxiale en magnésium
> $\sigma_x=24$ MPa, $\sigma_y=12$ MPa, $\sigma_z=0$, $\varepsilon_x=440\cdot10^{-6}$, $\varepsilon_y=80\cdot10^{-6}$.
> **a)** $E\varepsilon_x=\sigma_x-\nu\sigma_y$ et $E\varepsilon_y=\sigma_y-\nu\sigma_x$. Ici $\sigma_x=2\sigma_y$, donc $\varepsilon_x-\tfrac12\varepsilon_y$ élimine $\nu$ :
> $$E=\frac{\sigma_x-\sigma_y/2}{\varepsilon_x-\varepsilon_y/2}=\frac{18}{400\cdot10^{-6}}\ \text{MPa}=45\ \text{GPa},\qquad\nu=\frac{\sigma_x-E\varepsilon_x}{\sigma_y}=\frac{24-19.8}{12}=0.35$$
> **b)** $\varepsilon_z=-\nu(\sigma_x+\sigma_y)/E=-2.8\cdot10^{-4}$. $\Delta V/V=(4.4+0.8-2.8)\cdot10^{-4}=2.4\cdot10^{-4}=0.024\,\%$.
> **c)** Plaques collées qui bloquent $z$ : $\varepsilon_z=0$, donc $\sigma_z=\nu(\sigma_x+\sigma_y)=12.6$ MPa (**traction** : les plaques retiennent l'amincissement).
> $\varepsilon_x=[24-0.35(12+12.6)]/45000=3.42\cdot10^{-4}$ ; $\varepsilon_y=[12-0.35(24+12.6)]/45000=-1.8\cdot10^{-5}$.
> $\Delta V/V=3.24\cdot10^{-4}=0.032\,\%$, soit $+0.0084$ point par rapport au cas libre.

> [!example] Série 2b.4 : cylindre plastique dans un tube en fonte
> $d_1=109$ mm (cylindre plein en plastique), alésage $d_2=110$ mm, $L_c=205$ mm, $E_p=2.1$ GPa, $\nu_p=0.4$. On comprime jusqu'à ce que le plastique ait la longueur $L_c$ et touche juste la paroi.
> **Idée** : jusqu'au contact, le cylindre est libre latéralement, donc uniaxial.
> **a)** $\varepsilon_r=\dfrac{d_2-d_1}{d_1}$, $\varepsilon_z=-\dfrac{\varepsilon_r}{\nu_p}$, et $L_p(1+\varepsilon_z)=L_c$ :
> $$L_p=\frac{L_c}{1-\dfrac{d_2-d_1}{\nu_p d_1}}=\frac{205}{1-0.022936}=209.81\ \text{mm}$$
> **b)** $\sigma_{z,p}=E_p\varepsilon_z=-48.2$ MPa ; radiale nulle. Fonte : toutes les contraintes nulles (contact sans pression).
> **c)** $F=\sigma_{z,p}\,\pi d_1^2/4=-449.5$ kN (compression).
> **d)** $\dfrac{V_f}{V_i}=\dfrac{L_c d_2^2}{L_p d_1^2}=0.995$.

> [!warning] Arrondi dans le corrigé 2b.4
> Le corrigé propose aussi $-50$ MPa et $-466.6$ kN en utilisant $L_p$ arrondi à 210 mm. L'allongement est une petite différence de grands nombres : ces valeurs sont fausses. Garder $-48.2$ MPa et $-449.5$ kN.

> [!example] Quiz question 5 : trouver $\sigma_y$ pour que $\varepsilon_z=0$
> $E=25$ GPa, $\sigma_x=-150$ MPa, $\sigma_z=-25$ MPa, variation de la dimension selon $x$ : $\Delta b=-0.125$ mm sur $b=20$ mm. $\nu$ et $\sigma_y$ inconnus.
> $\varepsilon_x=\Delta b/b=-6.25\cdot10^{-3}$.
> (1) $\varepsilon_z=0\Rightarrow\sigma_z=\nu(\sigma_x+\sigma_y)\Rightarrow\sigma_y=\sigma_z/\nu-\sigma_x$
> (2) $E\varepsilon_x=\sigma_x-\nu(\sigma_y+\sigma_z)$
> En injectant (1) dans (2) : $E\varepsilon_x=\sigma_x-\sigma_z+\nu(\sigma_x-\sigma_z)$, d'où
> $$\nu=\frac{E\varepsilon_x}{\sigma_x-\sigma_z}-1=\frac{-156.25}{-125}-1=0.25,\qquad\sigma_y=\frac{\sigma_z}{\nu}-\sigma_x=-100+150=50\ \text{MPa}$$

> [!example] Série 2b.2 : tenseur complet
> $E=200$ GPa, $\nu=0.25$ (donc $G=80$ GPa), cube de 1 mm.
> $$[\sigma]=\begin{pmatrix}100&30&80\\30&180&50\\80&50&220\end{pmatrix}\text{MPa}\;\Rightarrow\;\hat\sigma=(100,180,220,30,80,50)$$
> $\varepsilon_x=[100-0.25(400)]/E=0$ ; $\varepsilon_y=[180-0.25(320)]/E=5\cdot10^{-4}$ ; $\varepsilon_z=[220-0.25(280)]/E=7.5\cdot10^{-4}$.
> $\gamma_{xy}=30/G=3.75\cdot10^{-4}$ ; $\gamma_{xz}=80/G=10^{-3}$ ; $\gamma_{yz}=50/G=6.25\cdot10^{-4}$.
> $\Delta V/V=1.25\cdot10^{-3}$, $\Delta V=1.25\cdot10^{-12}$ m³.

> [!example] Série 2b.5 : actionneur diélectrique
> Silicone $d_0=200$ µm, $U=1$ kV, permittivité $\epsilon_d=35.4\cdot10^{-12}$ F/m, $E=1.2$ MPa, $\nu=0.5$. L'énoncé impose $\sigma_x=\sigma_y=-\sigma_z$.
> $$\sigma_z=\frac{F_z}{A_p}=-\frac12\epsilon_d\left(\frac{U}{d_0}\right)^2=-442.5\ \text{Pa},\qquad\sigma_x=\sigma_y=\sigma=+442.5\ \text{Pa}$$
> $\varepsilon_x=\varepsilon_y=\sigma/E=3.69\cdot10^{-4}$ ; $\varepsilon_z=-\sigma(1+2\nu)/E=-7.38\cdot10^{-4}$ ; $\Delta V=0$.
> Cisaillement ajouté $\tau_{zx}=1$ kPa : $G=E/3=400$ kPa, $\gamma_{zx}=2.5\cdot10^{-3}$. Les $\varepsilon$ et le volume ne changent pas.

> [!warning] Erreurs du corrigé 2b.5
> $\tfrac12\cdot35.4\cdot10^{-12}\cdot(5\cdot10^6)^2=442.5$ Pa, et non 442.25 Pa (d'où $3.6875\cdot10^{-4}$ et $-7.375\cdot10^{-4}$). À la question d), le résultat est noté $\gamma_{yx}$ alors que c'est $\gamma_{zx}$.

## Réflexes QCM

### Questions posées en cours

| Question | Réponse | Pourquoi |
|---|---|---|
| (p. 12, Partie I) Barre de section variable, $A_1=1$ m², $A_2=0.1$ m², $\sigma_{yield}=1$ GPa : force maximale ? | **B, $10^8$ N** (réponse déduite) | $N=F$ partout, donc $\sigma_{max}=F/A_{min}$ et $F=10^9\cdot0.1$. D (1 GPa) n'est pas une force. La slide dit « avant rupture » : en réalité c'est la limite d'élasticité. |
| (p. 13, Partie I) Barre étagée encastrée en $B$, $F$ appliquée en $C$ vers l'encastrement, $D$ libre : qui casse en premier, $BC$ ou $CD$ ? | **B, $BC$** (réponse déduite) | $N_{CD}=0$ (bout libre), $N_{BC}=-F$. $CD$ a la plus petite aire mais ne porte rien. |
| (p. 23-24) Parallélogramme d'angle en $O$ aigu qui devient un rectangle : signe de $\gamma$ ? | **B, négatif** | L'angle augmente. |
| (p. 25-26) $\varepsilon_{xz}=1.95$ dans la matrice tenseur : $\gamma_{xz}$ ? | **C, 3.9** | $\gamma=2\varepsilon_{xz}$. |
| (p. 32-33) Bloc comprimé selon $x$, libre : en $y$, déformation et/ou contrainte ? | **A, déformation seule** | Poisson, faces libres. |
| (p. 34-35) Même bloc entre deux blocs fixes en $y$ ? | **B, contrainte seule** | $\varepsilon_y=0$, réaction des parois. |
| (p. 49-50) Peut-on définir un matériau incompressible ? | **C, oui, selon $\nu$** | $\nu=0.5$ annule $(1-2\nu)$. |
| (p. 52-53) Cube : $\sigma_z=-200$, $\sigma_y=300$ MPa, $\varepsilon_x$ ? | **D, $-5\cdot10^{-3}$** | $-\nu(\sigma_y+\sigma_z)/E$. |
| (p. 58-59) Après l'équilibre des forces, faut-il autre chose ? | **A, les moments** | Toujours nécessaire, mais déjà satisfait par la symétrie de la matrice. |

### Contrôles rapides

- Couper et regarder **le côté libre** : un segment au-delà de la dernière charge n'a aucune contrainte.
- $\sigma_{max}$ est là où $\lvert N\rvert/A$ est maximal, pas forcément à la plus petite section.
- Double cisaillement : $\tau=F/(2A)$. Diamètre de goupille doublé : $\tau$ divisé par 4.
- Face négative et flèche vers l'axe négatif : composante **positive**.
- Matrice des contraintes : 9 composantes, 6 indépendantes ; uniaxial : une seule.
- $\nu=0$ : aucune déformation latérale. $\nu=0.5$ : volume constant, $G=E/3$. $\nu=0.25$ : $G=0.4E$. $\nu=0.3$ : $G\approx0.385E$.
- $G<E/2$ toujours quand $\nu>0$.
- Barre ronde en traction, $F$ fixé : diamètre doublé, $\sigma$ et $\varepsilon$ (axiale et latérale) divisés par 4 ; variation **absolue** du diamètre $\Delta d=-\nu Fd/(EA)$ divisée par 2.
- Barre en traction avec $\nu<0.5$ : le volume **augmente**. En compression : il diminue.
- Colonne (2b.1) : pour minimiser $\varepsilon_{\text{lat}}=\nu mg/(AE)$, maximiser l'aire. La colonne pleine ($3.4\cdot10^{-6}$) bat le tube de 1 cm de paroi ($8.6\cdot10^{-5}$), rapport 25. La hauteur ne sert à rien.
- Tension double sur l'actionneur diélectrique : contraintes et déformations $\times4$.
- Cisaillement pur : $\Delta V=0$.
- Translation ou rotation de corps rigide : aucune déformation.
- $\sigma_i=0$ n'implique pas $\varepsilon_i=0$, et inversement.
- Isotrope : 2 constantes. Anisotrope général : 21.

## À mettre sur le formulaire

- $\sigma=N/A_\perp$ ($L\gg b,t$) ; $\tau=V/A_\parallel$ ; goupille en double cisaillement : $\tau=F/(2A)$
- $\tau_{ij}$ : $i$ = face, $j$ = direction ; signe = face $\times$ direction
- Plaque mince : $\sigma_z=\tau_{xz}=\tau_{yz}=0$
- $\varepsilon_x=\partial_x u$ ; $\gamma_{xy}=\partial_x v+\partial_y u=2\varepsilon_{xy}$ ($>0$ si l'angle diminue)
- $\varepsilon_x=[\sigma_x-\nu(\sigma_y+\sigma_z)]/E$ (+ permutations) ; $\gamma=\tau/G$
- $\sigma_x=\dfrac{E}{(1+\nu)(1-2\nu)}[(1-\nu)\varepsilon_x+\nu(\varepsilon_y+\varepsilon_z)]$
- $\sigma_z=0$ : $\sigma_x=\dfrac{E}{1-\nu^2}(\varepsilon_x+\nu\varepsilon_y)$
- $G=E/[2(1+\nu)]$ ; $\varepsilon_{\text{lat}}=-\nu\varepsilon_{\text{ax}}$ (uniaxial)
- $\Delta V/V=\varepsilon_x+\varepsilon_y+\varepsilon_z=(1-2\nu)\Sigma\sigma/E$ ; $K_{\text{std}}=E/[3(1-2\nu)]$ (slide : $E/(1-2\nu)$)
- Équilibre : $\sigma_{ij,j}+B_i=0$ ; $\tau_{ij}=\tau_{ji}$
- Jauge : $GF=(\Delta R/R)/\varepsilon$

> [!warning] Pièges
> - Confondre $\varepsilon_{xy}$ (tenseur) et $\gamma_{xy}=2\varepsilon_{xy}$ (ingénierie).
> - Écrire $\varepsilon=\sigma/E$ quand il y a plusieurs contraintes : il manque les termes de Poisson.
> - Oublier le signe moins des compressions.
> - Appliquer $\varepsilon_y=-\nu\varepsilon_x$ quand $\sigma_y\neq0$.
> - Croire que « bloqué » veut dire $\sigma=0$ : bloqué veut dire $\varepsilon=0$.
> - Utiliser $E$, $\nu$, $G$ incohérents. L'examen 2022 Q2 donne $E=20$ GPa, $\nu=0.3$, $G=10$ GPa, alors que $E/[2(1+\nu)]=7.7$ GPa. À l'examen, utiliser les valeurs données et le signaler (avec $G=7.7$ GPa, le couple trouvé passerait de 1785 à environ 1370 N·m).
> - Arrondir une longueur avant de calculer une petite différence (voir 2b.4).
> - $\gamma$ en radians, pas en degrés.
> - $K$ : voir l'avertissement de la p. 46.
> - Croire qu'une face négative change le signe de la contrainte : elle inverse la flèche, pas le signe.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 2a.1 | Jauge de déformation | $GF$, Hooke 1D. $\varepsilon=1.67\cdot10^{-4}$, $\sigma=25$ MPa | normale |
| 2a.2 | Module de cisaillement d'un film | $\gamma=0.5/50=0.01$, $G=\tau/\gamma=500$ MPa ($F=2.5$ N n'apparaît que dans le corrigé) | normale |
| 2a.3 | Matrices contraintes et déformations | Souplesse et rigidité : $\sigma_x=8.3$ MPa, $\varepsilon_{xy}=1.3\cdot10^{-4}$ (tenseur) | normale |
| 2a.4 | Amortisseur en caoutchouc | $\tau(r)=F/(2\pi rh)$ en norme, $\gamma(d/2)=F/(\pi dhG)$ | normale |
| 2a.5 | Caractérisation d'un matériau | $E=100$ GPa, $\nu=0.25$, $G=40$ GPa, matrice de souplesse | normale |
| 2a.6 | Champ $u=-\alpha yz$, $v=\alpha yz$, $w=0$ | $\varepsilon_y=\alpha z$, $\gamma_{xy}=-\alpha z$, $\gamma_{xz}=-\alpha y$, $\gamma_{yz}=\alpha y$ | *optionnelle* |
| 2a.7 | Barre à $d(x)$ et $E(x)$ variables | $\varepsilon(x)=4F/[\pi d(x)^2E(x)]$ | *optionnelle* |
| 2b.1 | Colonne et statue | Poisson, FBD, choix de section | normale |
| 2b.2 | Hooke 3D complet | Vecteurs, souplesse, $\Delta V$ | normale |
| 2b.3 | Plaque biaxiale puis bloquée | Identifier $E,\nu$ ; condition $\varepsilon_z=0$ | ⭐ |
| 2b.4 | Cylindre dans un tube | Poisson et fermeture d'un jeu | normale |
| 2b.5 | Actionneur diélectrique | Hooke 3D, incompressibilité, cisaillement découplé | normale |

Aucun exercice des séries 2a et 2b ne porte sur les équations d'équilibre différentielles (p. 54-60).

## Liens

- [[_MICRO-200]]
- [[01_Statique_Diagrammes_Des_Forces]]
- [[02_Contraintes_Deformations_1D]]
- [[04_Contraintes_Planes_Reservoirs_Equilibre]]
- [[05_Deformation_Axiale_Thermique_Energie]]
- [[06_Transformation_Mohr_Defaillance]]
- [[07_Torsion]]
