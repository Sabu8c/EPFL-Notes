---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-23
updated: 2026-12-23
lectures: [3]
source: ["2D  Deformation Semaine3 CdM I 2026 après cours.pdf", "Solutions CdM1 Série 3a.pdf", "Solutions CdM1 Série 3b.pdf", "Quiz CdM Parties 1_2.pdf", "Examen DBriand CdM I 2023 Solutions.pdf", "Examen DBriand CdM I 2024 Solutions.pdf"]
tags: [contraintes-planes, deformations-planes, reservoirs-sous-pression, loi-de-hooke, equations-equilibre]
---

# 04 — Contraintes et déformations planes, réservoirs, équilibre

> [!info] Scope
> Semaine 3, slides p. 1-74 : contraintes planes (plane stress), déformations planes (plane strain), réservoirs à parois minces (thin-walled pressure vessels), calcul de déformations en 3D et 2D, équations d'équilibre en 3D, 2D et 1D.
> Séries : 3a (ex. 2, 3, 4, 7), 3b (ex. 2, 3, 4, 8). Examens : le cadre 2D (« contraintes dans le plan ») revient dans les questions de transformation 2023 et 2024 ; quiz de fin de semestre Q5.
> Prérequis : [[02_Contraintes_Deformations_1D]], [[03_Deformations_3D_Loi_De_Hooke]].
> Suite (slides p. 75-134, déformation axiale, thermique, énergie) : [[05_Deformation_Axiale_Thermique_Energie]].

## Intuition

> [!tip] Passer de 3D à 2D (p. 6)
> Selon la **géométrie** et les **conditions aux frontières**, une direction ne « compte » plus. On peut découper des sections qui ont toutes la même distribution de contraintes ou de déformations, et n'en étudier qu'une.

