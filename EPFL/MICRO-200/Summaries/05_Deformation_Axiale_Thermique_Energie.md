---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-23
updated: 2026-12-23
lectures: [3]
source: ["2D  Deformation Semaine3 CdM I 2026 après cours.pdf", "Solutions CdM1 Série 3a.pdf", "Solutions CdM1 Série 3b.pdf", "Examen DBriand CdM I 2022 Solutions.pdf", "Examen DBriand CdM I 2023 Solutions.pdf", "Examen DBriand CdM I 2024 Solutions.pdf", "Quiz CdM Parties 1_2.pdf"]
tags: [deformation-axiale, rigidite, hyperstatique, effets-thermiques, energie-de-deformation]
---

# 05 — Déformation axiale, effets thermiques et énergie

> [!info] Scope
> Semaine 3, parties II à IV, slides p. 75-134 : barre chargée axialement (*axially loaded bar*), ressorts équivalents, effets thermiques (*thermal effects*), structures hyperstatiques (*statically indeterminate*), énergie de déformation (*strain energy*).
> Séries 3a (1, 5, 6, 8) et 3b (1, 3, 5, 6, 7, 8). Examens 2022 Q1, 2023 Q1, 2024 Q1. Quiz Q1 et Q6.
> Prérequis : [[01_Statique_Diagrammes_Des_Forces]], [[02_Contraintes_Deformations_1D]], [[03_Deformations_3D_Loi_De_Hooke]], [[04_Contraintes_Planes_Reservoirs_Equilibre]].

## Intuition

> [!tip] Une barre est un ressort
> Raideur $k=AE/L$. Grosse section et matériau raide : dur à allonger. Longue barre : molle. Tout le chapitre revient à : trouver la force interne $N$ dans chaque morceau, puis additionner les allongements $N\,f$ avec $f=L/AE$.

> [!tip] La gomme (p. 76)
> Presser la gomme à plat ou sur le côté ne donne pas la même réponse. La section $A$ sous le doigt et la longueur $L$ dans la direction de la force changent, donc $k=AE/L$ change, alors que $E$ reste le même. Grande aire et faible épaisseur : très raide, petite déformation, petite contrainte $F/A$.

> [!tip] Série ou parallèle
> - **Série** : même force à travers les éléments, les allongements s'additionnent (on additionne les souplesses).
> - **Parallèle** : même allongement, les forces se partagent (on additionne les raideurs). Le plus raide prend le plus de force.

> [!tip] La chaleur
> Chauffer change la **longueur naturelle** de la barre. Si rien ne la retient : elle s'allonge, aucune contrainte. Si des murs la retiennent : elle « voulait » être plus longue et on la recomprime, d'où une contrainte.

> [!tip] L'énergie
> Charger progressivement un ressort linéaire : la force monte de 0 à $F$, le travail est l'aire du triangle $F\delta/2$. Cette énergie est emmagasinée dans la matière.

## Définitions & formules

### Équilibre 1D et cinématique (S3, p. 73-78)

**Hypothèses 1D** : barre chargée selon son axe, $\sigma_{yy}=\sigma_{zz}=\tau_{xy}=\tau_{yz}=\tau_{xz}=0$. Élastique linéaire, petites déformations.

Tranche $dx$ de section $A(x)$ :

$$\frac{dN}{dx}+q(x)+B_x\,A(x)=0$$

| Symbole | Sens | Unité |
|---|---|---|
| $N(x)$ | force interne axiale, **positive en traction** | N |
| $q(x)$ | charge axiale distribuée (masses ajoutées) | N/m |
| $B_x$ | force volumique (*body force*) : gravité, champ électromagnétique | N/m³ |
| $u(x)$ | déplacement (*displacement*) de la section en $x$ | m |
| $\delta$ | allongement, positif si la barre s'allonge | m |

Figure p. 74 : une colonne encastrée en bas, tirée par $F$ en haut, avec des étagères chargées. Le poids propre est $B_x=-\rho g$ (axe $x$ vers le haut), les masses posées sont $q(x)$. **Dans la partie axiale du cours, $q=0$.**

Les déformations relatives (*strain*) dans la barre :

$$\varepsilon_{xx}=\frac{\sigma_{xx}}{E},\qquad \varepsilon_{yy}=\varepsilon_{zz}=-\frac{\nu}{E}\sigma_{xx},\qquad \varepsilon_{xx}=\frac{du}{dx},\qquad u(x)-u(0)=\int_0^x\varepsilon_{xx}(x')\,dx'$$

Les quatre étapes de tout problème (p. 78) :
1. charge interne, donc contrainte (*stress*) $\sigma=N/A$ ;
2. loi de Hooke $\sigma=E\varepsilon$ ;
3. cinématique $\varepsilon=du/dx$ (ou $\Delta L/L_0$ si uniforme) ;
4. équilibre.

### Déplacement u(x) et allongement (S3, p. 79-80, 87)

En combinant les trois relations, avec $E$ et $A$ **constants** et $q=0$ :

$$E\frac{d^2u}{dx^2}+B_x=0$$

Barre encastrée en $x=0$, tirée par $F$ en $x=L$, sans force volumique : $u''=0$, donc $u=C_1x+C_2$. Conditions aux limites (*boundary conditions*) $u(0)=0$ et $u'(L)=N(L)/AE$. On obtient $u(x)=Fx/AE$ et

$$\boxed{\delta=u(L)-u(0)=\frac{NL}{AE}}$$

valable **seulement** si $N$, $A$, $E$ sont constants sur le morceau. Sinon :

$$\boxed{\varepsilon(x)=\frac{N(x)}{A(x)E(x)},\qquad \delta=\int_0^L\frac{N(x)}{A(x)E(x)}\,dx}$$

### Barres comme ressorts (S3, p. 81-82)

| | Ressort | Barre ($A$, $E$ constants) |
|---|---|---|
| Loi | $F=k\,\Delta x$ | $N=\dfrac{AE}{L}\delta$ |
| Raideur (*stiffness*), N/m | $k$ | $k=\dfrac{AE}{L}$ |
| Souplesse (*flexibility*), m/N | $f=1/k$ | $f=\dfrac{L}{AE}$, $\delta=f\,N$ |

Dans la relation $\delta=N/k$, c'est la force **interne** du morceau qui compte, pas la force appliquée quelque part.

### Série et parallèle (S3, p. 83-86)

| | Série | Parallèle (plaque rigide qui reste droite) |
|---|---|---|
| Commun | force : $N_1=N_2=F$ | allongement : $\Delta_1=\Delta_2$ |
| S'additionne | $\Delta_{tot}=\Delta_1+\Delta_2$ | $F_{tot}=F_1+F_2$ |
| Équivalent | $k_{tot}=\left(\dfrac1{k_1}+\dfrac1{k_2}\right)^{-1}=\dfrac{k_1k_2}{k_1+k_2}$ | $k_{tot}=k_1+k_2$ |
| Partage | $\Delta_i=F/k_i$ (le plus mou s'allonge le plus) | $F_i=F\,k_i/(k_1+k_2)$ |

Attention : « série » signifie même force interne. Deux barres bout à bout avec une force extérieure à la jonction n'ont **pas** le même $N$ : on fait alors une méthode des sections.

### Déformation thermique (S3, p. 98-102)

$$\boxed{\varepsilon_T=\alpha\,(T-T_0)=\alpha\,\Delta T,\qquad \delta_T=\alpha\,\Delta T\,L}$$

$\alpha$ : coefficient de dilatation thermique linéaire (*coefficient of thermal expansion*), en 1/°C ou 1/K (un $\Delta T$ est identique en °C et en K). Hypothèses : $\alpha$ constant, $\Delta T$ uniforme, matériau isotrope.

| | $\Delta T>0$ | $\Delta T<0$ |
|---|---|---|
| $\alpha>0$ (cas courant) | $L>L_0$ | $L<L_0$ |
| $\alpha<0$ | $L<L_0$ | $L>L_0$ |

**Superposition** (p. 102) :

$$\varepsilon_{tot}=\varepsilon_{mec}+\varepsilon_T=\frac{\sigma}{E}+\alpha\Delta T\quad\Longrightarrow\quad\delta_{tot}=\frac{NL}{AE}+\alpha\,\Delta T\,L$$

La température ne crée qu'une déformation normale, pas de cisaillement.

### Contrainte thermique (S3, p. 105-106)

Barre **complètement bloquée** entre deux murs : $\varepsilon_{tot}=0$, donc $\varepsilon_{mec}=-\alpha\Delta T$ et

$$\boxed{\sigma_{mec,T}=-E\,\alpha\,\Delta T}\qquad R=EA\,\alpha\,\lvert\Delta T\rvert$$

Avec $\alpha>0$ : chauffage donne une **compression** (les murs poussent), refroidissement une **traction** (les murs tirent). La formule ne contient ni $L$ ni $A$. Elle n'est valable que pour une barre uniforme totalement bloquée. Les contraintes thermiques se superposent aux contraintes mécaniques.

### Structures hyperstatiques (S3, p. 107-109)

Système **hyperstatique** (ou indéterminé) : plus d'inconnues que d'équations d'équilibre. Une réaction est redondante (en excès pour assurer l'équilibre). Il faut une **équation de compatibilité** (*compatibility*), une condition géométrique propre au système :

| Situation | Compatibilité |
|---|---|
| barre entre deux murs | $\delta_{tot}=0$ |
| jeu (*gap*) $d$ avant le mur, contact établi | $\delta_{tot}=d$ |
| éléments en parallèle avec plaque rigide | $\delta_1=\delta_2$ |

Exemple de la p. 107 : barre entre deux murs, force $F$ (vers la droite) à la distance $\lambda L$ du mur A. Équilibre : $R_B+F-R_A=0$ ($R_A$ comptée vers la gauche, $R_B$ vers la droite). Une équation, deux inconnues. Résolution (non faite sur la slide) : $N_1=R_A$, $N_2=R_B$, et $N_1\lambda L+N_2(1-\lambda)L=0$. Donc

$$R_A=(1-\lambda)F,\qquad R_B=-\lambda F,\qquad u_{charge}=\lambda(1-\lambda)\frac{FL}{EA}$$

Le mur le plus proche de la force prend la plus grande part.

### Énergie de déformation 1D (S3, p. 116-118)

Énergie absorbée par la barre pendant le chargement = travail (*work*) de la force, aire sous la courbe $F$-$\delta$ (la figure montre une bande $F_1\,d\delta_1$ sous une courbe quelconque) :

$$U=W=\int_0^{\delta}F_1\,d\delta_1\qquad[\text{J}]$$

En élasticité linéaire, la courbe est une droite et l'aire un triangle :

$$\boxed{U=\frac{F\delta}{2}=\frac{F^2L}{2EA}=\frac{EA\,\delta^2}{2L}=\frac{F^2}{2k}=\frac{k\,\delta^2}{2}}$$

Plusieurs morceaux : $U=\sum_i N_i^2L_i/(2E_iA_i)$, ou $\int_0^L N(x)^2/(2EA)\,dx$ si $N$ varie.

### Densité d'énergie 1D (S3, p. 119-122)

Énergie par unité de volume, en J/m³ (= Pa). Même calcul que $U_{ressort}=\int_0^x kx\,dx=kx^2/2$ :

$$\boxed{U_0=\int_0^{\varepsilon}\sigma\,d\varepsilon=\frac12E\varepsilon^2=\frac{\sigma^2}{2E}=\frac12\sigma\varepsilon},\qquad U=\int_V U_0\,dV$$

- $U_0$ : aire **sous** la courbe $\sigma$-$\varepsilon$ ; $\partial U_0/\partial\varepsilon=\sigma$.
- $U_0'$ (ou $U_0^C$), densité d'énergie **complémentaire** : aire **au-dessus** de la courbe, $\sigma^2/2E$ ; $\partial U_0'/\partial\sigma=\varepsilon$. En linéaire, $U_0'=U_0$.

**Avec température**, la droite est décalée : $\sigma=E(\varepsilon-\varepsilon_T)$ part de $\varepsilon=\varepsilon_T$ sur l'axe horizontal.

$$\boxed{U_0=\int_{\varepsilon_T}^{\varepsilon}E(\varepsilon-\varepsilon_T)\,d\varepsilon=\frac12E(\varepsilon_{tot}-\varepsilon_T)^2=\frac12E\,\varepsilon_{mec}^2}$$

Conséquences : seule la déformation **mécanique** stocke de l'énergie. Une barre libre qu'on chauffe ne change pas d'énergie. Une barre libre chargée par $F$ puis chauffée garde le même triangle, donc le même $U_0$.

### Énergie 2D et 3D (S3, p. 127-129)

Cube élémentaire : $W=\int F_i\,d\delta_i=\frac12F_i\delta_i$ en linéaire. Formule générale 3D :

$$\boxed{u_0=\frac12\left(\sigma_x\varepsilon_x+\sigma_y\varepsilon_y+\sigma_z\varepsilon_z+\tau_{xy}\gamma_{xy}+\tau_{yz}\gamma_{yz}+\tau_{zx}\gamma_{zx}\right)}$$

**Contraintes planes uniquement** (*plane stress*) :

$$u_0=\frac1{2E}\left(\sigma_x^2+\sigma_y^2-2\nu\sigma_x\sigma_y\right)+\frac{\tau_{xy}^2}{2G}$$

$$u_0=\frac{E}{2(1-\nu^2)}\left(\varepsilon_x^2+\varepsilon_y^2+2\nu\varepsilon_x\varepsilon_y\right)+\frac{G\gamma_{xy}^2}{2}$$

avec $G=E/2(1+\nu)$ et $\gamma_{xy}=2\varepsilon_{xy}$ (distorsion d'ingénieur, *engineering shear strain*).

### Contraintes planes et déformations planes (S3, p. 130-131)

| | $\sigma_x,\sigma_y$ | $\sigma_z$ | $\varepsilon_x,\varepsilon_y$ | $\varepsilon_z$ | $\tau_{xy}$, $\gamma_{xy}$ | termes $xz$, $yz$ |
|---|---|---|---|---|---|---|
| Contraintes planes | oui | **0** | oui | non nul | oui | 0 |
| Déformations planes (*plane strain*) | oui | non nul | oui | **0** | oui | 0 |

Question de cours « quel cas est le plus efficace énergétiquement ? » : le point de la slide est que le terme $\sigma_z\varepsilon_z$ est **nul dans les deux cas** (l'un des deux facteurs est nul). Il ne reste que les termes du plan.

Complément (hors slide) : « efficace » dépend de ce qu'on fixe. À contraintes $\sigma_x,\sigma_y$ égales, les déformations planes stockent moins (matière plus raide, $\sigma_z=\nu(\sigma_x+\sigma_y)$) : $u_{0,\,dp}=u_{0,\,cp}-\nu^2(\sigma_x+\sigma_y)^2/2E$. À déformations égales, elles stockent plus.

## Méthodes

> [!abstract] 1. Barre à plusieurs segments (série 3a.5, 3b.5, quiz Q1)
> 1. Diagramme des corps libres global, calculer la réaction.
> 2. Découper en segments : une coupure à **chaque** changement de force, de section ou de matériau. Les segments ne sont pas des sections (p. 90).
> 3. Pour chaque segment, méthode des sections avec $N$ dessiné en traction : $N_i$ signé.
> 4. $\delta=\sum N_iL_i/(E_iA_i)$, plus $\sum\alpha_i\Delta T L_i$ s'il y a une température. Un ressort ajoute $N/k_s$.
> 5. « Quelle force pour un déplacement nul ? » : poser $\delta=0$ et isoler.
>
> Contraintes : $\sigma_i=N_i/A_i$. Le déplacement d'un point est la somme des $\delta$ entre l'encastrement et ce point.

> [!abstract] 2. Grandeurs qui varient avec x (p. 93-95, série 3a.8, 3b.6, examen 2023)
> 1. Écrire $N(x)$ (coupure en $x$, ou intégrer $dN/dx=-B_xA$ depuis l'extrémité chargée).
> 2. Écrire $A(x)$ : rayon ou côté **linéaire** en $x$, $r(x)=r_0+(r_L-r_0)x/L$, puis élever au carré.
> 3. Vérifier $r(0)$ et $r(L)$.
> 4. $\delta=\int N/(EA)\,dx$, en coupant l'intégrale à chaque saut de $N$.
>
> Utile : $\displaystyle\int\frac{dx}{(a+bx)^2}=-\frac{1}{b(a+bx)}$ et $\displaystyle\int\frac{dx}{1+\alpha x}=\frac{\ln(1+\alpha x)}{\alpha}$.

> [!abstract] 3. Barre composite en parallèle (série 3a.6)
> 1. Même $\delta$ (compatibilité) et $F=N_A+N_B$ (équilibre).
> 2. $\delta=FL/(E_AA_A+E_BA_B)$, $\varepsilon=\delta/L$ identique dans les deux.
> 3. $\sigma_i=E_i\varepsilon$, $N_i=F\,E_iA_i/\sum E_jA_j$.

> [!abstract] 4. Hyperstatique, avec ou sans température (examen 2022)
> 1. DCL, équation d'équilibre, compter les inconnues.
> 2. S'il y a un jeu $d$ : température de contact $\Delta T_g=d/\sum\alpha_iL_i$. En dessous : $R=0$.
> 3. Retirer un mur (réaction redondante) : $\delta_T=\sum\alpha_i\Delta TL_i$.
> 4. La remettre : $\delta_R=-R\sum f_i$ (compression) et $\delta_F$ pour les forces extérieures.
> 5. Compatibilité : $\delta_T+\delta_F+\delta_R=d$ (ou 0).
> 6. Résoudre : $R$, puis $N_i$, $\sigma_i=N_i/A_i$. Contrôler le signe.
>
> Deux barres en série : $R=(\delta_T-d)/(f_1+f_2)$.

> [!abstract] 5. Déplacement par l'énergie (p. 123-124)
> 1. **Une seule** force $F$, et on cherche le déplacement de son point d'application dans sa direction.
> 2. Équilibre des nœuds : $N_i$ en fonction de $F$. Géométrie : $L_i$.
> 3. $U=\sum N_i^2L_i/(2E_iA_i)$.
> 4. $U=W=F\delta/2$, donc $\delta=2U/F$.

> [!abstract] 6. Énergie et densité d'énergie (examen 2024 e, série 3b)
> - Système à barres : $U=\sum N_i^2/(2k_i)$ avec $N_i$ la force **interne**. Barres parallèles : sommer chaque barre.
> - Thermique : trouver $\sigma$ ou $\varepsilon_{mec}=\varepsilon_{tot}-\varepsilon_T$, puis $U_0=\sigma^2/2E$.
> - 2D/3D : écrire les tenseurs, doubler les $\varepsilon_{xy}$ pour avoir $\gamma_{xy}$, appliquer $u_0$, puis $U=u_0V$.

> [!abstract] Comment c'est posé à l'examen
> Structure en plusieurs parties : DCL et réaction, $N$ par segment, allongement **analytique**, condition ($\delta=0$, plaque horizontale, fermeture d'un jeu), puis contrainte et énergie. Les valeurs numériques viennent après l'expression : « résoudre des systèmes d'équations uniquement numériquement ne rapportera aucun point ».

## Exemples

> [!example] Ex. 3.4, rayon minimal d'une barre d'acier (p. 88-89)
> $L=10$ m, $F=5$ kN, $\delta\le3$ mm, $\sigma\le150$ MPa, $E=200$ GPa. Deux critères, on prend le plus sévère.
>
> Contrainte : $A\ge F/\sigma_{adm}=3.33\cdot10^{-5}$ m².
>
> Allongement : $A\ge FL/(E\,\delta_{max})=8.33\cdot10^{-5}$ m². C'est lui qui dimensionne.
>
> $$r_{min}=\sqrt{A/\pi}=5.15\text{ mm}\approx0.52\text{ cm}$$

> [!warning] Coquille p. 89
> La slide écrit $A_{min,\sigma}=\frac13 10^{-5}$ m². La valeur correcte est $\frac13 10^{-4}=3.33\cdot10^{-5}$ m². La conclusion ne change pas.

> [!example] Ex. 3.5, deux forces (p. 90-92)
> Barre $E$, $A$, longueur $L$, encastrée à gauche, $F$ au milieu et $F$ au bout, toutes deux vers la droite. Réaction : $R+2F=0$, $R=-2F$ (vers la gauche).
>
> Segment 1 : $N=2F$. Segment 2 : $N=F$. Chaque segment a $k=AE/(L/2)=2AE/L$.
>
> $$\delta_{tot}=\frac{2F}{k}+\frac{F}{k}=\frac{FL}{AE}+\frac{FL}{2AE}=\frac32\frac{FL}{AE}$$

> [!example] Ex. 3.6, alliage à module variable (p. 93)
> $E(x)=E_0(1+\alpha x)$ (ici $\alpha$ n'est **pas** la dilatation, il est en 1/m). $N=F$ et $\sigma=F/A$ constants, mais pas $\varepsilon$.
>
> $$\delta=\frac FA\int_0^L\frac{dx}{E_0(1+\alpha x)}=\frac{F}{AE_0}\,\frac{\ln(1+\alpha L)}{\alpha}$$
>
> Raideur équivalente : $k=AE_0\,\alpha/\ln(1+\alpha L)\neq AE/L$. Contrôle : si $\alpha\to0$, on retrouve $AE_0/L$.

> [!example] Ex. 3.7, barre avec son poids (p. 94-95)
> Barre verticale encastrée en bas, $F$ vers le haut au sommet, $x$ vers le haut, masse volumique $\rho$.
>
> Par coupure (morceau du haut, longueur $L-x$) : $F-N(x)-\rho Ag(L-x)=0$.
>
> Par l'équation différentielle : $B_x=-\rho g$, $dN/dx=\rho gA$, intégrée de $x$ à $L$ avec $N(L)=F$.
>
> Les deux donnent $N(x)=F-\rho Ag(L-x)$, non constant.
>
> $$\delta=\int_0^L\frac{N}{EA}dx=\frac1{EA}\left(FL-\rho Ag\frac{L^2}{2}\right)=\frac{FL}{EA}-\frac{\rho gL^2}{2E}$$
>
> Pas de raideur unique ($\delta$ n'est pas proportionnel à $F$). Le terme de poids ne dépend pas de $A$ : c'est le poids total $\rho ALg$ appliqué à mi-longueur.

> [!example] Barre chauffée entre deux murs (p. 110-113)
> $E=100$ GPa, $L=10$ m, $d=1$ cm (diamètre), $\alpha=20\cdot10^{-6}$ °C⁻¹, $\Delta T=200$ °C.
>
> Équilibre : $R_B-R_A=0$. Compatibilité : $\delta_{AB}=0$.
>
> Dilatation libre : $\delta_T=\alpha\Delta TL$. Effet de $R_A$ : $\delta_{RA}=-f_{AB}R_A$ avec $f_{AB}=L/AE$.
>
> $$\alpha\Delta TL-\frac{L}{AE}R_A=0\;\Rightarrow\;R_A=\alpha\,\Delta T\,EA,\qquad\sigma=\frac{N}{A}=\frac{-R_A}{A}=-\alpha\,\Delta T\,E$$
>
> $A=7.854\cdot10^{-5}$ m², $R_A=31.4$ kN, $\sigma=-400$ MPa (compression). $L$ n'intervient pas.

> [!example] Ex. 3.8, charpente à deux barres par l'énergie (p. 123-124, Gere & Goodno)
> Deux barres identiques $EA$ suspendues à A et C, se rejoignant en B, chacune à l'angle $\beta$ de la **verticale**, hauteur $H$. Charge $F$ vers le bas en B. Chercher $\delta_B$.
>
> Nœud B : $2N\cos\beta=F$, donc $N=F/(2\cos\beta)$. Longueur : $L=H/\cos\beta$.
>
> $$U=2\,\frac{N^2L}{2EA}=\frac{F^2H}{4EA\cos^3\beta}$$
>
> $$U=W=\frac{F\delta_B}{2}\;\Rightarrow\;\delta_B=\frac{FH}{2EA\cos^3\beta}$$

> [!example] Série 3b.5, barres et ressort en série
> De bas en haut : D encastré, D-C longueur $2L$ (section $A$), C-B longueur $2L$ (section $A$), B-A longueur $L$ (section $A_*$, ou ressort $k_s$). $F_1$ vers le haut en A, $F_2$ vers le bas en B, $F_3$ vers le haut en C.
>
> Réaction : $R_D=F_1-F_2+F_3$ (vers le bas). Coupures :
> $N_{AB}=F_1$, $N_{BC}=F_1-F_2$, $N_{CD}=F_1-F_2+F_3$.
>
> $$\delta_a=\frac1E\left(\frac{N_{CD}\,2L}{A}+\frac{N_{BC}\,2L}{A}+\frac{N_{AB}\,L}{A_*}\right),\qquad\delta_b=\frac{2L}{EA}\left(N_{CD}+N_{BC}\right)+\frac{N_{AB}}{k_s}$$
>
> $A=3$ cm², $A_*=2$ cm², $E=25$ GPa, $L=10$ cm, $F_1=30$, $F_2=45$, $F_3=75$ kN, $k_s=10^8$ N/m : $N=30,\,-15,\,60$ kN. $\delta_a=1.6-0.4+0.6=1.8$ mm ; $\delta_b=1.2+0.3=1.5$ mm.

> [!example] Examen 2024 Q1, barres parallèles + barre simple + température
> Mur A, **deux** barres AB en parallèle (diamètre 4 cm, $L_{AB}=1$ m), plaque rigide en B, barre BC (diamètre 6 cm, $L_{BC}=0.6$ m). $F_C=5$ kN vers $+x$ en C, $F_B$ vers $-x$ en B. $E=200$ GPa, $\alpha=10^{-6}$ °C⁻¹, $\Delta T=10$ °C. La structure est libre en C : **isostatique**.
>
> Équilibre : $R=F_C-F_B$. Forces internes : $N_{BC}=F_C$, et $(F_C-F_B)/2$ dans chaque barre AB.
>
> Thermique seul : $\delta_T=\alpha\Delta T(L_{AB}+L_{BC})=1.6\cdot10^{-5}$ m.
>
> Déplacement de C nul :
> $$\frac{(F_C-F_B)L_{AB}}{2EA_{AB}}+\frac{F_CL_{BC}}{EA_{BC}}+\delta_T=0\;\Rightarrow\;F_B=F_C+\frac{2EA_{AB}}{L_{AB}}\left(\frac{F_CL_{BC}}{EA_{BC}}+\delta_T\right)$$
>
> $A_{AB}=1.257\cdot10^{-3}$ m², $A_{BC}=2.827\cdot10^{-3}$ m², $F_B=15\,709$ N.
>
> $\sigma_{AB}=(F_C-F_B)/2A_{AB}=-4.26$ MPa.
>
> Énergie ($k_{AB}$ = raideur d'**une** barre) :
> $$U=2\cdot\frac{[(F_C-F_B)/2]^2}{2k_{AB}}+\frac{F_C^2}{2k_{BC}}=\frac{(F_C-F_B)^2}{4k_{AB}}+\frac{F_C^2}{2k_{BC}}$$

> [!example] Examen 2022 Q1 partie 2, deux barres et un jeu
> Barre 1 ($L_1,E_1,A_1,\alpha_1$) fixée au mur de gauche, barre 2 fixée au mur de droite, jeu $d$. Pas de force extérieure.
>
> Fermeture du jeu : $d=(\alpha_1L_1+\alpha_2L_2)\Delta T_g$. À cet instant $\delta_{AB}=\alpha_1L_1\Delta T_g$, sans contrainte.
>
> Pour $\Delta T_f>\Delta T_g$ : $R_A=R_D=R$ et $\delta_T+\delta_{mec}=d$ avec $\delta_{mec}=-R(f_1+f_2)$, $f_i=L_i/A_iE_i$ :
> $$R=\frac{(\alpha_1L_1+\alpha_2L_2)\Delta T_f-d}{f_1+f_2},\qquad\sigma_1=-\frac{R}{A_1},\quad\sigma_2=-\frac{R}{A_2}$$
>
> Les deux segments sont en compression. Densités d'énergie : $u_{0,i}=R^2/(2E_iA_i^2)$. Énergie totale : $U=\frac12R^2(f_1+f_2)$.

> [!warning] Erreur dans le corrigé 2022, question f
> Le corrigé pose $\varepsilon_{mec,i}=-\alpha_i(\Delta T_f-\Delta T_g)$, comme si **chaque** barre était bloquée individuellement, et obtient $U_0=\frac12(\Delta T_g-\Delta T_f)^2(E_1\alpha_1^2+E_2\alpha_2^2)$. C'est faux en général et contradictoire avec sa propre question h : en série, seule la **somme** des longueurs est bloquée et la force $R$ est commune, donc $\varepsilon_{mec,i}=-R/(E_iA_i)$. De plus, des densités d'énergie de deux volumes différents ne s'additionnent pas ; on additionne les énergies $u_{0,i}A_iL_i$.

> [!example] Examen 2022 Q1 partie 1 et examen 2023 Q1 (résultats à savoir refaire)
> **2022** : mur A, barre 1 (A-B, longueur $L$), barre 2 (B-D, longueur $L$), $2F$ vers $-x$ en B, $F$ vers $+x$ en C (milieu de BD), $\Delta T$. $N_{AB}=-F$, $N_{BC}=F$, $N_{CD}=0$.
> $$\delta=-\frac{FL}{A_1E_1}+\frac{FL}{2A_2E_2}+(\alpha_1+\alpha_2)L\Delta T,\qquad\delta=0\Rightarrow F=\frac{(\alpha_1+\alpha_2)\Delta T}{\frac1{A_1E_1}-\frac1{2A_2E_2}}$$
>
> **2023** : de A à C, barres en série (1 : $L$ ; 2 : $2L$), le tout en parallèle avec un ressort $k_s$ ; de C à E, cône de rayon $4R$ en C et $R$ en E. $F$ vers le haut en C, $2F$ vers le bas en D (à $2L$ de C), $F$ vers le bas en E. Réaction $R_A=2F$.
> - $k_{AC}=\dfrac{A_1E_1A_2E_2}{L(2A_1E_1+A_2E_2)}$, $N_{AC}+N_s=-2F$, même $\delta$ : $k_s=k_{AC}N_s/N_{AC}$.
> - Si $N_{AC}=N_s=-F$ : $\delta_C=-F/k_{AC}=-F/k_s$.
> - $N_{CD}=-3F$, $N_{DE}=-F$, $r(y)=4R-Ry/L$ depuis C :
> $$\delta_{CE}=\int_0^{2L}\frac{-3F\,dy}{E_1\pi r^2}+\int_{2L}^{3L}\frac{-F\,dy}{E_1\pi r^2}=-\frac{3FL}{4\pi E_1R^2}-\frac{FL}{2\pi E_1R^2}=-\frac{5FL}{4\pi E_1R^2}$$

> [!example] Série 3b.1, charge + température + blocage
> Barre $L=10$ cm, $A=4$ cm², $E=40$ GPa, $\alpha=10^{-5}$ K⁻¹, $F=480$ N, de 25 °C à 500 °C.
>
> $\delta=\dfrac{FL}{EA}+\alpha\Delta TL=3\ \mu\text m+475\ \mu\text m=478\ \mu$m.
>
> $U_0=\frac12E\left(\dfrac{F}{EA}\right)^2=18$ J/m³ (le thermique ne compte pas).
>
> Ensuite, sans force, bloquée à 500 °C puis plongée à $-200$ °C ($\Delta T=-700$ K) : $\sigma=-E\alpha\Delta T=+280$ MPa (traction).

## Réflexes QCM

### Questions posées en cours

> [!example] Clicker p. 83-84 : deux barres bout à bout, $k_{tot}$ ?
> A. $k_1+k_2$ ; B. $k_1^{-1}+k_2^{-1}$ ; C. $(k_1^{-1}+k_2^{-1})^{-1}$.
> **C** : série, les allongements s'ajoutent. B n'a même pas les bonnes unités (m/N, c'est $f_{tot}$). (62 % justes.)

> [!example] Clicker p. 85-86 : deux barres côte à côte avec plaque
> **A**, $k_1+k_2$ : même allongement, les forces s'ajoutent.

> [!example] Clicker p. 96-97 : âme A et gaine B, la force interne est-elle la même dans les deux ?
> **C, ça dépend**. $N_A+N_B=F$ et $N_A/(E_AA_A)=N_B/(E_BA_B)$. Donc $N_A=N_B$ seulement si $E_AA_A=E_BA_B$.

> [!example] Clicker p. 103-104 : la barre se décolle du mur
> Barre à $-6$ °C touchant un mur, puis elle s'en éloigne de $d=2$ mm. Longueur **finale** 98 mm, $\alpha=-16\cdot10^{-5}$ °C⁻¹. Température finale ? Choix : $-125$, 119, 125, $-131$ °C, aucune.
> La longueur initiale est $L+d=100$ mm, donc $\varepsilon_T=-2/100=-0.02$, $\Delta T=\varepsilon_T/\alpha=+125$ °C, $T=-6+125=$ **119 °C (B)**.
> Pièges : répondre $\Delta T$ au lieu de $T$ ; $\alpha<0$, donc la barre raccourcit en chauffant.

> [!example] Clicker p. 108-109 : barre entre deux murs, chauffée
> **Indéterminé** (hyperstatique) : une équation $R_{TA}-R_{TB}=0$, deux inconnues. (59 % avaient répondu « déterminé ».)

> [!example] Clicker p. 125-126 : $U_0$ d'une barre chauffée et comprimée
> $E=200$ GPa, $\alpha=10^{-5}$ K⁻¹, 20 à 120 °C, $L=0.5$ m, section $0.01\times0.03$ m, force $F$ maintenue, allongement **total** $\delta(L)=0$. Choix : 100 kPa, 200 kJ, 0, 100 kJ, 200 kPa.
> $\varepsilon_{tot}=0$, $\varepsilon_T=10^{-3}$, $U_0=\frac12E\varepsilon_T^2=10^5$ J/m³ $=$ **100 kPa (A)**. Pa et J/m³ sont la même unité ; des kJ seuls sont une énergie, pas une densité. (En plus : $F=60$ kN, $U=15$ J.)

> [!warning] Énoncé p. 126
> La p. 126 écrit « l'élongation **due à la force F** est de 0 », ce qui impliquerait $F=0$ et $U_0=0$. La bonne lecture est celle de la p. 125 : l'allongement **total** est nul.

> [!example] Clicker p. 132-133 : plaque en déformations planes, $U_0$ ?
> $$\hat\sigma=\begin{pmatrix}2&0.5&0\\0.5&1&0\\0&0&1\end{pmatrix}\text{MPa},\qquad\hat\varepsilon=\begin{pmatrix}5&4&0\\4&2&0\\0&0&0\end{pmatrix}\cdot10^{-4}$$
> Choix : 650, 800, 1400, 700, 1300 J/m³.
> $\gamma_{xy}=2\varepsilon_{xy}=8\cdot10^{-4}$, et $\sigma_z\varepsilon_z=0$ :
> $u_0=\frac12(1000+200+400)=$ **800 J/m³ (B)**.
> **Grand piège** : oublier le facteur 2 donne 700 (80 % de l'amphi !). Le terme croisé vaut $2\,\tau_{xy}\varepsilon_{xy}$.
> (Ces deux tenseurs ne sont pas compatibles avec un matériau isotrope : c'est un exercice de calcul seulement.)

### Proportionnalités (barre, $F$ donnée)

| Si on double | $k$ | $\sigma$ | $\delta$ | $U$ | $U_0$ |
|---|---|---|---|---|---|
| le diamètre | ×4 | ÷4 | ÷4 | ÷4 | ÷16 |
| la longueur | ÷2 | = | ×2 | ×2 | = |
| $E$ | ×2 | = | ÷2 | ÷2 | ÷2 |
| la force $F$ | = | ×2 | ×2 | ×4 | ×4 |

À **déplacement imposé** $\delta$, c'est l'inverse pour l'énergie : $U=k\delta^2/2$ croît avec $k$.

Barre bloquée chauffée : $\sigma=-E\alpha\Delta T$ indépendante de $A$ et $L$ ; $R$ ×4 si le diamètre double ; $\delta=0$ ; $U_0\propto\Delta T^2$ ; $U\propto AL\,\Delta T^2$.

### Contrôles rapides
- Barre libre chauffée : $\delta\neq0$, $\sigma=0$, $U=0$.
- Barre isostatique chauffée et chargée : la température change $\delta$, pas $N$, ni $\sigma$, ni $U$.
- Barre hyperstatique chauffée : la température change $R$, $\sigma$ et $U$.
- Ressorts en série : $k_{tot}$ plus petit que le plus petit. En parallèle : plus grand que le plus grand.
- Deux ressorts identiques : série $k/2$, parallèle $2k$.
- Barre entre deux murs avec force au milieu : chaque mur prend $F/2$.
- $U$ n'est pas linéaire : $U(F_1+F_2)\neq U(F_1)+U(F_2)$. Ne jamais superposer des énergies de charges différentes sur la même barre.
- $\delta$ total nul ne veut pas dire $\sigma$ nulle partout (série 3a.5).

## À mettre sur le formulaire

- $\frac{dN}{dx}+q+B_xA=0$ ; poids : $B_x=-\rho g$ ($x$ vers le haut) ; $EAu''+q=0$ si $B_x=0$
- $\delta=\frac{NL}{AE}+\alpha\Delta TL$ ; $\delta=\int\left(\frac{N(x)}{EA(x)}+\alpha\Delta T\right)dx$
- $k=AE/L$, $f=1/k$ ; série $\sum f_i$ ; parallèle $\sum k_i$
- Bloquée : $\sigma=-E\alpha\Delta T$ ; jeu : $R=\frac{\sum\alpha_iL_i\Delta T-d}{\sum f_i}$
- Parallèle hétérogène : $N_i=F\,E_iA_i/\sum E_jA_j$
- $U=\frac{F\delta}{2}=\sum\frac{N_i^2L_i}{2E_iA_i}$ ; $U_0=\frac12E(\varepsilon-\varepsilon_T)^2=\sigma^2/2E$
- $u_0=\frac12\sum(\sigma\varepsilon+\tau\gamma)$, $\gamma=2\varepsilon_{xy}$
- Plan de contraintes : $u_0=\frac{\sigma_x^2+\sigma_y^2-2\nu\sigma_x\sigma_y}{2E}+\frac{\tau_{xy}^2}{2G}$
- $\int\frac{dx}{(a+bx)^2}=\frac{-1}{b(a+bx)}$ ; cône plein de diamètres $d$, $D$ : $\delta=\frac{4FL}{\pi EdD}$

> [!warning] Pièges
> - Utiliser la force **appliquée** au lieu de la force **interne** $N$ du segment.
> - Oublier une coupure là où une force s'applique au milieu d'une barre.
> - Signe : traction positive. Dessiner $N$ sortant de la coupure et laisser l'algèbre donner le signe.
> - Diamètre ou rayon ? $A=\pi d^2/4=\pi r^2$. cm² $=10^{-4}$ m², mm² $=10^{-6}$ m².
> - Deux barres identiques en parallèle : $A$ total $=2A$, ou $N/2$ par barre, pas les deux à la fois.
> - $\sigma=-E\alpha\Delta T$ seulement pour une barre uniforme **totalement** bloquée. Avec jeu, ressort ou barres en série : écrire la compatibilité.
> - Jeu : vérifier qu'il se ferme ($\delta_T>d$) avant de mettre une réaction.
> - $U_0$ utilise $\varepsilon_{mec}$, pas $\varepsilon_{tot}$.
> - $U=W=F\delta/2$ ne donne que le déplacement sous l'unique force, dans sa direction.
> - Le facteur $\frac12$ et le $\gamma=2\varepsilon_{xy}$.
> - Les formules 2D de $u_0$ en $E,\nu$ ne valent qu'en contraintes planes.

> [!warning] Quiz Q6 : valeur officielle discutable
> Barre $L=25$ m, $E=10$ MPa, $\alpha=40\cdot10^{-5}$ °C⁻¹, $\Delta T=90$ °C, mur à $d=0.15$ m. $\delta_T=0.9$ m, $\delta_{mec}=0.15-0.9=-0.75$ m. Le quiz divise par $L+d=25.15$ m et trouve $\sigma=-298$ kPa, $u_0=4446$ J/m³. Avec la convention du cours (déformation rapportée à la longueur initiale $L$) : $\varepsilon_{mec}=0.15/25-0.036=-0.030$, $\sigma=-300$ kPa, $u_0=$ **4500 J/m³**. Dans un QCM qui ne propose que 4446, c'est la valeur des enseignants.

> [!example] Quiz Q1 (très représentatif)
> Aluminium $E=70$ GPa, mur en C, CB (0.5 m, diamètre 60 mm), BA (0.4 m, diamètre 20 mm), $F_1=4$ kN vers la droite en A, $F_2$ vers la gauche en B. $F_2$ pour $u_A=0$ ?
> $N_{AB}=F_1$, $N_{BC}=F_1-F_2$ :
> $$\frac{F_1L_{AB}}{EA_{AB}}+\frac{(F_1-F_2)L_{BC}}{EA_{BC}}=0\;\Rightarrow\;F_2=F_1\left(1+\frac{L_{AB}A_{BC}}{L_{BC}A_{AB}}\right)=8.2F_1=32.8\text{ kN}$$
> $\sigma_{CB}=(F_1-F_2)/A_{BC}=-10.2$ MPa.

## Exercices de la série

Priorité : ⭐ à faire en premier, normale, *optionnelle* (marquée OPTIONAL dans la série). Les autres exercices des séries 3a et 3b (réservoirs, Hooke 3D) sont traités dans [[04_Contraintes_Planes_Reservoirs_Equilibre]] et [[03_Deformations_3D_Loi_De_Hooke]].

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 3a.1 | Traction, barre acier + alu | $\delta$ en série, Poisson, $E=2G(1+\nu)$ ($F=120$ kN, $\delta=0.894$ mm) | normale |
| 3a.5 | Barre multi-segments + 2 barres parallèles | sections, série/parallèle ($u_D=0$, $\sigma_{CD}=F/2A$) | ⭐ |
| 3a.6 | Barre composite âme + gaine | parallèle, compatibilité ($\delta=7.2$ mm, 8 et 18 MPa) | ⭐ |
| 3a.8 | Barre tronconique | intégrale à section variable | *optionnelle* (mais type examen 2023) |
| 3b.1 | Charge, température, blocage | superposition, $U_0$, contrainte thermique | ⭐ |
| 3b.3 | Plaque en contraintes planes | $u_0$ 2D, $U$, $\Delta V$ (4653 J/m³, 67 J) | normale |
| 3b.4 | Caoutchouc confiné | Hooke 3D puis $u_0=p_0^2(1-\nu^2)/2E=625$ J/m³ | normale |
| 3b.5 | Barres et ressort en série | DCL, $N$ par segment, ressort | ⭐ |
| 3b.6 | Poteau à section carrée variable | réaction, $\sigma(y)$, intégrale ($\delta_{AC}=-F/E_{AC}L$) | ⭐ |
| 3b.7 | Jauge sur poutre en silicium | $\alpha<0$, facteur de jauge (100.003 µm, 2.003 V) | *optionnelle* |
| 3b.8 | Colonne à densité variable | $dN/dx$ avec poids ($-102.55$ kPa au milieu) | *optionnelle* |

## Liens

- [[_MICRO-200]]
- [[01_Statique_Diagrammes_Des_Forces]] : DCL et méthode des sections
- [[02_Contraintes_Deformations_1D]] : $\sigma$, $\varepsilon$, loi de Hooke
- [[03_Deformations_3D_Loi_De_Hooke]] : Poisson, matrices, $G$
- [[04_Contraintes_Planes_Reservoirs_Equilibre]] : contraintes planes, équilibre local
- [[06_Transformation_Mohr_Defaillance]] : contraintes principales et critères de rupture appliqués à ces $\sigma$
- [[07_Torsion]] : même logique avec $k=GI_p/L$ et $U=GI_p\phi^2/2L$