> [!tip] Mince = contraintes planes ; long et bloqué = déformations planes
> - **Feuille mince** (tôle, membrane, peau d'un réservoir) : les deux faces sont libres, la contrainte perpendiculaire n'a pas la place de se construire, $\sigma_z\approx0$. L'épaisseur, elle, est libre de changer : $\varepsilon_z\neq0$.
> - **Barrage, long tuyau encastré** : chaque tranche est coincée entre ses voisines, elle ne peut ni gonfler ni s'amincir en $z$, $\varepsilon_z=0$. Pour l'en empêcher, les voisines poussent : $\sigma_z\neq0$.
> - Règle : **ce qui est nul d'un côté (σ ou ε) ne l'est pas de l'autre.**

> [!tip] Réservoir = couper et équilibrer
> On coupe le réservoir en deux. La pression pousse sur la **surface projetée** ; la paroi coupée retient. Toutes les formules sortent de « pression × aire projetée = contrainte × aire de paroi ».

> [!tip] Équilibre local
> Si la contrainte change d'une face à l'autre d'un petit cube, la différence doit être compensée par les autres faces ou par une force de volume (poids).

## Définitions & formules

### Loi de Hooke 3D, rappel (S3, p. 36, 52-53)

Hypothèses : matériau linéaire élastique, homogène, isotrope, petites déformations.

$$\begin{pmatrix}\varepsilon_x\\\varepsilon_y\\\varepsilon_z\\\gamma_{xy}\\\gamma_{xz}\\\gamma_{yz}\end{pmatrix}=\frac1E\begin{pmatrix}1&-\nu&-\nu&0&0&0\\-\nu&1&-\nu&0&0&0\\-\nu&-\nu&1&0&0&0\\0&0&0&2(1+\nu)&0&0\\0&0&0&0&2(1+\nu)&0\\0&0&0&0&0&2(1+\nu)\end{pmatrix}\begin{pmatrix}\sigma_x\\\sigma_y\\\sigma_z\\\tau_{xy}\\\tau_{xz}\\\tau_{yz}\end{pmatrix}$$

- C'est la **matrice de souplesse** (compliance matrix) : contraintes vers déformations.
- $2(1+\nu)=E/G$, donc $\gamma=\tau/G$. Normal et cisaillement sont découplés.
- Convention : $\sigma>0$ en traction, $<0$ en compression. $E$, $G$, $\sigma$ en Pa ; $\varepsilon$, $\gamma$, $\nu$ sans unité.

**Variation de volume** (relative volume change) :
$$\frac{\Delta V}{V}=\varepsilon_x+\varepsilon_y+\varepsilon_z=\frac{1-2\nu}{E}(\sigma_x+\sigma_y+\sigma_z)$$
Le cisaillement ne change pas le volume. Si $\nu=0.5$ : matériau incompressible, $\Delta V=0$.

> [!warning] Erreur sur la slide p. 53 : module de compressibilité
> La slide écrit $K=\dfrac{E}{1-2\nu}$ avec $\frac{\Delta V}{V}=\frac1K(\sigma_x+\sigma_y+\sigma_z)$. La relation pour $\Delta V/V$ est juste, mais le **module de compressibilité** (bulk modulus) standard est $K=\dfrac{E}{3(1-2\nu)}$, défini avec la contrainte **moyenne** : $\sigma_m=\frac{\sigma_x+\sigma_y+\sigma_z}{3}=K\,\frac{\Delta V}{V}$.

### Contraintes planes (S3, p. 7-11)

**Hypothèse** : structure mince, $dz\ll dx,dy$. En pratique, épaisseur **au moins 10 fois plus petite** que la largeur. Plaques et membranes chargées dans leur plan.
$$\sigma_z\approx\tau_{xz}\approx\tau_{yz}\approx0\qquad[\sigma]=\begin{pmatrix}\sigma_x&\tau_{xy}&0\\\tau_{yx}&\sigma_y&0\\0&0&0\end{pmatrix}$$

Il reste 3 inconnues : $\sigma_x,\sigma_y,\tau_{xy}$.

Contraintes vers déformations :
$$\varepsilon_x=\frac{\sigma_x-\nu\sigma_y}{E}\quad \varepsilon_y=\frac{\sigma_y-\nu\sigma_x}{E}\quad\gamma_{xy}=\frac{\tau_{xy}}{G}\quad\varepsilon_z=-\frac\nu E(\sigma_x+\sigma_y)$$

Déformations vers contraintes (utile avec des jauges) :
$$\sigma_x=\frac{E}{1-\nu^2}(\varepsilon_x+\nu\varepsilon_y)\quad\sigma_y=\frac{E}{1-\nu^2}(\varepsilon_y+\nu\varepsilon_x)\quad\varepsilon_z=-\frac{\nu}{1-\nu}(\varepsilon_x+\varepsilon_y)\neq0$$

> [!important] Ce que $\sigma_z=0$ ne veut PAS dire (p. 8)
> - Pas « aucune force selon $z$ » : une charge en $z$ (pression sur une membrane) crée souvent de **grandes** contraintes dans le plan $xy$.
> - Pas « $w=0$ » : le déplacement et la déformation en $z$ sont souvent **grands** pour les parois minces.
> - Exemples : artères (contraintes planes en coordonnées polaires, grandes déformations) ; MEMS (contraintes résiduelles dans des membranes minces de SiN/SiO qui les déforment fortement).

**Figure : capteur de pression MEMS** (p. 9-10). Membrane de silicium mince ($t\lll L$), la pression externe la fléchit selon $z$ ($\varepsilon_z\neq0$), mais $\sigma_z$ est négligeable devant les contraintes dans le plan. Quatre jauges piézorésistives $R_1$ à $R_4$ montées en pont, placées au **milieu des bords** de la membrane, là où la contrainte dans le plan est **maximale** ; chacune voit $\sigma_1$ et $\sigma_2$, orientées différemment d'un bord à l'autre.

### Déformations planes (S3, p. 12-15)

**Hypothèse** : corps long prismatique, $L\gg$ dimensions en $x,y$, charges dans le plan $xy$ **uniformes le long de $z$**, déplacement axial empêché ($w=0$, pas de gradient selon $z$). Exemples : long tuyau sous pression fixé à ses extrémités, barrage retenant un lac, structures épaisses et longues avec symétrie.
$$\varepsilon_z=\varepsilon_{xz}=\varepsilon_{yz}=0\qquad[\varepsilon]=\begin{pmatrix}\varepsilon_{xx}&\varepsilon_{xy}&0\\\varepsilon_{yx}&\varepsilon_{yy}&0\\0&0&0\end{pmatrix}\qquad[\sigma]=\begin{pmatrix}\sigma_x&\tau_{xy}&0\\\tau_{yx}&\sigma_y&0\\0&0&\sigma_z\end{pmatrix}$$

La contrainte axiale n'est **pas nulle**. On la tire de $\varepsilon_z=\frac1E(\sigma_z-\nu\sigma_x-\nu\sigma_y)=0$ :
$$\boxed{\sigma_z=\nu(\sigma_x+\sigma_y)}$$
En réinjectant (série 3a.7) :
$$\varepsilon_x=\frac1E\left[(1-\nu^2)\sigma_x-\nu(1+\nu)\sigma_y\right]\qquad\varepsilon_y=\frac1E\left[(1-\nu^2)\sigma_y-\nu(1+\nu)\sigma_x\right]$$

### Comparaison (S3, p. 16-17)

| | $\sigma_x,\sigma_y,\tau_{xy}$ | $\sigma_z$ | $\varepsilon_x,\varepsilon_y$ | $\varepsilon_z$ | $\tau_{xz},\tau_{yz}$ |
|---|---|---|---|---|---|
| **Contraintes planes** (mince) | oui | **0** | oui | $-\frac\nu E(\sigma_x+\sigma_y)$ | 0 |
| **Déformations planes** (long, bloqué) | oui | $\nu(\sigma_x+\sigma_y)$ | oui | **0** | 0 |

### Réservoirs à parois minces : cadre (S3, p. 24-28)

- Sphères, cylindres, ellipsoïdes contenant un gaz ou un liquide sous pression (bouteilles de plongée, citernes, extincteurs). La **sphère** est la forme idéale pour résister à une pression interne (bulle de savon).
- **Pression relative** (gauge pressure) : $p=P_{int}-P_{ext}$, avec $P_{int}>P_{ext}$. Ce n'est **pas** la pression absolue.
- La pression agit **normalement** à la paroi et met celle-ci en **traction**.
- **Paroi mince** si $t<0.1\,r_i$ (soit $r_i>10t$) : la paroi agit comme une membrane, sans flexion, contrainte quasi constante dans l'épaisseur. Exemples : chaudière, réservoir de plongée, ballon gonflé.
- **Paroi épaisse** si $t>0.1\,r_i$ : la contrainte varie fortement de l'intérieur à l'extérieur (chambre de combustion, canon de fusil, presse hydraulique). Les formules ci-dessous ne s'appliquent pas.

Repère :
- cylindre : **circonférentielle** ou tangentielle (hoop) $\sigma_\theta=\sigma_1$ ; **longitudinale** (axiale) $\sigma_x=\sigma_l=\sigma_2$ ;
- sphère : $\sigma_1=\sigma_2=\sigma$ dans toutes les directions.

### Cylindre (S3, p. 29-30)

**Circonférentielle** : tranche de longueur $b$ coupée en long. La pression pousse sur le rectangle projeté $2rb$, la paroi coupée a une aire $2tb$ :
$$p\,2rb=\sigma_1\,2tb\;\Rightarrow\;\boxed{\sigma_1=\sigma_{hoop}=\frac{pr}{t}}$$

**Longitudinale** : coupe transversale. La pression pousse sur le disque $\pi r^2$, la paroi est un anneau d'aire $\approx 2\pi rt$ :
$$p\,\pi r^2=\sigma_2\,2\pi rt\;\Rightarrow\;\boxed{\sigma_2=\sigma_{long}=\frac{pr}{2t}}$$

La circonférentielle vaut le **double** : un cylindre éclate le long d'une génératrice (fente longitudinale).

### Sphère (S3, p. 31-33)

Aire de l'anneau coupé : $A=\pi(r_{ext}^2-r^2)=\pi(r_{ext}+r)t=2\pi t\left(r+\frac t2\right)\approx2\pi rt$. Équilibre d'un hémisphère :
$$p\,\pi r^2=\sigma\,2\pi rt\;\Rightarrow\;\boxed{\sigma=\frac{pr}{2t}}$$

**Hors plan** : $\sigma_3=0$ sur la face externe, $\sigma_3=-p$ sur la face interne. Comme $t\ll r$, $\lvert\sigma_3\rvert\ll\sigma$ : on est en **contraintes planes**.

### Déformations des réservoirs (conséquence de Hooke, séries 3a.2 et 3b.2)

| | Cylindre | Sphère |
|---|---|---|
| $\sigma_1$ | $pr/t$ | $pr/2t$ |
| $\sigma_2$ | $pr/2t$ | $pr/2t$ |
| $\varepsilon_1$ | $\dfrac{pr}{2tE}(2-\nu)$ (hoop) | $\dfrac{pr}{2tE}(1-\nu)$ |
| $\varepsilon_2$ | $\dfrac{pr}{2tE}(1-2\nu)$ (long.) | $\dfrac{pr}{2tE}(1-\nu)$ |
| $\varepsilon$ épaisseur | $-\dfrac{3\nu pr}{2tE}$ | $-\dfrac{\nu pr}{tE}$ |

$\Delta r/r=\Delta C/C=\varepsilon_{hoop}$ (la circonférence $C=2\pi r$) ; $\Delta L=L\,\varepsilon_{long}$ ; $\Delta t=t\,\varepsilon_{ép}$ (négatif : la paroi s'amincit).

### Équilibre en 3D (S3, p. 62-69)

Notation : $\tau_{ij}$, $i$ = normale à la face, $j$ = direction de la force. Sur un cube $dx\,dy\,dz$, chaque contrainte varie d'une face à la face opposée : $\sigma_{xx}\to\sigma_{xx}+\frac{\partial\sigma_{xx}}{\partial x}dx$. $B_x,B_y,B_z$ = **forces de volume** (body forces) en N/m³, p. ex. le poids.

$\sum F_x=0$ : les différences entre faces opposées, multipliées par les aires, plus $B_x\,dx\,dy\,dz$, puis on divise par le volume :
$$\frac{\partial\sigma_{xx}}{\partial x}+\frac{\partial\tau_{yx}}{\partial y}+\frac{\partial\tau_{zx}}{\partial z}+B_x=0$$
$$\frac{\partial\tau_{xy}}{\partial x}+\frac{\partial\sigma_{yy}}{\partial y}+\frac{\partial\tau_{zy}}{\partial z}+B_y=0$$
$$\frac{\partial\tau_{xz}}{\partial x}+\frac{\partial\tau_{yz}}{\partial y}+\frac{\partial\sigma_{zz}}{\partial z}+B_z=0$$

**Moments** : toujours nécessaires, mais déjà satisfaits par la **symétrie** de la matrice : $\tau_{xy}=\tau_{yx}$, $\tau_{xz}=\tau_{zx}$, $\tau_{yz}=\tau_{zy}$ (la slide p. 67 écrit par erreur $\tau_{xy}=\tau_{zy}$ pour la dernière).

**Notation indicielle** (p. 68) : $x=x_1$, $y=x_2$, $z=x_3$ ; $(\;)_{,i}=\partial(\;)/\partial x_i$ ; un indice répété est sommé.
$$\boxed{\sigma_{ij,j}+B_i=0}\qquad i,j=1,2,3$$

**Les trois familles d'équations** d'un problème d'élasticité (p. 69) :

| Famille | Contenu |
|---|---|
| Équilibre | $\sigma_{ij,j}+B_i=0$ |
| Constitutive (matériau) | loi de Hooke, matrice de souplesse (avec $\gamma_{xy}=2\varepsilon_{xy}$, etc.) |
| Cinématique (géométrie) | $\varepsilon_{kl}=\frac12(u_{l,k}+u_{k,l})=\frac12\left(\dfrac{\partial u_l}{\partial x_k}+\dfrac{\partial u_k}{\partial x_l}\right)$ |

### Équilibre 2D en déplacements, contraintes planes (S3, p. 70)

On met la cinématique dans Hooke, puis dans l'équilibre ($u,v$ = déplacements en $x,y$) :
$$G\nabla^2u+\frac{1+\nu}{1-\nu}\,G\,\frac{\partial}{\partial x}\left(\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}\right)+B_x=0$$
$$G\nabla^2v+\frac{1+\nu}{1-\nu}\,G\,\frac{\partial}{\partial y}\left(\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}\right)+B_y=0$$
avec $\nabla^2=\partial^2/\partial x^2+\partial^2/\partial y^2$ (la slide ajoute $\partial^2/\partial z^2$, sans effet ici). À reconnaître, pas à résoudre.

### Équilibre 1D (S3, p. 71-74)

Barre chargée uniquement axialement : $\sigma_y=\sigma_z=\tau_{xy}=\tau_{yz}=\tau_{xz}=0$, les 3 équations se réduisent à :
$$\boxed{\frac{d\sigma_x}{dx}+B_x=0}$$

Avec une section variable $A(x)$, on équilibre une tranche $dx$ avec l'**effort interne** $N(x)=\sigma_xA$ :
$$\left(N+\frac{dN}{dx}dx\right)-N+q\,dx+B_xA\,dx=0\;\Rightarrow\;\boxed{\frac{dN}{dx}+q(x)+B_x\,A(x)=0}$$

| Symbole | Sens | Unité |
|---|---|---|
| $N(x)$ | effort interne, $>0$ en traction | N |
| $B_x$ | force de volume (gravité via $\rho$, champ électromagnétique) | N/m³ |
| $q(x)$ | charge axiale répartie (p. ex. masses ajoutées) | N/m |

- Signes : $q$ et $B_x$ positifs vers $+x$. Axe vertical vers le haut : $B_x=-\rho g$.
- **Dans la partie axiale du cours, $q(x)=0$** (p. 74).
- **Figure p. 74** : colonne verticale encastrée en bas, tirée par $F$ en haut ($E$, $A$, $\rho$, $L$) ; son poids est $B_x$, des masses posées sur des étagères latérales sont $q(x)$.

## Méthodes

> [!abstract] 1. Contraintes planes ou déformations planes ?
> 1. Une dimension très petite, faces libres, charges dans le plan : **contraintes planes**, $\sigma_z=0$.
> 2. Une dimension très grande, déplacement empêché selon elle, charge identique sur chaque section : **déformations planes**, $\varepsilon_z=0$.
> 3. Ni l'un ni l'autre : 3D.

> [!abstract] 2. Bloc chargé ou contraint (type série 3a.4, 3b.4, quiz Q5)
> 1. Choisir les axes. Écrire pour **chaque direction** la condition : face libre $\Rightarrow\sigma_i=0$ ; bloquée entre parois rigides $\Rightarrow\varepsilon_i=0$ ; chargée $\Rightarrow\sigma_i$ donnée (signe !). Dans chaque direction on connaît $\sigma_i$ **ou** $\varepsilon_i$.
> 2. Écrire les 3 lignes de Hooke.
> 3. Résoudre d'abord la ligne où $\varepsilon_i$ est connue : elle donne la réaction $\sigma_i$.
> 4. En déduire les autres $\varepsilon$, puis $\Delta L_i=\varepsilon_iL_i$, $\Delta A/A\approx\varepsilon_x+\varepsilon_z$ (face $xz$), $\Delta V/V=\sum\varepsilon$.
> 5. Expression **analytique** d'abord, nombres ensuite (à l'examen, une résolution purement numérique d'un système ne rapporte rien).

> [!abstract] 3. Problème avec jeu (gap) entre pièce et paroi (p. 44-48)
> 1. **Gap ouvert** : pas de contact, $\sigma_y=0$ ; calculer $\Delta b$ par effet Poisson.
> 2. **Juste fermé** : $\Delta b=a$ et encore $\sigma_y=0$ ; on en tire la charge critique.
> 3. **En contact** : $\varepsilon_y=a/b$ imposée, $\sigma_y$ devient l'inconnue (réaction, compressive).

> [!abstract] 4. Réservoir sous pression
> 1. Vérifier $t<0.1r_i$.
> 2. $p=P_{int}-P_{ext}$ (si $P_{int}$ est absolue et que $P_{ext}$ n'est pas donnée, il manque une donnée).
> 3. $\sigma_1,\sigma_2$ (cylindre $pr/t$, $pr/2t$ ; sphère $pr/2t$). $r$ = rayon, pas diamètre.
> 4. Déformations par Hooke 2D, **avec Poisson** ; puis $\Delta C=2\pi r\,\varepsilon_1$, $\Delta L=L\,\varepsilon_2$.
> 5. Dimensionnement : $\sigma_{max}\le\sigma_{yield}/FS$, donc $t\ge pr\,FS/\sigma_{yield}$ (cylindre), moitié pour la sphère. Critères : [[06_Transformation_Mohr_Defaillance]].

> [!abstract] 5. Plaque sous forces $F_x$, $F_y$, $V$ (série 3b.3)
> 1. $\sigma_x=F_x/(bt)$, $\sigma_y=F_y/(bt)$, $\tau_{xy}=V/(bt)$.
> 2. $\Delta V=V_0\frac{1-2\nu}{E}(\sigma_x+\sigma_y)$.
> 3. Densité d'énergie : $u_0=\frac12(\sigma_x\varepsilon_x+\sigma_y\varepsilon_y+\tau_{xy}\gamma_{xy})$, puis $U=u_0V_0$ (détails : [[05_Deformation_Axiale_Thermique_Energie]]).

> [!abstract] 6. Barre avec poids ou charge répartie (série 3b.8)
> 1. Écrire $dN/dx=-q-B_xA$.
> 2. Condition au bord à l'extrémité **chargée ou libre** : $N(L)=$ force appliquée, avec son signe.
> 3. Intégrer : $N(x)=N(L)+\int_x^L(q+B_xA)\,ds$.
> 4. $\sigma=N/A$, $\varepsilon=\sigma/E$, allongement $\delta=\int_0^L\varepsilon\,dx$.

## Exemples

> [!example] Ex. 3.1 — Plaque mince de normale $x$ (p. 37-39)
> Plaque $W\times W$, épaisseur $t=W/1000$, composantes selon $x$ nulles, $\nu\neq0$. Contraintes planes dans le plan $yz$ : $\sigma_x=\tau_{xy}=\tau_{xz}=0$. On barre les colonnes correspondantes de la matrice :
> $$\begin{pmatrix}\varepsilon_x\\\varepsilon_y\\\varepsilon_z\\\gamma_{yz}\end{pmatrix}=\frac1E\begin{pmatrix}-\nu&-\nu&0\\1&-\nu&0\\-\nu&1&0\\0&0&2(1+\nu)\end{pmatrix}\begin{pmatrix}\sigma_y\\\sigma_z\\\tau_{yz}\end{pmatrix}$$
> $\gamma_{xy}=\gamma_{xz}=0$, mais $\varepsilon_x=-\frac\nu E(\sigma_y+\sigma_z)\neq0$.

> [!example] Ex. 3.2 — Bloc entre deux surfaces rigides avec jeu $a$ (p. 44-48)
> Bloc de longueur $c$ (axe $x$), hauteur $b$ (axe $y$), profondeur $d\ll c$. Posé en bas, jeu $a$ au-dessus. Compression uniforme $\sigma_0>0$ selon $x$. Donc $\sigma_x=-\sigma_0$, $\sigma_z=0$, pas de cisaillement :
> $$\varepsilon_y=\frac{\sigma_y+\nu\sigma_0}{E}\;\Rightarrow\;\sigma_y=E\varepsilon_y-\nu\sigma_0$$
> **Gap ouvert** ($\Delta b<a$) : $\sigma_y=0$, $\Delta b=\varepsilon_yb=\nu\sigma_0b/E$.
> **Juste fermé, sans appui** : $\varepsilon_y=a/b$, $\sigma_y=0$, donc
> $$\sigma_0^\star=\frac{E}{\nu}\frac ab\qquad\varepsilon_x=-\frac{\sigma_0^\star}{E}=-\frac{a}{\nu b}\qquad\Delta c=-\frac{ac}{\nu b}$$
> **En contact** ($\sigma_0>\sigma_0^\star$) : $\varepsilon_{y,tot}=a/b=\varepsilon_{y,\sigma_x}+\varepsilon_{y,réaction}$, d'où
> $$\sigma_y=E\frac ab-\nu\sigma_0<0$$
> Complément : alors $\varepsilon_x=-\frac{(1-\nu^2)\sigma_0}{E}-\nu\frac ab$.
> Sans jeu ($a=0$) : $\sigma_y=-\nu\sigma_0$.

> [!example] Bloc de cuivre triaxial (p. 54-57)
> $a=200$ mm (axe $x$), $c=100$ mm (axe $y$), $b=120$ mm (axe $z$). $\sigma_x=+2.40$, $\sigma_y=-1.20$, $\sigma_z=-2.0$ MPa, $E=140$ GPa, $\nu=0.35$. Pas de cisaillement :
> $$\varepsilon_x=\frac{\sigma_x-\nu(\sigma_y+\sigma_z)}{E}=25.1\cdot10^{-6}\quad\varepsilon_y=-9.6\cdot10^{-6}\quad\varepsilon_z=-17.3\cdot10^{-6}$$
> $\Delta a=a\varepsilon_x=+5.0\ \mu$m, $\Delta c=c\varepsilon_y=-0.96\ \mu$m, $\Delta b=b\varepsilon_z=-2.1\ \mu$m.
> $\Delta V/V=-1.71\cdot10^{-6}$, $\Delta V=-4.1$ mm³.
> Chiffres significatifs (p. 56) : ne pas écrire $25.14285714\cdot10^{-6}$ mais $25\cdot10^{-6}$ (précision des données).

> [!warning] Erreur slide p. 57
> La slide donne $\Delta a=-5.0\ \mu$m. Comme $\varepsilon_x>0$ (traction), il faut $\Delta a=+5.0\ \mu$m. Elle arrondit aussi $\Delta b$ à $-2.0\ \mu$m (valeur : $-2.07\ \mu$m).

> [!example] Ex. 3.3 — Cercle gravé sur une plaque carrée (p. 59-61)
> Côté $l=40.0$ cm, $t=2.00$ cm, $E=200$ GPa, $\nu=0.30$, $\sigma_x=82.7$ MPa, $\sigma_y=137.8$ MPa, cercle de diamètre $d$ ($AB$ selon $y$, $CD$ selon $x$). $t\ll l$ : contraintes planes.
> $$\varepsilon_x=\frac{\sigma_x-\nu\sigma_y}{E}=0.207\cdot10^{-3}\quad\varepsilon_y=\frac{\sigma_y-\nu\sigma_x}{E}=0.565\cdot10^{-3}\quad\varepsilon_z=-\frac\nu E(\sigma_x+\sigma_y)=-0.331\cdot10^{-3}$$
> (a) $\Delta AB=\varepsilon_y d=0.56\cdot10^{-3}d$. (b) $\Delta CD=\varepsilon_x d=0.21\cdot10^{-3}d$. Le cercle devient une **ellipse**.
> (c) $\Delta t=\varepsilon_zt=-6.6\ \mu$m.
> (d) $\Delta V/V=\varepsilon_x+\varepsilon_y+\varepsilon_z=4.41\cdot10^{-4}$, $V_0=3.2\cdot10^{6}$ mm³, $\Delta V=+1.41\cdot10^3$ mm³.

> [!example] Série 3b.2 — Réservoir cylindrique
> $D=3$ m, $L=10$ m, $t=3.0$ cm, $E=200$ GPa, $\nu=0.25$, $P_{int}=830$ kPa, $P_{atm}=100$ kPa. $t/r=0.02$ : paroi mince. $p=730$ kPa, $r=1.5$ m.
> $$\sigma_1=\frac{pr}{t}=36.5\text{ MPa}\qquad\sigma_2=18.25\text{ MPa}$$
> $$\Delta C=\pi D\,\frac{\sigma_1}{E}\left(1-\frac\nu2\right)=1.50\text{ mm}\qquad\Delta L=L\,\frac{\sigma_1}{E}\left(\frac12-\nu\right)=0.46\text{ mm}$$
> La circonférence s'allonge bien plus que la longueur.

> [!warning] Erreur corrigé 3b.2
> Le corrigé annonce $\Delta L=0.43$ mm. Avec $\varepsilon_{long}=4.56\cdot10^{-5}$ et $L=10$ m : $\Delta L=0.456$ mm.

> [!example] Série 3a.2 — Ballon sphérique
> $P_{ext}=10$ kPa, $P_{int}=70$ kPa, diamètre intérieur 22 cm, $t=1.0$ mm, $E=3.5$ MPa, $\nu=0.45$. Quelle est la déformation maximale dans la paroi ?
> $$\sigma_1=\sigma_2=\frac{pr}{2t}=3.3\text{ MPa}\quad\varepsilon_1=\varepsilon_2=\frac{(1-\nu)pr}{2tE}=0.519\quad\varepsilon_z=-\frac{\nu pr}{tE}=-0.849$$
> Le maximum en valeur absolue est **hors plan** (amincissement), alors que $\sigma_z\approx0$.
> Remarque : avec des déformations de 50 à 85 %, l'hypothèse des petites déformations n'est plus valable ; c'est un exercice d'application de formules.

> [!example] Série 3a.4 — Bloc de magnésium dans une équerre en acier
> $E=45$ GPa, $\nu=0.35$, $\sigma_x=-180$ MPa, $L_x=100$, $L_y=40$, $L_z=25$ mm, faces en $z$ libres.
> (a) Hauteur inchangée : $\varepsilon_y=0$, $\sigma_z=0$, donc $\sigma_y=\nu\sigma_x=-63$ MPa.
> (b) $\varepsilon_x=(\sigma_x-\nu\sigma_y)/E=-3.51\cdot10^{-3}$, $\varepsilon_z=-\nu(\sigma_x+\sigma_y)/E=+1.89\cdot10^{-3}$.
> $\Delta A=L_xL_z[(1+\varepsilon_x)(1+\varepsilon_z)-1]=-4.07$ mm² (face supérieure ABCD).
> (c) $\Delta V=V_0\dfrac{(1-2\nu)(\sigma_x+\sigma_y)}{E}=-162$ mm³.
> (d) Même $\Delta V$, $\sigma_y=0$, nouveaux $\sigma_x=-360$ MPa et $\sigma_z$ : $\Delta V$ ne dépend que de la **somme** des contraintes normales, donc $\sigma_x+\sigma_z=-243$ MPa et $\sigma_z=+117$ MPa.

> [!warning] Corrigé 3a.4
> Les arrondis donnent $\Delta A=-4.02$ mm², $\Delta V=-160.8$ mm³ et $\sigma_z=118.8$ MPa ; les valeurs exactes sont $-4.07$ mm², $-162$ mm³ (linéarisé) et $117$ MPa. Le titre de la question (d) dit aussi $\sigma_x=-180$ MPa alors que l'énoncé et le calcul utilisent $-360$ (avec $-180$ on trouverait $\sigma_z=-63$ MPa).

> [!example] Série 3b.4 — Caoutchouc dans une rainure d'acier
> Rainure ouverte selon $z$, parois rigides en $\pm x$, pression $p_0=5$ MPa en $y$. $E=15$ GPa (valeur de l'énoncé), $\nu=0.5$. Conditions : $\varepsilon_x=0$, $\sigma_y=-p_0$, $\sigma_z=0$.
> (a) $0=\sigma_x-\nu(-p_0)\Rightarrow\sigma_x=-\nu p_0$ : pression latérale $p_x=\nu p_0=2.5$ MPa.
> (b) $e=\dfrac{\Delta V}{V}=-\dfrac{(1-2\nu)(1+\nu)p_0}{E}=0$ (incompressible).
> (c) Seul $y$ travaille ($\varepsilon_x=0$, $\sigma_z=0$) : $u_0=\frac12\sigma_y\varepsilon_y=\dfrac{(1-\nu^2)p_0^2}{2E}=625$ J/m³.

> [!example] Série 3b.3 — Plaque de magnésium, $\Delta V$ et énergie
> $b=600$ mm, $t=40$ mm, $E=45$ GPa, $\nu=0.35$, $F_x=480$ kN, $F_y=180$ kN, $V=120$ kN. $\sigma_x=20$, $\sigma_y=7.5$, $\tau_{xy}=5$ MPa.
> $$\Delta V=b\,\frac{1-2\nu}{E}(F_x+F_y)=2.64\cdot10^{-6}\text{ m}^3$$
> $$u_0=\frac{\sigma_x^2+\sigma_y^2-2\nu\sigma_x\sigma_y}{2E}+\frac{\tau_{xy}^2}{2G}=3903+750=4653\text{ J/m}^3\qquad U=u_0\,b^2t=67\text{ J}$$

> [!example] Quiz de fin de semestre Q5 — trouver $\sigma_y$ pour que $\varepsilon_z=0$ (type examen)
> Bloc isotrope, $E=25$ GPa, $\sigma_x=-150$ MPa, $\sigma_z=-25$ MPa, $b=20$ mm selon $x$, $\Delta b=-0.125$ mm, $\nu$ inconnu. $\varepsilon_x=\Delta b/b=-6.25\cdot10^{-3}$.
> $$\varepsilon_z=0\Rightarrow\sigma_z=\nu(\sigma_x+\sigma_y)\qquad E\varepsilon_x=\sigma_x-\nu(\sigma_y+\sigma_z)$$
> Avec $\nu\sigma_y=\sigma_z-\nu\sigma_x$ dans la seconde : $E\varepsilon_x=\sigma_x-\sigma_z+\nu(\sigma_x-\sigma_z)$, donc
> $$\nu=\frac{E\varepsilon_x}{\sigma_x-\sigma_z}-1=\frac{-156.25}{-125}-1=0.25\qquad\sigma_y=\frac{\sigma_z}{\nu}-\sigma_x=50\text{ MPa}$$

> [!example] Série 3b.8 (optionnel) — Colonne avec son poids
> Colonne $L=0.4$ m, $A=0.002$ m², $E=2.6$ GPa, $\nu=0.35$, compression $F/A=100$ kPa en haut, $\rho(x)=\rho_0\left[\left(\frac{x-L}{L}\right)^2+1\right]$, $\rho_0=1200$ kg/m³, $x$ vers le haut.
> $dN/dx=\rho(x)gA$, $N(L)=-F$, donc
> $$N(x)=-F-\rho_0gA\left[(L-x)+\frac{(L-x)^3}{3L^2}\right]$$
> En $L/2$ : crochet $=13L/24$, $\sigma=-100-2.55=-102.55$ kPa, $\varepsilon=-3.94\cdot10^{-5}$, $\Delta V/V=(1-2\nu)\varepsilon=-1.18\cdot10^{-5}$.
> Sans gravité : $\varepsilon=-3.85\cdot10^{-5}$, $\Delta V/V=-1.15\cdot10^{-5}$. Le poids ne pèse que 2.5 %.

## Réflexes QCM

**Questions clicker du cours**

| Question (page) | Réponse | Pourquoi |
|---|---|---|
| Aile d'avion (p. 18-19) | **Contraintes planes** | peau mince, épaisseur très petite devant les autres dimensions |
| Barrage (p. 20-21) | **Déformations planes** | très long en $z$, bloqué aux extrémités, même pression d'eau sur chaque section |
| Réservoirs cylindrique et sphérique (p. 22-23) | **Contraintes planes** | paroi mince, $\sigma$ à travers l'épaisseur négligeable |
| Ballon de plage $r=500$ mm, $t=0.1$ mm, $P_{int}=200$ kPa (p. 34-35) | **Il manque des données** | il faut $P_{atm}$. Avec 101 kPa : $\sigma\approx247$ MPa (≈ 250) ; 500 MPa est le piège |
| Cube $\sigma_z=-200$, $\sigma_y=300$, $\tau_{xz}=50$ MPa, $\nu=0.25$, $E=5$ GPa : $\varepsilon_x$ ? (p. 40-41) | $-5\cdot10^{-3}$ | $\sigma_x=0$, $\varepsilon_x=-\frac\nu E(\sigma_y+\sigma_z)$ ; le cisaillement n'intervient pas |
| Cube dans une rainure, force selon $y$, parois en $z$, libre en $x$, $\nu=0.5$ : qu'est-ce qui est nul ? (p. 42-43) | $\varepsilon_z$ et $\sigma_x$ | $z$ bloqué, $x$ libre ; $\sigma_y,\sigma_z,\varepsilon_x,\varepsilon_y\neq0$ |
| Après l'équilibre des forces, faut-il un autre équilibre ? (p. 66-67) | **Oui, les moments** | toujours nécessaire, mais déjà assuré par la symétrie $\tau_{ij}=\tau_{ji}$ |

**Proportionnalités**
- Réservoir : $\sigma\propto pr/t$. Diamètre doublé : $\sigma\times2$. Épaisseur doublée : $\sigma/2$. Diamètre et épaisseur doublés : inchangé.
- $\sigma$ ne dépend **pas** de $E$ ni de $\nu$ ; les déformations oui.
- $\Delta r=r\,\varepsilon\propto pr^2/(tE)$ : rayon doublé, $\Delta r\times4$.
- À $p,r,t$ égaux : $\sigma_{max}$ de la sphère = moitié de celle du cylindre.
- Cylindre : $\sigma_{hoop}/\sigma_{long}=2$, mais $\varepsilon_{hoop}/\varepsilon_{long}=\dfrac{2-\nu}{1-2\nu}$ (3.5 pour $\nu=0.25$, 4.25 pour $\nu=0.3$).

**Pièges éclair**
- $\nu=0.5$ : $\Delta V=0$ quelles que soient les contraintes.
- $\nu=0$ : $\sigma_z=0$ aussi en déformations planes, les deux modèles coïncident.
- Hydrostatique $\sigma$ : $\varepsilon=(1-2\nu)\sigma/E$ par axe, $\Delta V/V=3(1-2\nu)\sigma/E$.
- Contraintes planes avec $\sigma_x=-\sigma_y$ : $\varepsilon_z=0$ par hasard.
- Déformations planes en traction biaxiale : $\sigma_z>0$ (traction).

## À mettre sur le formulaire

- $\varepsilon_x=\frac1E[\sigma_x-\nu(\sigma_y+\sigma_z)]$ ; $\gamma=\tau/G$ ; $G=\frac{E}{2(1+\nu)}$
- $\Delta V/V=\frac{1-2\nu}{E}\sum\sigma$ ; $K=\frac{E}{3(1-2\nu)}$
- C. planes : $\sigma_z=0$ ; $\sigma_x=\frac{E}{1-\nu^2}(\varepsilon_x+\nu\varepsilon_y)$ ; $\varepsilon_z=-\frac{\nu}{E}(\sigma_x+\sigma_y)=-\frac{\nu}{1-\nu}(\varepsilon_x+\varepsilon_y)$
- D. planes : $\varepsilon_z=0$ ; $\sigma_z=\nu(\sigma_x+\sigma_y)$ ; $\varepsilon_x=\frac1E[(1-\nu^2)\sigma_x-\nu(1+\nu)\sigma_y]$
- Paroi mince $t<0.1r$, $p=P_{int}-P_{ext}$ ; cyl. $\sigma_1=pr/t$, $\sigma_2=pr/2t$ ; sph. $pr/2t$
- $\varepsilon$ cyl. : $\frac{pr}{2tE}(2-\nu)$, $\frac{pr}{2tE}(1-2\nu)$ ; sph. : $\frac{pr}{2tE}(1-\nu)$
- $\sigma_{ij,j}+B_i=0$ ; $\frac{dN}{dx}+q+B_xA=0$
- $\varepsilon_{kl}=\frac12(u_{k,l}+u_{l,k})$
- $u_0=\frac12(\sigma_x\varepsilon_x+\sigma_y\varepsilon_y+\tau_{xy}\gamma_{xy})$

> [!warning] Pièges
> - Confondre les deux modèles : $\sigma_z=0$ **ou** $\varepsilon_z=0$, en général pas les deux.
> - Les énoncés d'examen 2023 et 2024 disent que « contraintes **et** déformations en $z$ sont nulles » : physiquement vrai seulement si $\sigma_x+\sigma_y=0$ ou $\nu=0$. Il faut le lire comme « travaillez avec la transformation 2D dans le plan $xy$ ».
> - Calculer $\varepsilon_{hoop}=\sigma_1/E$ en oubliant Poisson.
> - Utiliser le diamètre à la place du rayon, ou la pression absolue à la place de la pression relative.
> - Aire longitudinale $2\pi rt$ (anneau), pas $\pi r^2$ (ça, c'est l'aire où pousse la pression).
> - Une face libre donne $\sigma=0$, une face bloquée donne $\varepsilon=0$ : pas l'inverse.
> - $\gamma_{xy}=2\varepsilon_{xy}$.
> - Compression = contrainte négative dans Hooke.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 3a.2 | Réservoir sphérique (ballon) | $pr/2t$, pression relative, déformation hors plan | normale |
| 3a.3 | Cylindre en laiton, axial puis hydrostatique | Hooke 3D, $\Delta h$, $\Delta V$ | normale |
| 3a.4 | Bloc contraint dans une équerre | conditions $\sigma=0$ / $\varepsilon=0$, $\Delta A$, $\Delta V$ | normale |
| 3a.7 | Démonstration des déformations planes | $\sigma_z=\nu(\sigma_x+\sigma_y)$ | normale |
| 3b.2 | Réservoir cylindrique | $\sigma$ hoop et longitudinale, allongements | normale |
| 3b.3 | Plaque en contraintes planes | $\Delta V$, densité d'énergie avec cisaillement | normale |
| 3b.4 | Caoutchouc confiné | confinement, $\nu=0.5$, énergie | normale |
| 3b.8 | Colonne avec son poids | équilibre 1D intégré | *optionnelle* |

Les autres exercices des séries 3a et 3b (3a.1, 3a.5, 3a.6, 3a.8, 3b.1, 3b.5, 3b.6, 3b.7) : [[05_Deformation_Axiale_Thermique_Energie]].

## Liens

[[03_Deformations_3D_Loi_De_Hooke]] · [[05_Deformation_Axiale_Thermique_Energie]] · [[06_Transformation_Mohr_Defaillance]] · [[02_Contraintes_Deformations_1D]] · [[_MICRO-200]]
