---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [8]
source: ["2026_Semaine8a_flèche1of2_afterclass.pdf", "2026_Series8a_Solutions.pdf", "CdM 2022_solution Q1 et Q2 1.pdf", "2025Questions_Solutions_Karampinos.pdf"]
tags: [fleche, poutre, euler-bernoulli, integration-double, conditions-aux-limites, continuite, superposition, tableau-de-fleches, matrice-de-souplesse]
---
# 11 — Flèche des poutres

> [!info] Scope
> Semaine 8a, slides **p. 1-57** (numéros = pages du PDF ; le numéro imprimé sur la slide est décalé de 1 à partir de p. 5). Trois parties : (1) relation courbure-moment, intégration, conditions aux bords (p. 4-28) ; (2) poutres à plusieurs zones, continuité (p. 29-41) ; (3) superposition et tableaux (p. 42-57).
> Série 8a : 8a.1 à 8a.5 (PDF de la série, 29 p.). Examens : 2022 Q2b (poutre avec appui, superposition), 2025 Q2d (deux moments d'extrémité, appui au milieu). Ces deux questions sont **hyperstatiques** : l'équation de flèche en est l'outil, la méthode complète est dans [[13_Poutres_Hyperstatiques]].
> Prérequis : [[08_Forces_Internes_Poutres]] ($q\to V\to M$), [[09_Flexion_Pure_Moment_Quadratique]] ($\kappa=M/EI$, $I_{z,y_0}$), [[10_Charges_Axiales_Poutres_Composites]] ($\langle EI\rangle$).
> Suite : [[12_Lames_Flexibles_Raideurs]] réutilise la forme matricielle de p. 52.
> Exclusions : aucune dans cette semaine (le tableau complet de Gere & Goodno, annexe G ou H, est sur Moodle ; p. 45 en montre deux cas). Castigliano n'est pas ici (voir [[14_Energie_De_Deformation_Impact]]).

## Intuition

> [!tip] La flèche est une courbure intégrée deux fois (p. 5-8)
> Le moment dit **à quel point la poutre se courbe** : $\kappa=M/EI$. La pente est l'intégrale de la courbure, la flèche est l'intégrale de la pente. Donc : charge $\to$ (1 intégration) $V\to$ (2) $M\to$ (3) $\theta\to$ (4) $w$. Chaque intégration ajoute **une constante**, chaque condition au bord ou de raccord en fixe une.

> [!tip] Un appui interdit un déplacement, il laisse libre le reste (p. 15-20)
> Un encastrement interdit le déplacement **et** la rotation ($w=0$, $w'=0$). Un pivot interdit seulement le déplacement et ne transmet aucun moment ($w=0$, $M=0$). Un bout libre ne transmet ni moment ni effort tranchant ($M=0$, $V=0$). Une glissière interdit la rotation et ne reprend aucune force verticale ($w'=0$, $V=0$). Pour chaque appui, deux conditions : une sur $\{w,w'\}$, une sur $\{w'',w'''\}$.

> [!tip] La poutre ne se casse pas (p. 33-35)
> Si la charge change de zone (force ponctuelle, appui, changement de section), il y a une équation de flèche par zone. Mais la poutre reste **d'un seul tenant** : la flèche $w$ et la pente $w'$ sont continues aux jonctions. Ces deux égalités fournissent les constantes manquantes.

> [!tip] Superposition : la poutre est linéaire (p. 42-44)
> $EI\,w''''=-q$ est linéaire en $q$. La flèche due à plusieurs charges est la **somme** des flèches dues à chaque charge seule. On remplace une intégration longue par la lecture d'un tableau ("10 fois plus rapide", p. 51), à condition de soigner signes et conventions.

> [!tip] La poutre va là où la charge la pousse (p. 27)
> Vers le bas si la charge est vers le bas. Si ton $w$ est positif avec $y$ vers le haut et une charge vers le bas, il y a une erreur de signe. C'est le test final de tout calcul de flèche.

> [!tip] Après la dernière charge, la poutre est droite et raide (p. 51, Complément)
> Là où $M=0$ ($w''=0$), la poutre reste **rectiligne** : elle ne se courbe plus, elle suit la pente et la flèche acquises au dernier point chargé. Utile pour les cantilevers et les débords.

## Définitions & formules

### Hypothèses d'Euler-Bernoulli (S8a, p. 5-6)
- Mêmes hypothèses que pour la flexion pure (sections planes restant planes et perpendiculaires à l'axe neutre, voir [[09_Flexion_Pure_Moment_Quadratique]]).
- Charge selon $y$, moment de flexion selon $z$ ; déformation élastique linéaire (Hooke).
- **Petites pentes** : $(dw/dx)^2\ll1$ (grand rayon de courbure).
- Section **symétrique** par rapport à l'axe $y$ : la poutre fléchit dans la direction de $y$, pas de flèche selon $z$.
- La **flèche** (*beam deflection*) $w(x)$ est le déplacement en $y$ de l'axe neutre ; à chaque point : une translation $w$ **et** une rotation $\theta$.
- Une **force axiale** change les contraintes mais, dans ce modèle simplifié, **pas la flèche** (série 8a.4, p. 26).

### Courbure, pente et flèche (S8a, p. 7-9)
Rayon de courbure local $\rho$, longueur d'arc $ds=\rho\,d\theta$ :
$$\kappa=\frac1\rho=\frac{d\theta}{ds},\qquad \tan\theta=\frac{dw}{dx}$$
Pour une petite flèche ($w\ll1$) : $ds\approx dx$, $\tan\theta\approx\theta$, donc
$$\boxed{\theta(x)=w'(x)=\frac{dw}{dx}},\qquad \kappa=\frac1\rho\approx\frac{d\theta}{dx}=\frac{d^2w}{dx^2}$$
- $\theta$ est l'angle entre la poutre déformée et la poutre **sans charge** (pas l'angle par rapport au sol), positif antihoraire avec $y$ vers le haut.
- Formule exacte (p. 9, non utilisée) : $\kappa=\dfrac{w''}{[1+(w')^2]^{3/2}}$. (Complément, calculé) l'erreur sur la courbure en prenant $w''$ vaut 0.4 % pour une pente de 0.05, 1.5 % pour 0.1, 6 % pour 0.2, 14 % pour 0.3.

### Relation moment-flèche (S8a, p. 8, 10)
D'après la flexion pure $\kappa=M_z/(EI_{z,y_0})$ ($\varepsilon_x=-y/\rho$, $\sigma_x=-M_zy/I_z$, $\sigma=E\varepsilon$). Avec $y$ vers le haut et $M>0$ si la fibre du bas est tendue (poutre concave vers le haut), la courbure est positive :
$$\boxed{w''(x)=\frac{d^2w}{dx^2}=\frac{M_z(x)}{E\,I_{z,y_0}}}$$
- $M_z$ [N m] : moment de flexion **interne** ; $E$ [Pa] : module de Young ; $I_{z,y_0}$ [m⁴] : moment quadratique de la section par rapport à l'axe neutre. Contrôle dimensionnel : $\mathrm{N\,m}/(\mathrm{Pa\,m^4})=\mathrm{m^{-1}}$ ✓.
- $EI$ est la **rigidité en flexion** (*flexural rigidity*). Poutre plus rigide, donc moins de courbure à $M$ donné.
- Signe : $M>0$ donne $w''>0$ (concave vers le haut). Si tu inverses la convention de $M$ ou de $y$, tu inverses le signe de $w$.

### Chaîne charge, effort tranchant, moment, pente, flèche (S8a, p. 11-12)
Conventions du cours : $q>0$ **vers le bas**, $w>0$ vers le haut.
$$V'=-q,\quad M'=V,\quad M''=-q\qquad\text{puis}\qquad w'=\theta,\quad w''=\frac{M}{EI},\quad w'''=\frac{V}{EI},\quad w''''=-\frac{q}{EI}$$
Dans le sens de l'intégration :
$$V=-\!\int q\,dx,\quad M=\int V\,dx,\quad w'=\theta=\frac1{EI}\int M\,dx,\quad w=\int w'\,dx$$
Dans l'autre sens (**vice versa**, p. 13) : à partir de $w(x)$ on **dérive** pour retrouver $\theta$, $M=EIw''$, $V=EIw'''$, $q=-EIw''''$, donc les charges ponctuelles (sauts de $V$) et les moments ponctuels (sauts de $M$). Les réactions s'obtiennent en prenant $V$ et $M$ aux bouts (série 8a.3).
$$w(x)=-\frac1{EI}\iiiint q(x)\,dx^4\quad\Rightarrow\quad 4\text{ constantes d'intégration}$$
Exemple $q$ constant : $w=-\dfrac{q\,x^4}{24EI}+A\dfrac{x^3}6+B\dfrac{x^2}2+Cx+D$ avec la convention du cours ($EIw''''=-q$). La slide p. 14 écrit $+\dfrac{qx^4}{24}$ sans le $1/EI$ ni le signe : elle est écrite à $EI$ et au sens de $q$ près. Si on part de $M(x)$, il ne reste que **2** constantes.

### Constantes d'intégration : d'où viennent les équations (S8a, p. 14-16)
Deux sources : (i) les **conditions aux bords** ($w$, $w'$, $M\propto w''$, $V\propto w'''$ aux appuis et extrémités) ; (ii) la **continuité** de $w$ et $w'$ entre les zones.
- Pivot ou appui simple : seule la flèche ($=0$) est connue, pas la pente.
- Encastrement : la flèche **et** la pente ($=0$) sont connues.
- "Angle = 0" signifie : même pente que la poutre sans charge, pas la pente par rapport au sol (p. 16, poutre inclinée : l'encastrement impose $w=w'=0$ avec $x$ le long de la poutre).
- Avec une seule zone et $M$ connu : 2 constantes, 2 conditions. Avec $n$ zones et $M$ connu dans chacune : $2n$ constantes, $2$ conditions aux bords $+\,2(n-1)$ conditions de continuité.

### Tableau des conditions aux limites (S8a, p. 15-24)
$w''=M/EI$ et $w'''=V/EI$ : une condition sur $M$ ou $V$ est une condition sur $w''$ ou $w'''$. Un bout avec une charge ponctuelle $F$ (vers le bas) ou un moment $M_0$ (antihoraire) : $V(\text{bout})=F$ et $M(\text{bout})=M_0$ côté poutre, au lieu de zéro (règle des sauts plus bas).

| Appui / extrémité | $w$ | $w'$ | $w''$ ($M$) | $w'''$ ($V$) |
|---|---|---|---|---|
| Encastrement (*fixed support*) | $0$ | $0$ | inconnu ($M_A$) | inconnu ($R_A$) |
| Pivot, rotule, appui simple (*pin, hinge, roller*) à une extrémité | $0$ | inconnu | $0$ | inconnu |
| Glissière (*slider*, guidage vertical) | inconnu | $0$ | inconnu | $0$ |
| Extrémité libre (*free end*), sans charge | inconnu | inconnu | $0$ | $0$ |
| Extrémité libre avec $F$ vers le bas et $M_0$ antihoraire | inconnu | inconnu | $M_0/EI$ | $F/EI$ |
| Appui intermédiaire (pivot) | $0$ (chaque zone) | continue | continue | saute de la réaction |

```
 encastrement      pivot (x=0 ou L)     glissière           libre
 w=0, w'=0         w=0, w''=0           w'=0, w'''=0        w''=0, w'''=0
 ||=======         ^=======             ||=======           =======
```
Slides : p. 19 (encastrement $w=w'=0$ ; pivot/rotule $w=w''=0$ ; appui roulant $w=w''=0$), p. 20 (glissière $w'=w'''=0$ ; collier fixe ; libre $w''=w'''=0$).

**Exemples de la slide p. 24** (deux conditions par appui) :
- Poutre sur deux appuis simples, moment $M_0$ à $x=a$ : en $x=0$ et $x=L$, $w=0$ et $w''=0$ ($M=0$), $w'$ inconnue. Le moment **ponctuel** $M_0$ introduit un saut de $w''$ en $x=a$ : il y a deux zones (8 constantes = 4 conditions aux bords + 4 de raccord).
- Glissière en $A$ ($x=0$), appui simple $B$ en $x=L$, débord chargé jusqu'à $C$ : en $x=0$, $w$ inconnu, $w'=0$, $w''$ inconnu ; en $x=L$, $w=0$, $w'$ et $w''$ inconnus.

### Conditions de raccord et saut aux charges ponctuelles (S8a, p. 33-35)
Pour tout point $x_0$ intérieur :
$$\lim_{x\to x_0^+}w=\lim_{x\to x_0^-}w=w(x_0),\qquad \lim_{x\to x_0^+}w'=\lim_{x\to x_0^-}w'=w'(x_0)$$
La **flèche est continue** et **l'angle de la flèche est continu** (pas de coude).
- Si $M(x)$ est déjà calculé zone par zone par la statique (réactions incluses), la continuité de $M$ et $V$ est automatique ; il reste $w$ et $w'$. Une équation de flèche par zone : $w_1,w_2,w_3$ pour $M_1,M_2,M_3$.
- Si on part de la charge $q$ avec $w''''=-q/EI$ : on doit aussi imposer les sauts. Pour une force $F$ vers le bas et un moment $M_0$ antihoraire appliqués en $x_0$ (vérifié par script) :
$$[w]=0,\quad[w']=0,\quad [w'']=-\frac{M_0}{EI},\quad [w''']=-\frac{F}{EI}$$
(le saut $[\cdot]$ = valeur à droite moins valeur à gauche ; correspond à $V^+=V^--F$, $M^+=M^--M_0$.)

### Poutre de section ou de matériau non constant (S8a, p. 38-41)
Le moment $M(x)$ ne dépend que de la statique. La **courbure** dépend de $EI$ **zone par zone** :
$$w''(x)=\frac{M(x)}{E_i\,I_{z,i}}\quad\text{dans la zone }i$$
- Chaque zone : $I_i$ de sa section (carré de côté $a$ : $I=a^4/12$), $E_i$ de son matériau. On raccorde $w$ et $w'$ aux changements de zone en plus des zones de charge.
- Ne pas confondre : si **dans une même section** il y a deux matériaux (poutre composite, voir [[10_Charges_Axiales_Poutres_Composites]]), on utilise la rigidité composite $\langle EI\rangle$ : $w''=M/\langle EI\rangle$. Si **deux tronçons** ont des $E$ différents, on utilise $E_i$ de chaque tronçon (réponse A du clicker p. 40-41).

### Superposition (S8a, p. 42-47)
Pour une poutre élastique **linéaire**, $w''''=-q/EI$ est linéaire :
$$q_{tot}=q_1+q_2+\dots\ \Rightarrow\ w_{tot}(x)=w_1(x)+w_2(x)+\dots$$
Méthode : (1) découper la charge en cas simples du tableau, **avec les mêmes appuis** que la poutre réelle ; (2) lire (ou calculer) la flèche de chaque cas ; (3) additionner **pondérée** par l'intensité de chaque charge (une charge réelle $2F$ vaut deux fois le cas $F$).
- Pour une poutre chargée plus d'une fois, la somme d'une charge **répartie** et d'une charge **ponctuelle** est un cas typique (p. 44 : cantilever avec $q$ sur $0..a$ plus $P$).
- Les tableaux de Gere et Goodno (p. 45, annexes G ou H, édition-dépendantes) donnent $v$ ($=w$ pour nous), $v'$, $\delta_B$ et $\theta_B$. **Attention** : dans ces tableaux $y$ est **vers le haut** et $\delta_B=-v(L)$ (positive vers le bas), $\theta_B=-v'(L)$ (positive horaire). Ici on utilise directement $w$ (négatif si la poutre descend).

**Changement de variable (p. 46).** Le tableau ne donne souvent que la zone $0\le x\le a$ (p. 46 : "(0 ≤ x ≤ a)" encadré). Pour la zone $a<x<L$ (la slide écrit "$a>x>L$" : c'est une coquille, il faut lire $a<x<L$) : pour les cas **symétriques** (poutre sur deux appuis, **pas encastrée**) on échange les rôles des appuis :
$$a\to b,\qquad b\to a,\qquad x\to L-x$$
La forme de $w$ pour $a\le x\le L$ est celle de la zone $0\le x\le b$ appliquée à $L-x$. Exemple p. 46 (force $P$ à $a$, $b=L-a$) :
$$w=-\frac{Pb\,x}{6LEI}\left(L^2-b^2-x^2\right)\ (0\le x\le a)\ \Rightarrow\ w=-\frac{Pa\,(L-x)}{6LEI}\left(L^2-a^2-(L-x)^2\right)=-\frac{Pa(L-x)}{6LEI}\left(2Lx-a^2-x^2\right)\ (a\le x\le L)$$
(Complément) **Règle du miroir** $x\to L-x$ : la flèche $w(x)\to w(L-x)$, les pentes changent de signe, une force $F$ ou une charge $q$ ne change pas de sens, un **moment antihoraire devient horaire** ($M_0\to-M_0$). La slide p. 26 de la série le signale pour $M_0$ de la table (cas 8).

### Partie droite rectiligne après la dernière charge (S8a, p. 25-26, 44-47 ; Complément)
Si $M=0$ pour $x\ge a$ ($w''=0$), la poutre est une droite : $w(x)=w(a)+w'(a)(x-a)$. C'est ainsi que le tableau donne la zone $x\ge a$ du cantilever : pente constante $w'(a)$. Aucune nouvelle intégration n'est nécessaire.

### Forme matricielle $[w_L,\theta_L]=f(F_L,M_L)$ (S8a, p. 48-52)
Poutre encastrée en $x=0$, force $F_L$ (vers le **haut**, d'après la figure p. 48) et moment $M_L$ (antihoraire) en $x=L$. Moment interne $M(x)=M_L+F_L(L-x)$, puis deux intégrations avec $w(0)=w'(0)=0$ :
$$\theta(x)=\frac1{EI}\left[M_Lx+F_L\left(Lx-\frac{x^2}2\right)\right],\qquad w(x)=\frac1{EI}\left[\frac{M_Lx^2}2+F_L\left(\frac{Lx^2}2-\frac{x^3}6\right)\right]$$
$$\theta_L=\frac{M_LL}{EI}+\frac{F_LL^2}{2EI},\qquad w_L=\frac{M_LL^2}{2EI}+\frac{F_LL^3}{3EI}$$
(Par la **superposition** directe, p. 51 : on lit "force en bout" et "moment en bout" dans le tableau, en remplaçant $P$ par $F_L$ et $M$ par $M_L$ : 10 fois plus rapide. Attention : $P$ du tableau est vers le **bas**, $F_L$ ici vers le **haut**, donc $P=-F_L$ et la flèche devient positive.)

Variables sans dimension $\tilde w_L=\dfrac{w_L}{L}$, $\tilde F_L=\dfrac{F_LL^2}{EI}$, $\tilde M_L=\dfrac{M_LL}{EI}$ :
$$\boxed{\begin{bmatrix}\tilde w_L\\\theta_L\end{bmatrix}=\begin{bmatrix}\tfrac13&\tfrac12\\[2pt]\tfrac12&1\end{bmatrix}\begin{bmatrix}\tilde F_L\\\tilde M_L\end{bmatrix}}\qquad\text{(matrice de souplesse)}$$
$$\boxed{\begin{bmatrix}\tilde F_L\\\tilde M_L\end{bmatrix}=\begin{bmatrix}12&-6\\-6&4\end{bmatrix}\begin{bmatrix}\tilde w_L\\\theta_L\end{bmatrix}}\qquad\text{(matrice de raideur, inverse)}$$
Contrôle : le produit des deux matrices vaut l'identité ($\det=\tfrac13-\tfrac14=\tfrac1{12}$). Sous forme dimensionnée : $F_L=\dfrac{12EI}{L^3}w_L-\dfrac{6EI}{L^2}\theta_L$, $M_L=-\dfrac{6EI}{L^2}w_L+\dfrac{4EI}{L}\theta_L$.
La slide annonce (rouge, p. 52) que cette représentation est réutilisée pour les **guidages flexibles** ([[12_Lames_Flexibles_Raideurs]], semaine 9a selon la slide).
(Complément, vérifié) Cas particuliers de cette matrice : bout **guidé** ($\theta_L=0$) : $F_L=12EIw_L/L^3$ ; bout **sans moment** ($M_L=0$) : $\theta_L=\tfrac{3w_L}{2L}$ et $F_L=3EIw_L/L^3$ ; raideur de flexion du bout libre $F_L/w_L=3EI/L^3$ ($\theta$ libre).

### Tableau vérifié des flèches usuelles (S8a, p. 44-47, 55 ; S8a série p. 6, 26 ; Complément sauf indication)
Convention du tableau (**vérifiée symboliquement** : équation $w''''=-q/EI$, conditions aux bords, continuité de $w,w'$, sauts en $F$ et $M_0$) : $x$ vers la droite depuis l'extrémité de gauche ($x=0$), $w>0$ vers le **haut**, charges $F$, $q$ **vers le bas**, moment $M_0$ **antihoraire**, $EI$ constant, $b=L-a$. Les valeurs négatives signifient que la poutre descend. Colonne "Source" : slide (p.) ou "(Complément)" si la ligne n'est pas visible dans les slides ou la série.

**Poutre encastrée en $x=0$, libre en $x=L$ (cantilever)**

| # | Charge | $w(x)$ | Flèche notable | Pente notable | Source |
|---|---|---|---|---|---|
| E1 | Force $F$ au bout | $-\dfrac{Fx^2(3L-x)}{6EI}$ | $w(L)=-\dfrac{FL^3}{3EI}$ | $w'(L)=-\dfrac{FL^2}{2EI}$ ; $w'=-\dfrac{Fx(2L-x)}{2EI}$ | p. 25-27, 47 |
| E2 | Force $F$ en $x=a$ | $x\le a$ : $-\dfrac{Fx^2(3a-x)}{6EI}$ ; $x\ge a$ : $-\dfrac{Fa^2(3x-a)}{6EI}$ | $w(a)=-\dfrac{Fa^3}{3EI}$ ; $w(L)=-\dfrac{Fa^2(3L-a)}{6EI}$ | $x\ge a$ : $w'=-\dfrac{Fa^2}{2EI}$ (constante) | p. 44-47 |
| E3 | Moment $M_0$ antihoraire au bout | $\dfrac{M_0x^2}{2EI}$ | $w(L)=\dfrac{M_0L^2}{2EI}$ (monte) | $w'(L)=\dfrac{M_0L}{EI}$ | p. 51 |
| E4 | Moment $M_0$ antihoraire en $x=a$ | $x\le a$ : $\dfrac{M_0x^2}{2EI}$ ; $x\ge a$ : $\dfrac{M_0a(2x-a)}{2EI}$ | $w(a)=\dfrac{M_0a^2}{2EI}$ ; $w(L)=\dfrac{M_0a(2L-a)}{2EI}$ | $x\ge a$ : $w'=\dfrac{M_0a}{EI}$ | (Complément) |
| E5 | $q$ uniforme sur $0..L$ | $-\dfrac{qx^2(6L^2-4Lx+x^2)}{24EI}$ | $w(L)=-\dfrac{qL^4}{8EI}$ | $w'(L)=-\dfrac{qL^3}{6EI}$ ; $w'=-\dfrac{qx(3L^2-3Lx+x^2)}{6EI}$ | p. 45, 47 |
| E6 | $q$ uniforme sur $0..a$ | $x\le a$ : $-\dfrac{qx^2(6a^2-4ax+x^2)}{24EI}$ ; $x\ge a$ : $-\dfrac{qa^3(4x-a)}{24EI}$ | $w(a)=-\dfrac{qa^4}{8EI}$ ; $w(L)=-\dfrac{qa^3(4L-a)}{24EI}$ | $x\ge a$ : $w'=-\dfrac{qa^3}{6EI}$ | p. 45 (cas 2), 55 |
| E7 | $q$ uniforme sur $a..L$ | $x\le a$ : $-\dfrac{q(L-a)x^2(3L+3a-2x)}{12EI}$ ; $x\ge a$ : $-\dfrac{q\,(x^4-4Lx^3+6L^2x^2-4a^3x+a^4)}{24EI}$ | $w(L)=-\dfrac{q(3L^4-4a^3L+a^4)}{24EI}$ | $w'(L)=-\dfrac{q(L^3-a^3)}{6EI}$ | (Complément) |
| E8 | Triangle $q=q_0(1-x/L)$ (max à l'encastrement) | $-\dfrac{q_0x^2(10L^3-10L^2x+5Lx^2-x^3)}{120LEI}$ | $w(L)=-\dfrac{q_0L^4}{30EI}$ | $w'(L)=-\dfrac{q_0L^3}{24EI}$ | p. 47 |
| E9 | Triangle $q=q_0x/L$ (max au bout libre) | $-\dfrac{q_0x^2(20L^3-10L^2x+x^3)}{120LEI}$ | $w(L)=-\dfrac{11q_0L^4}{120EI}$ | $w'(L)=-\dfrac{q_0L^3}{8EI}$ | p. 47 |

Contrôles : E8 + E9 = charge uniforme $q_0$ : $\tfrac1{30}+\tfrac{11}{120}=\tfrac18$ ✓. E7 avec $a=0$ redonne E5.

**Poutre sur deux appuis simples (pivot en $x=0$, appui roulant en $x=L$)**

| # | Charge | $w(x)$ | Flèche notable | Pente notable | Source |
|---|---|---|---|---|---|
| A1 | Force $F$ au milieu | $0\le x\le\tfrac L2$ : $-\dfrac{Fx(3L^2-4x^2)}{48EI}$ ; symétrique ensuite | $w(\tfrac L2)=-\dfrac{FL^3}{48EI}$ (= max) | $w'(0)=-\dfrac{FL^2}{16EI}$, $w'(L)=+\dfrac{FL^2}{16EI}$ | S8a p. 26 (cas 4) |
| A2 | Force $F$ en $x=a$ | $x\le a$ : $-\dfrac{Fb\,x(L^2-b^2-x^2)}{6LEI}$ ; $x\ge a$ : $-\dfrac{Fa(L-x)(2Lx-a^2-x^2)}{6LEI}$ | $w(a)=-\dfrac{Fa^2b^2}{3LEI}$ ; max pour $a\ge b$ en $x_1=\sqrt{\tfrac{L^2-b^2}{3}}$ : $w_{max}=-\dfrac{Fb(L^2-b^2)^{3/2}}{9\sqrt3\,LEI}$ ; $w(\tfrac L2)=-\dfrac{Fb(3L^2-4b^2)}{48EI}$ ($a\ge\tfrac L2$) | $w'(0)=-\dfrac{Fab(L+b)}{6LEI}$, $w'(L)=+\dfrac{Fab(L+a)}{6LEI}$ | p. 46 (cas 5) |
| A3 | Deux forces $F$ à $x=a$ et $x=L-a$ | $x\le a$ : $-\dfrac{Fx(3aL-3a^2-x^2)}{6EI}$ ; $a\le x\le L-a$ : $-\dfrac{Fa(3Lx-3x^2-a^2)}{6EI}$ | $w(\tfrac L2)=-\dfrac{Fa(3L^2-4a^2)}{24EI}$ ; $w(a)=-\dfrac{Fa^2(3L-4a)}{6EI}$ | $w'(0)=-\dfrac{Fa(L-a)}{2EI}$, $w'(L)=+$ même valeur ; $w'=0$ au milieu (moment constant entre les forces) | (Complément) |
| A4 | $q$ uniforme sur $0..L$ | $-\dfrac{qx(L^3-2Lx^2+x^3)}{24EI}$ | $w(\tfrac L2)=-\dfrac{5qL^4}{384EI}$ | $w'(0)=-\dfrac{qL^3}{24EI}$, $w'(L)=+\dfrac{qL^3}{24EI}$ | (Complément) |
| A5 | $q$ uniforme sur $0..a$ | $x\le a$ : $-\dfrac{qx(a^4-4a^3L+4a^2L^2+2a^2x^2-4aLx^2+Lx^3)}{24LEI}$ ; $x\ge a$ : $-\dfrac{qa^2(L-x)(4Lx-2x^2-a^2)}{24LEI}$ | $w(a)=-\dfrac{qa^3(L-a)(4L-3a)}{24LEI}$ ; si $a=\tfrac L2$ : $-\dfrac{5qL^4}{768EI}$ | $w'(0)=-\dfrac{qa^2(2L-a)^2}{24LEI}$, $w'(L)=+\dfrac{qa^2(2L^2-a^2)}{24LEI}$ | p. 45 (cas 3) |
| A6 | Moment $M_0$ antihoraire en $x=L$ | $-\dfrac{M_0x(L^2-x^2)}{6LEI}$ | $w(\tfrac L2)=-\dfrac{M_0L^2}{16EI}$ ; min en $x=L/\sqrt3$ : $-\dfrac{M_0L^2}{9\sqrt3\,EI}$ | $w'(0)=-\dfrac{M_0L}{6EI}$, $w'(L)=+\dfrac{M_0L}{3EI}$ | (Complément) |
| A7 | Moment $M_0$ antihoraire en $x=0$ | $\dfrac{M_0x(L-x)(2L-x)}{6LEI}$ | $w(\tfrac L2)=+\dfrac{M_0L^2}{16EI}$ | $w'(0)=+\dfrac{M_0L}{3EI}$, $w'(L)=-\dfrac{M_0L}{6EI}$ | (Complément) |
| A8 | Deux moments égaux : horaire $M_0$ en $x=0$, antihoraire $M_0$ en $x=L$ ($M=M_0$ constant) | $-\dfrac{M_0x(L-x)}{2EI}$ | $w(\tfrac L2)=-\dfrac{M_0L^2}{8EI}$ | $w'(0)=-\dfrac{M_0L}{2EI}$, $w'(L)=+\dfrac{M_0L}{2EI}$ | (Complément), cf. 2025 Q2d |
| A9 | Moment $M_0$ antihoraire au milieu | $0\le x\le\tfrac L2$ : $-\dfrac{M_0x(L^2-4x^2)}{24LEI}$ ; $\tfrac L2\le x\le L$ : $+\dfrac{M_0(L-x)(L^2-4(L-x)^2)}{24LEI}$ | $w(\tfrac L2)=0$ | $w'(0)=w'(L)=-\dfrac{M_0L}{24EI}$ ; $w'(\tfrac L2)=+\dfrac{M_0L}{12EI}$ | S8a p. 26 (cas 8) |
| A10 | Moment $M_0$ antihoraire en $x=a$ | $x\le a$ : $-\dfrac{M_0x(L^2-3b^2-x^2)}{6LEI}$ ; $x\ge a$ : $+\dfrac{M_0(L-x)(L^2-3a^2-(L-x)^2)}{6LEI}$ | $w(a)=-\dfrac{M_0ab(2a-L)}{3LEI}$ | $w'(0)=-\dfrac{M_0(L^2-3b^2)}{6LEI}$, $w'(L)=\dfrac{M_0(3a^2-L^2)}{6LEI}$, $w'(a)=\dfrac{M_0(L^2-3ab)}{3LEI}$ | (Complément) |
| A11 | Triangle $q=q_0x/L$ | $-\dfrac{q_0x(7L^4-10L^2x^2+3x^4)}{360LEI}$ | $w(\tfrac L2)=-\dfrac{5q_0L^4}{768EI}$ ; max en $x=0.5193L$ : $-0.00652\,\dfrac{q_0L^4}{EI}$ | $w'(0)=-\dfrac{7q_0L^3}{360EI}$, $w'(L)=+\dfrac{q_0L^3}{45EI}$ | S8a p. 28-31 |

Contrôles : A10 avec $a=L$ redonne A6 ; A10 avec $a=L/2$ redonne A9 ; A2 avec $a=L/2$ redonne A1 ; A5 avec $a=L$ redonne A4.
Triangle inverse ($q=q_0(1-x/L)$) : miroir de A11 ($x\to L-x$). Pour A11, le maximum n'est pas au milieu : $x\approx0.5193L$ (le milieu est à 0.2 % du max).

**(Complément) Débord, vérifié** : poutre sur deux appuis ($x=0$ et $x=L$), force $F$ vers le bas à la distance $c$ après l'appui $x=L$ ; $X=x-L$ :
$$0\le x\le L:\ w=\frac{Fc\,x(L^2-x^2)}{6LEI}\ (\text{monte}),\qquad 0\le X\le c:\ w=-\frac{FX(2cL+3cX-X^2)}{6EI}$$
$$w_C=-\frac{Fc^2(L+c)}{3EI},\qquad \theta_B=-\frac{FcL}{3EI}\ (\text{le travée monte, le débord descend})$$

**Rapports utiles (vérifiés).** Même charge totale $qL$ : appliquée en bout d'un cantilever, la flèche est $\tfrac83$ de celle de $q$ répartie ($w_{q}/w_{F}=\tfrac38$) ; sur deux appuis, $w_q/w_F=\tfrac58$ (A4 contre A1). Pour la **même force** : cantilever en bout contre appuis simples au milieu = rapport **16**. Pour le **même $q$ réparti** : rapport $\tfrac{48}5=9.6$. (Complément) Encastrement des deux côtés, force au milieu : $w(\tfrac L2)=-\tfrac{FL^3}{192EI}$, 4 fois plus rigide que sur appuis simples.

## Méthodes

> [!abstract] 1. Flèche par double intégration, une seule zone (série 8a.1, p. 25-31)
> 1. Dessiner le corps libre, trouver les **réactions** par la statique, choisir $x$ et $y$ (vers le haut).
> 2. Couper : $M(x)$ (méthode des sections) ou intégrer $V=-\int q\,dx$ puis $M=\int V\,dx$ avec $M=0$ aux bouts libres ou pivots.
> 3. Intégrer $w'=\frac1{EI}\int M\,dx+C_1$, puis $w=\int w'\,dx+C_2$.
> 4. Les 2 conditions aux bords (voir le tableau) fixent $C_1$, $C_2$.
> 5. Vérifier : la poutre va dans le sens de la charge (p. 27), $w=0$ aux appuis, pente nulle à l'encastrement, ordre de grandeur avec le tableau.
> **Variante** (p. 30) : partir de $w'(x)-w'(0)=\frac1{EI}\int_0^xM\,du$, puis $w(x)-w(0)=\int_0^xw'$, et déterminer $w'(0)$ plus tard avec la condition en $L$.

> [!abstract] 2. Poutre à plusieurs zones : continuité (p. 32-37, séries 8a.2, 8a.5)
> 1. Découper en zones (nouvelle zone à chaque charge ponctuelle, début ou fin de charge répartie, appui, changement de section ou de matériau).
> 2. $M_i(x)$ dans chaque zone depuis la statique (réactions d'abord).
> 3. Intégrer chaque zone : $EIw_i'=\int M_i+\alpha_i$, $EIw_i=\int\!\!\int M_i+\alpha_ix+\beta_i$ : $2n$ constantes.
> 4. Équations : conditions aux bords + $w_i=w_{i+1}$ + $w'_i=w'_{i+1}$ à chaque jonction.
> 5. Astuce ("par étapes", série p. 24) : calculer d'abord $w'$ en partant de $w'(0)$ **inconnue**, raccorder les $w'$, puis $w$ ; **une seule constante** $w'(0)$ reste, déterminée par $w(L)=0$ (série 8a.2 et 8a.5).
> 6. Contrôle : chaque $w_i$ doit s'annuler aux appuis et $w$ doit être continue.

> [!abstract] 3. Flèche par superposition (série 8a.1, 8a.2, p. 42-56, examen 2022 Q2b)
> 1. Décomposer la charge en cas du tableau (forces, $q$ sur une partie, moments), **avec les mêmes appuis**.
> 2. Pour chaque cas : formule de $w(x)$ (ou valeur au point demandé) en vérifiant le sens de $y$ et du moment dans le tableau.
> 3. Additionner. Charge répartie par morceaux : $q_1$ sur $0..L_1$ et $q_2$ plus loin = $(q_1-q_2)$ sur $0..L_1$ **plus** $q_2$ sur toute la poutre (p. 54).
> 4. Pour un point hors de la zone donnée du tableau : changement de variable $a\leftrightarrow b$, $x\to L-x$ (appuis simples), ou utiliser la droite $w(a)+w'(a)(x-a)$ (cantilever).
> 5. Si une force inconnue (réaction d'un appui en trop) intervient : l'inconnue entre comme charge dans un des cas, on l'obtient par la **condition de compatibilité** ($w=0$ à l'appui) ; voir méthode 8.

> [!abstract] 4. Poutre articulée (rotule) et poutre en deux parties (p. 56)
> Isoler chaque partie. La rotule transmet une **force** sans moment. Statique de la partie "simple" : on trouve la force de liaison. Appliquer cette force (au sens opposé) à la partie encastrée, puis superposition. Flèche à la rotule : $\delta_B=\frac{qb^4}{8EI}+\frac{Fb^3}{3EI}$ (flèche d'une charge répartie plus flèche d'une force ponctuelle).

> [!abstract] 5. Retrouver charges, réactions et diagramme à partir de $w(x)$ (série 8a.3, p. 13)
> 1. Dériver deux fois : $M=EI\,w''$ (par zone) ; trois fois : $V=EIw'''$.
> 2. $q=-EIw''''$ : $q$ constant dans une zone si $w$ y est un polynôme de degré 4.
> 3. Les sauts de $V$ aux points de discontinuité donnent les **forces ponctuelles** (réactions : $V^+-V^-=-F$) ; les sauts de $M$ donnent les **moments ponctuels** ($M^+-M^-=-M_0$ antihoraire). Aux bouts : réaction verticale $=\pm V$, moment $=\pm M$ (coupe juste à l'intérieur, équilibre).
> 4. Vérifier : somme des forces et des moments $=0$.

> [!abstract] 6. Poutre à section variable ou à matériaux différents (p. 38-41)
> 1. $M(x)$ par la statique (une seule expression si pas de charge nouvelle).
> 2. $w''=M/(E_iI_i)$ par zone, $I_i$ de la section de la zone (carré $a^4/12$, rectangle $bh^3/12$).
> 3. Intégrer chaque zone, imposer $w$ et $w'$ aux bords et la continuité à la jonction (exemple p. 38-39).

> [!abstract] 7. Forme matricielle pour un cantilever sous $F_L$ et $M_L$ (p. 48-52)
> Utiliser $w_L=\frac{F_LL^3}{3EI}+\frac{M_LL^2}{2EI}$, $\theta_L=\frac{F_LL^2}{2EI}+\frac{M_LL}{EI}$ (la superposition de E1 et E3). Pour imposer $w_L$ et $\theta_L$ et chercher les efforts : matrice de raideur $\begin{bmatrix}12&-6\\-6&4\end{bmatrix}$. Base des guidages flexibles ([[12_Lames_Flexibles_Raideurs]]).

> [!abstract] 8. Poutre avec un appui en trop (hyperstatique, examens 2022 Q2b et 2025 Q2d)
> 1. Compter inconnues et équations de statique ; $\text{degré}=\text{inconnues}-\text{équations}$ (ici 1).
> 2. Choisir la réaction redondante $R$ ; retirer l'appui : poutre isostatique (cas 1 du tableau pour les charges données).
> 3. Appliquer $R$ comme charge dans un second cas du tableau (cas 2, avec **le sens réel de la force**, vers le haut ou vers le bas).
> 4. $w(x)=w_1(x)+w_2(x)$ ; condition de compatibilité en l'appui : $w_1(x_R)+w_2(x_R)=0$. Résoudre pour $R$, puis écrire $w$ final en fonction de $x,f,L,\langle EI\rangle$ seulement (consigne des examens).
> 5. Contrôle : $w(x_R)=0$, et la pente raisonnable.

> [!abstract] 9. Flèche avec force axiale : contraintes et flèche (série 8a.4)
> La force axiale ne change que les **contraintes** ($\sigma=N/A\pm Md/2I$) ; $w$ ne dépend que des charges transversales (hypothèse du cours). Chercher le point de contrainte max : section où $\lvert M\rvert$ est max et côté où $N$ et $M$ s'ajoutent.

> [!abstract] 10. Quelle méthode choisir ? (p. 57)
> Charge $\to$ flèche $\to$ forces internes, ou charge $\to$ forces internes $\to$ flèche. Si on te donne les charges et qu'on demande $M(x)$, $V(x)$ : (1) trouver $w$ par superposition puis **dériver** pour $M$ et $V$, ou (2) méthode des sections, ou (3) méthode différentielle ($\int q$). "Ça dépend" de ce qu'on demande, de la complexité et du risque d'erreur. Pour un seul point (par exemple la flèche au bout), le tableau est le plus rapide ; pour $w(x)$ partout avec plusieurs zones, l'intégration par étapes.

## Exemples

> [!example] Poutre encastrée, force au bout (p. 25-27)
> Longueur $L$, force $F$ vers le bas en $x=L$ (masse négligée). Section à $x$, partie droite : $M(x)=F(x-L)$ (négatif : fibres du haut tendues).
> $$EIw'=\frac{Fx^2}2-FLx+A,\qquad EIw=\frac{Fx^3}6-\frac{FLx^2}2+Ax+B$$
> $w'(0)=0\Rightarrow A=0$, $w(0)=0\Rightarrow B=0$ :
> $$\boxed{w(x)=\frac{F}{6EI}\left(x^3-3Lx^2\right)=-\frac{Fx^2(3L-x)}{6EI}}$$
> **Test du sens (p. 27)** : avec $y$ **vers le bas** (repère de gauche) la flèche s'écrit $-\frac F{6EI}(x^3-3Lx^2)$ et croît positivement ; avec $y$ **vers le haut** elle s'écrit $+\frac F{6EI}(x^3-3Lx^2)$ et est négative. Même physique : la poutre descend. $w(L)=-FL^3/(3EI)$.

> [!example] Poutre sur deux appuis, charge triangulaire $q(x)=kx$ (p. 28-31)
> $q$ croît de 0 en $A$ à $kL$ en $B$. Réactions : $R_A=kL^2/6$, $R_B=kL^2/3$. $M(x)=\dfrac{kL^2}6x-\dfrac{kx^3}6$.
> $$EIw'=-k\frac{x^4}{24}+kL^2\frac{x^2}{12}+A,\qquad EIw=-k\frac{x^5}{120}+kL^2\frac{x^3}{36}+Ax+B$$
> $w(0)=0\Rightarrow B=0$ ; $w(L)=0\Rightarrow A=-\dfrac{7kL^4}{360}$.
> $$\boxed{w(x)=\frac1{EI}\left(-k\frac{x^5}{120}+kL^2\frac{x^3}{36}-\frac{7kL^4}{360}x\right)}$$
> Angles aux appuis (p. 31) : $w'(0)=-\dfrac{7kL^4}{360EI}$, $w'(L)=+\dfrac{8kL^4}{360EI}=\dfrac{kL^4}{45EI}$. Max de flèche en $x=0.5193L$ ($w'=0$). C'est A11 avec $q_0=kL$.
> Méthode alternative (p. 30) : intégrer de 0 à $x$ avec $w'(0)$ inconnue, puis déterminer $w'(0)$ par $w(L)=0$ ; même résultat.

> [!example] Poutre à deux zones, $w_0$ puis $2w_0$ (p. 32-37)
> Appuis $A$ (pivot) et $B$ (appui roulant), $L$ puis $L$ : $q=w_0$ sur $0..L$ et $2w_0$ sur $L..2L$. Statique : $R_A=\tfrac54w_0L$, $R_B=\tfrac74w_0L$.
> Moments (p. 36) : $M_1=\tfrac54w_0Lx-\tfrac12w_0x^2$ ($0<x<L$), $M_2=\tfrac94w_0Lx-\tfrac12w_0L^2-w_0x^2$ ($L<x<2L$).
> 4 constantes $\alpha,\beta,\gamma,\delta$ ; 4 équations : $w_1(0)=0$, $w_2(2L)=0$, $w_1(L)=w_2(L)$, $w_1'(L)=w_2'(L)$. Solution :
> $$\beta=0,\quad\alpha=-\frac{23}{48}w_0L^3,\quad\gamma=-\frac5{16}w_0L^3,\quad\delta=-\frac{w_0L^4}{24}$$
> $$EIw_1=-\frac{23w_0L^3}{48}x+\frac{5w_0L}{24}x^3-\frac{w_0}{24}x^4,\qquad EIw_2=-\frac{w_0L^4}{24}-\frac{5w_0L^3}{16}x-\frac{w_0L^2}4x^2+\frac{3w_0L}8x^3-\frac{w_0}{12}x^4$$
> Contrôles : $w(L)=-\tfrac5{16}\tfrac{w_0L^4}{EI}$ ; pentes $w'(0)=-\tfrac{23}{48}\tfrac{w_0L^3}{EI}$ et $w'(2L)=+\tfrac{25}{48}\tfrac{w_0L^3}{EI}$ ; flèche max dans la zone 2 en $x\approx1.028L$ : $-0.3128\,\tfrac{w_0L^4}{EI}$ (sur la slide : unités ft, mêmes expressions).

> [!example] Exemple de la slide p. 34-35 : trois zones (calculé)
> $A$ appui roulant en $x=0$, $B$ appui en $x=2d$, $C$ extrémité libre en $x=2d+e$ ; charge $p$ sur $0..d$ et force $Q$ en $C$. Zones 1 ($0<x<d$), 2 ($d<x<2d$), 3 ($2d<x<2d+e$) ; 6 constantes : 2 conditions aux bords ($w_1(0)=0$, $w_2(2d)=0$) plus 4 de continuité ($w_1=w_2$, $w_1'=w_2'$ en $d$ ; $w_2=w_3$, $w_2'=w_3'$ en $2d$). Réactions : $R_A=\tfrac34pd-\tfrac{Qe}{2d}$, $R_B=Q+\tfrac{Qe}{2d}+\tfrac14pd$. Résultats : $\theta_B=\dfrac{d\,(7pd^2-32Qe)}{48EI}$, $w_C=\dfrac{e\,(7pd^3-32Qde-16Qe^2)}{48EI}$.

> [!example] Poutre de section variable, moment $M_0$ au bout (p. 38-39)
> Encastrée, $0<x<2L/3$ de section carrée $2t\times2t$ ($I_1=\tfrac43t^4$), puis $2L/3<x<L$ de côté $t$ ($I_2=\tfrac1{12}t^4$) ; $E$ constant ; $M_z(x)=M_0$ sur toute la poutre.
> $$w''=\frac{M_0}{EI_1}=\frac{3M_0}{4Et^4}\ (\text{zone 1}),\qquad w''=\frac{M_0}{EI_2}=\frac{12M_0}{Et^4}\ (\text{zone 2})$$
> 4 constantes : $w_1(0)=w_1'(0)=0$ et continuité de $w,w'$ en $2L/3$.
> $$w_1=\frac{3M_0x^2}{8Et^4},\qquad w_2=\frac{M_0\,(5L^2-15Lx+12x^2)}{2Et^4}$$
> Bout : $w(L)=\dfrac{M_0L^2}{Et^4}$, $w'(L)=\dfrac{9M_0L}{2Et^4}$. Comparaison : tout en section épaisse $\tfrac{3M_0L^2}{8Et^4}$, tout en section mince $\tfrac{6M_0L^2}{Et^4}$. La partie mince, 16 fois moins rigide, domine.

> [!example] Cantilever sous $F_L$ et $M_L$ (p. 48-52)
> Voir la section **Forme matricielle**. Vérification par superposition : E1 donne $\frac{F_LL^3}{3EI}$ et $\frac{F_LL^2}{2EI}$, E3 donne $\frac{M_LL^2}{2EI}$ et $\frac{M_LL}{EI}$ : ce sont les colonnes de la matrice de souplesse.

> [!example] Flèche au bout avec deux niveaux de $q$ (p. 53-55)
> Cantilever de longueur $L_2$, charge $q_1$ sur $0..L_1$ puis $q_2$ jusqu'au bout. Décomposition : $(q_1-q_2)$ sur $0..L_1$ **plus** $q_2$ sur $0..L_2$.
> $$\delta_B=\frac{(q_1-q_2)L_1^3(4L_2-L_1)}{24EI}+\frac{q_2L_2^4}{8EI}$$
> (flèche du bout, vers le bas : $w_B=-\delta_B$ avec $y$ vers le haut). Pente : $\theta_B=-\dfrac{(q_1-q_2)L_1^3+q_2L_2^3}{6EI}$ (Complément, vérifié). Contrôle : $q_1=q_2$ redonne $q_2L_2^4/8EI$ ; $L_1=L_2$ redonne $q_1L_2^4/8EI$.

> [!example] Exemple "en apparence plus complexe" (p. 56, 9.20 Gere & Goodno)
> $A$ appui roulant, $B$ rotule, $C$ encastré. $AB$ de longueur $a$ porte $P$ à $2a/3$ de $A$ ; $BC$ de longueur $b$ porte $q$. Flèche en $B$ ?
> $AB$ est isostatique : $\sum M_A$ donne $R_B=\dfrac{2P}3$ (la force transmise à $BC$, vers le bas). $BC$ est un cantilever (encastré en $C$) chargé par $q$ et la force $F=\dfrac{2P}3$ en $B$ :
> $$\delta_B=\frac{qb^4}{8EI}+\frac{Fb^3}{3EI}=\frac{qb^4}{8EI}+\frac{2Pb^3}{9EI}$$
> (Complément, vérifié) $w(B)=-\delta_B$ ; flèche sous $P$ : $w_P=\tfrac23w_B-\dfrac{4Pa^3}{243EI}$, soit $-\dfrac{4Pb^3}{27EI}-\dfrac{qb^4}{12EI}-\dfrac{4Pa^3}{243EI}$ (rotation rigide de $AB$ autour de $A$ plus flèche locale d'une poutre sur appuis simples).  La rotule libère la rotation : $BC$ et $AB$ n'ont pas la même pente en $B$ (seule la flèche est continue).

> [!example] Conditions aux limites, exemple glissière (p. 21-24)
> Poutre $A$ en glissière à $x=0$, force $P$ à $L/3$, charge $q=P/L$ de $L/2$ à $L$, appui simple $B$ en $x=L$. Aux bords : en $x=0$ : $w'=0$, $w$ inconnu ; en $x=L$ : $w=0$, $w'$ inconnu. (Complément, par intégration) $w(0)=-\dfrac{3565\,PL^3}{10368\,EI}$, $w'(L)=\dfrac{79PL^2}{144EI}$, $M(0)=\dfrac{19PL}{24}$, $V(L)=-\dfrac{3P}{2}$.
> Autre cas (p. 24 droite) : glissière en $A$, appui simple $B$ en $x=L$, débord $L/2$ chargé par $q$ jusqu'en $C$ (libre). Comme $V(0)=0$, $M$ est constant sur $AB$ : $M=-\tfrac{qL^2}8$ ; $w=-\dfrac{qL^2}{16EI}(x^2-L^2)$ sur $AB$, d'où $w(0)=\dfrac{qL^4}{16EI}$, $w'(L)=-\dfrac{qL^3}{8EI}$, $w(C)=-\dfrac{9qL^4}{128EI}$ (calculés).

> [!example] Série 8a.1 : cantilever, $q=22.5$ N/m et $F=25$ N (p. 1-7 de la série)
> $L=8$ m, $q$ sur toute la poutre, $F$ à $x=5$ m. Données : $I_{z,y_0}=3.35$ m⁴ (non utilisée numériquement : les résultats sont en $1/EI$).
> **(a)** $R_A=F+qL=25+22.5\cdot8=205$ N ; $M_A=F\cdot5+qL\cdot\tfrac L2=125+720=845$ N m (réaction antihoraire).
> **(b)** $V_1=205-22.5x$ ($x<5$), $V_2=180-22.5x$ ($5<x<8$). Saut de $-25$ N en $x=5$ : $V(5^-)=92.5$, $V(5^+)=67.5$.
> **(c)** $M_1=-845+205x-11.25x^2$, $M_2=-720+180x-11.25x^2$ ; $M(5)=-101.25$ N m ; $M(8)=0$ ✓.
> **(d)** Par intégration (avec $w'(0)=w(0)=0$ et continuité de $w'$ en 5) :
> $$EIw_1=\frac{-5070x^2+410x^3-11.25x^4}{12},\qquad EIw_2=\frac{6250-3750x-4320x^2+360x^3-11.25x^4}{12}$$
> Superposition (tableau cas 1 et cas 5, E5 plus E2) : $w=-\dfrac{qx^2}{24EI}(6L^2-4Lx+x^2)-\dfrac{Fx^2}{6EI}(3a-x)$ pour $x\le a=5$ ; et $-\dfrac{Fa^2}{6EI}(3x-a)$ à la place du second terme pour $x\ge a$ ; **même résultat** que l'intégration.
> Numérique : $EI\,w(5)=-6877.6$, $EI\,w(8)=-13499.2$ N m³ ($=-\tfrac{qL^4}8-\tfrac{Fa^2(3L-a)}6=-11520-1979.2$), $EI\,w'(8)=-2232.5$ N m².

> [!example] Série 8a.2 : deux méthodes (p. 8-11 de la série)
> $L=12$ m, $F$ vers le bas à $L/3$ et moment horaire $180$ kN m à $2L/3$ (donnée : $M_1=25x$ ; $M_2=-35x+240$ ; $M_3=-35x+420$, en kN m ; $R_A=25$ kN, $R_B=35$ kN). Diagramme $M$ : $100$ kN m en $C$, $-40$ en $D$, $140$ juste à droite de $D$.
> **Option 1 (intégration par étapes)** : 6 constantes, $w_1(0)=0$, $w_3(L)=0$ et 4 raccords. Avec $w'(0)$ inconnue, on trouve $w'(0)=-\dfrac{880}{3EI}$ (kN m²). Résultat ($x$ en m, résultats en kN m³/$EI$) :
> $$w_1=\frac{25x^3}{6}-\frac{880x}{3},\ w_2=-\frac{35x^3}6+120x^2-\frac{2320x}3+640,\ w_3=-\frac{35x^3}6+210x^2-\frac{6640x}3+6400$$
> Valeurs : $w(4)=-\tfrac{2720}3$, $w(8)=-\tfrac{2560}3$, $w'(12)=+\tfrac{920}3$ ; flèche max en $x=5.17$ m : $-956.8$.
> **Option 2 (superposition)** : $F=60$ kN et moment horaire $180$ kN m (donné "$M=-180$" avec antihoraire positif). Tableau "force en $x=L/3$" (A2 avec $a=4$, $b=8$) : $-\dfrac{20x}{3EI}(80-x^2)$ pour $x\le4$, et $-\dfrac{10}{3EI}(-192+304x-36x^2-x^3)$ pour $x\ge4$. Tableau "moment en $x=2L/3$" (A10, $a=8$, $b=4$ ; moment horaire donc signe inversé) : $+\dfrac{5x}{2EI}(96-x^2)$ pour $x\le8$, et $-\dfrac5{2EI}(-2304+480x-36x^2+x^3)$ pour $x\ge8$. La somme redonne exactement les trois polynômes ci-dessus.

> [!example] Série 8a.3 : on connaît $w$, on cherche les efforts (p. 12-17 de la série)
> $2L=2$ m, $EI$ constant. $0<x<L$ : $EIw=-\tfrac1{24}q_0x^4+\tfrac3{32}q_0Lx^3-\tfrac5{96}q_0L^2x^2$ ; $L<x<2L$ : même polynôme $+\tfrac1{24}q_0(x-L)^4+\tfrac1{12}q_0L(x-L)^3$.
> **(a)** $M=EIw''$ : $M_1=-\tfrac12q_0x^2+\tfrac9{16}q_0Lx-\tfrac5{48}q_0L^2$ ($x<L$) ; $M_2=\tfrac1{48}q_0L(3x-5L)$ ($x\ge L$). $M(L)=-\tfrac{q_0L^2}{24}$ (continu).
> **(b)** $V=EIw'''$ : $V_1=-q_0x+\tfrac9{16}q_0L$ ; $V_2=\tfrac1{16}q_0L$ constant. Charge $q_0$ sur $0<x<L$, rien sur $L<x<2L$ : dans $w_2$ le terme $+\tfrac1{24}q_0(x-L)^4$ annule le terme en $x^4$ de $w_1$ ($w''''=0$).
> **(c)** Réactions : $R_A=V(0)=\tfrac9{16}q_0L$ (vers le haut) ; saut de $V$ en $x=L$ : de $-\tfrac7{16}q_0L$ à $+\tfrac1{16}q_0L$, soit $R_C=+\tfrac12q_0L$ vers le haut (pivot au milieu) ; $R_B$ en $x=2L$ : $V(2L)=\tfrac1{16}q_0L$ donne $R_B=-\tfrac1{16}q_0L$ (vers le bas). $\sum F=\tfrac9{16}+\tfrac12-\tfrac1{16}-1=0$ ✓. Moments aux bouts : $M_A=\tfrac5{48}q_0L^2$ (antihoraire), $M_B=\tfrac{q_0L^2}{48}$ (antihoraire) ; équilibre des moments en $A$ ✓.
> **(d)** Poutre **encastrée en $A$ et $B$** ($w=w'=0$ aux deux bouts), **appui simple en $C$** (milieu). Contrôle sur les données : $w(0)=w'(0)=w(L)=w(2L)=w'(2L)=0$ ; $w'(L)=\tfrac{q_0L^3}{96EI}$ des deux côtés.

> [!example] Série 8a.4 : force axiale et flexion (p. 18-26 de la série)
> $AB$, $L=4$ m, sur pivot en $A$ et appui roulant en $B$. En $C$ ($x=L/2$) : $F_0=30\sqrt2$ N à $45^\circ$ (composantes $F_H=F_V=30$ N) et moment $M_0=20$ N m (horaire). Section $b=10$ cm (largeur) $\times$ $d=20$ cm (hauteur), $A=200$ cm², $E=200$ GPa.
> **(a)** $R_{Ax}=F_H=30$ N (vers la gauche) ; $\sum M_A=0$ : $R_B=\dfrac{F_V\,L/2+M_0}{L}=20$ N, $R_{Ay}=30-20=10$ N.
> **(b)** $V_1=10$ N ($x<2$), $V_2=-20$ N ($x>2$) ; saut en $C$ : $-F_V=-30$ N.
> **(c)** $M_1=10x$, $M_2=80-20x$ ; saut en $C$ : de 20 à 40 N m (moment horaire : $M^+=M^--M_0$ avec $M_0=-20$ antihoraire). $M(0)=M(4)=0$ ✓.
> **(d)** $I_{z,y_0}=\dfrac{bd^3}{12}=6.67\cdot10^{-5}$ m⁴ ; $\sigma_{axial}=\dfrac{F_H}{A}=\dfrac{30}{0.02}=1.5$ kPa (tronçon $AC$ seulement). Fibre extrême à $d/2=0.1$ m. À gauche de $C$ : bas $\sigma=1500+\dfrac{20\cdot0.1}{6.67\cdot10^{-5}}=31.5$ kPa (traction), haut $\lvert1500-30000\rvert=28.5$ kPa (compression). À droite de $C$ : $\dfrac{40\cdot0.1}{6.67\cdot10^{-5}}=60$ kPa, en traction en bas et en compression en haut. **Max : 60 kPa, juste à droite de $C$** (haut et bas).
> **(e)** Flèche : par intégration, $w_1=\dfrac{5x^3-80x}{3EI}$ ($0\le x\le2$), $w_2=-\dfrac{10}{3EI}(x^3-12x^2+38x-24)$ ($2\le x\le4$) ($x$ en m, $EI$ en N m²). $w(2)=-\tfrac{40}{EI}$, $w'(0)=-\tfrac{80}{3EI}$, $w'(4)=\tfrac{100}{3EI}$. Numérique ($EI=200\cdot10^9\cdot6.67\cdot10^{-5}=1.333\cdot10^7$ N m²) : $w(2)=-3.0\ \mu$m ; maximum en $x=2.174$ m, $-3.04\ \mu$m.
> **Superposition** (p. 26) : $w=-\dfrac{Px}{48EI}(3L^2-4x^2)+(\text{moment})$ pour $0\le x\le\tfrac L2$, avec $P=F_V=30$ N et le moment de A9 pris **avec $M_0\to-M_0$** (le moment est horaire, le tableau donne le cas antihoraire). Pour $x\ge\tfrac L2$ : changement de variable $x\to L-x$ (et signe du moment de nouveau inversé).

> [!example] Série 8a.5 : trois zones (p. 27-29 de la série)
> $L=4$ m ; $M_1=32x-10x^2$ ($0<x<2$), $M_2=24-8(x-2)$ ($2<x<3.2$), $M_3=14.4-18(x-3.2)$ ($3.2<x<4$) (N m). Lecture : $q=20$ N/m sur $0..2$, force $F=10$ N en $x=3.2$, $R_A=32$ N, $R_B=18$ N (continuité de $M$ : $24$ et $14.4$ ✓, $M(0)=M(L)=0$ ✓).
> Conditions : $w_1(0)=0$, $w_3(L)=0$ ; raccords $w_1(2)=w_2(2)$, $w_2(3.2)=w_3(3.2)$ et pentes. Résultat ($x$ en m ; $EIw$ en N m³) :
> $$EIw_1=-\tfrac56x^4+\tfrac{16}3x^3-35.12x$$
> $$EIw_2=-\tfrac43x^3+20x^2-61.787x+13.333,\qquad EIw_3=-3x^3+36x^2-112.987x+67.947$$
> $w'(0)=-35.12/EI$, $w'(4)=+31.01/EI$, $w(2)=-40.91/EI$, flèche maximum dans la zone 1 en $x=1.909$ m : $-41.01/EI$. (Les polynômes de la série sont les mêmes, écrits sous forme factorisée : $w_2=-\tfrac4{3EI}(x^3-15x^2+46.34x-10)$.)

> [!example] Examen 2022 Q2b (14 pts) : cantilever + appui, superposition (hyperstatique)
> Énoncé (reconstitué d'après la solution) : poutre encastrée en $A$ ($x=0$), longueur $L$, charge $f$ [N/m] répartie sur toute la longueur (vers le haut sur la figure), appui simple en $B$ à $x=\tfrac{4L}5$ avec réaction inconnue $B_y$ ; $\langle EI_{z,y_0}\rangle$ constant. Calculer $w(x)$ en fonction de $x,f,L,\langle EI\rangle$.
> **Statique** : 4 inconnues ($A_x,A_y,M_A,B_y$), 3 équations : hyperstatique de degré 1.
> **Superposition** : (1) $f$ seule : $w_1=\dfrac{fx^2}{24EI}(6L^2-4Lx+x^2)$ (cas E5, charge vers le haut donc signe $+$) ; (2) $B_y$ seule (vers le bas) à $a=\tfrac{4L}5$ : $w_2=-\dfrac{B_yx^2}{6EI}\left(\tfrac{12L}5-x\right)$ pour $x\le a$ ; $w_2=-\dfrac{8B_yL^2}{75EI}\left(3x-\tfrac{4L}5\right)$ pour $x\ge a$ (cas E2).
> **Compatibilité** $w(\tfrac{4L}5)=0$ : $\dfrac{172fL^4}{1875EI}-\dfrac{64B_yL^3}{375EI}=0$ :
> $$\boxed{B_y=\frac{43\,fL}{80}}$$
> $$w(x)=\begin{cases}\dfrac{fx^2}{24EI}(6L^2-4Lx+x^2)-\dfrac{43fLx^2}{480EI}\left(\tfrac{12L}5-x\right),&0\le x\le\tfrac{4L}5\\[4pt]\dfrac{fx^2}{24EI}(6L^2-4Lx+x^2)-\dfrac{43fL^3}{750EI}\left(3x-\tfrac{4L}5\right),&\tfrac{4L}5<x\le L\end{cases}$$
> Forme factorisée (calculée) pour $x\le\tfrac{4L}5$ : $w=\dfrac{f\,x^2\,(20x-21L)(5x-4L)}{2400\,EI}$.

> [!example] Examen 2025 Q2d : deux moments d'extrémité et appui au milieu (hyperstatique)
> Énoncé (reconstitué d'après la solution) : poutre $AC$ sur appui simple en $A$ et appui roulant en $C$, longueur $L$, appui intermédiaire $B$ au milieu ($x=\tfrac L2$), moment $M_0$ horaire en $A$ et $M_0$ antihoraire en $C$ ; $\langle EI_{z,y_0}\rangle$ constant. Trouver $R_B$ et $w(x)$.
> **Cas 1** (sans l'appui $B$) : moments d'extrémité opposés, A8 : $w_1=-\dfrac{M_0x(L-x)}{2EI}$ ; $w_1(\tfrac L2)=-\dfrac{M_0L^2}{8EI}$.
> **Cas 2** : $R_B$ vers le haut au milieu : A1 avec $F=-R_B$ : $w_2(x)=\dfrac{R_Bx(3L^2-4x^2)}{48EI}$ pour $x\le\tfrac L2$, $w_2(\tfrac L2)=\dfrac{R_BL^3}{48EI}$.
> **Compatibilité** $w(\tfrac L2)=0$ :
> $$-\frac{M_0L^2}{8EI}+\frac{R_BL^3}{48EI}=0\ \Rightarrow\ \boxed{R_B=\frac{6M_0}{L}}$$
> Équilibre : par symétrie $R_A=R_C=-\tfrac{3M_0}L$ (vers le bas) ; $\sum F=0$ ✓. Flèche, $0\le x\le\tfrac L2$ :
> $$w(x)=-\frac{M_0\,x\,(L-2x)^2}{8L\,EI}\quad(\text{symétrique pour }\tfrac L2\le x\le L)$$
> Contrôles : $w(\tfrac L2)=0$, $w'(\tfrac L2)=0$ (par symétrie), $M=EIw''=-M_0\dfrac{3x-L}{L}$ ($M(0)=M_0$, $M(\tfrac L2)=-\tfrac{M_0}{2}$ : le moment change de signe).

## Réflexes QCM

**Proportionnalités** (section constante, flèche maximale ou au point chargé, mêmes appuis)

| Si... | $w$ (force) | $w$ ($q$ réparti) | $\theta$ (force) | Remarque |
|---|---|---|---|---|
| $L\times2$ | $\times8$ ($FL^3$) | $\times16$ ($qL^4$) | $\times4$ ($FL^2$) | si la charge totale $qL$ reste la même : $\times8$ |
| $F$ ou $q$ $\times2$ | $\times2$ | $\times2$ | $\times2$ | linéarité |
| $E\times2$ | $\div2$ | $\div2$ | $\div2$ | $w\propto1/EI$ |
| section rectangulaire, hauteur $h\times2$ ($I\propto bh^3$) | $\div8$ | $\div8$ | $\div8$ | à $b$ fixe |
| section ronde, $d\times2$ ($I\propto d^4$) | $\div16$ | $\div16$ | $\div16$ | |
| cantilever contre appuis simples, **même $F$** et même $L$ | 16 | | | $\tfrac{FL^3/3}{FL^3/48}$ |
| cantilever contre appuis simples, **même $q$** | | 9.6 | | $\tfrac{qL^4/8}{5qL^4/384}$ |
| encastrement aux deux bouts au lieu de deux pivots (même $F$ au milieu) | $\div4$ | | | $\tfrac1{192}$ contre $\tfrac1{48}$ |

- $w''=M/EI$ : une zone sans moment ($M=0$) est **droite** ; une zone à $M$ constant est un **arc de cercle** ($w$ parabolique).
- $w'''=V/EI$ saute là où il y a une force ponctuelle ; $w''$ saute là où il y a un moment ponctuel ; $w$ et $w'$ ne sautent jamais.
- Le $\max\lvert w\rvert$ est là où $w'=0$, c'est-à-dire où $\int M\,dx$ s'annule (aux appuis simples symétriques : au milieu).
- Pour une charge répartie ou ponctuelle donnée, la flèche est **linéaire en la charge** : doubler la charge double la flèche.
- La flèche dépend de $E I_{z,y_0}$ ; la **contrainte** dépend de $I$ seul : changer de matériau ne change pas $\sigma$ à $M$ donné, change $w$.

**Questions clicker du cours**

> [!question] p. 17-18 : Conditions limites en $x=0$ d'une poutre encastrée **inclinée** (repère $x$ le long de la poutre, $y$ perpendiculaire)
> Choix : A. $w(0)=0$ et $w'(0)=0$ ; B. $w(0)=0$ et $w'(0)=\theta$ ; C. $w(0)=0$ et $w'(0)$ inconnue ; D. $w(0)$ inconnue et $w'(0)=\theta$.
> **A.** L'encastrement impose $w=0$ et $w'=0$ : $w'$ se mesure par rapport à la poutre sans charge, donc l'angle d'inclinaison $\theta$ n'entre pas ($x$ est le long de la poutre). Vote : 58 % A, 31 % B.

> [!question] p. 21-23 : Q1 : conditions aux bords en $x=L$
> Poutre : à gauche ($A$, $x=0$) une glissière sur le mur, force $P$ en $L/3$, $q=P/L$ de $L/2$ à $L$, appui simple $B$ en $x=L$. Choix : A. $w(L)=0$ et $w'(L)=0$ ; B. $w(L)$ et $w'(L)$ inconnues ; C. $w(L)=0$, $w'(L)$ inconnue ; D. $w(L)$ inconnue, $w'(L)=0$.
> **C.** Un appui simple fixe la flèche, pas la pente. (90 % C.)

> [!question] p. 22-23 : Q2 : conditions aux bords en $x=0$ (même poutre, glissière en $A$)
> Choix : A. $w(0)=0$ et $w'(0)=0$ ; B. toutes deux inconnues ; C. $w(0)=0$, $w'(0)$ inconnue ; D. $w(0)$ inconnue, $w'(0)=0$.
> **D.** La glissière autorise le déplacement vertical et interdit la rotation. Solution de la slide : $w(0)=$ inconnue, $w'(0)=0$, $w(L)=0$, $w'(L)=$ inconnue.

> [!question] p. 40-41 : Quelle équation est juste pour $w''(x)$ si $E$ est différent pour les deux parties de la poutre ?
> Choix : A. $w''=M/(E_1I)$ sur la partie 1 et $M/(E_2I)$ sur la partie 2 ; B. $w''=M/\langle EI\rangle$ sur toute la poutre ; C. $w''=M/(E_1I)$ sur la partie 1 et $M/(E_1I)+M/(E_2I)$ sur la partie 2.
> **A** (62 % A). Les deux parties sont **côte à côte le long de $x$**, pas superposées dans la section : $\langle EI\rangle$ (B) est pour une section composite, et C additionne des rigidités qui ne se combinent pas ainsi.

Ces slides n'ont pas d'autres clickers dans ce chapitre ; la p. 13 renvoie à la série 8a.3.

**Vrai / faux**
- La flèche et la pente sont continues partout : **vrai**.
- Le moment fléchissant est continu là où une force **ponctuelle** est appliquée, l'effort tranchant non : **vrai** ($M$ continu, $V$ saute de $F$).
- Un moment **ponctuel** fait sauter $M$, donc $w''$ : **vrai** ; $w'$ reste continue.
- Un pivot impose $w'=0$ : **faux** ($w=0$ et $M=0$, la pente est libre).
- Un encastrement impose $w=0$ et $w'=0$ : **vrai**.
- Une glissière impose $w'=0$ et $V=0$ : **vrai**.
- Charge vers le bas et $w>0$ avec $y$ vers le haut : **faux** (erreur de signe).
- La force axiale change la flèche dans ce modèle : **faux** (elle change les contraintes seulement).
- Superposition valable pour une poutre non linéaire, ou en grandes pentes : **faux**.
- En changeant de variable $x\to L-x$ pour la zone $a\le x\le L$, il faut aussi inverser le signe du moment appliqué : **vrai** (un moment antihoraire devient horaire).
- Sur un cantilever, la zone au-delà de la dernière charge est une droite : **vrai** ($M=0$ donc $w''=0$).

**Contrôles rapides**
- $w''=M/EI$ : unité $\mathrm{m^{-1}}$ ✓. $w$ : $FL^3/EI$ et $qL^4/EI$ sont des **longueurs**.
- Dimension : $w'=\theta$ est sans dimension : $FL^2/EI$, $qL^3/EI$, $ML/EI$.
- $w=0$ aux appuis, $w=w'=0$ à l'encastrement.
- Cas limite : $a=0$ ou $a=L$ doit redonner un cas du tableau voisin ; $q_1=q_2$ doit redonner une charge uniforme.
- Contrôle de la somme : superposition = somme de $w$ et de $w'$ **à chaque point**.

## À mettre sur le formulaire

- $\theta=w'$, $\kappa=\dfrac1\rho\approx w''=\dfrac M{EI}$ ($M>0$ concave en haut, $w>0$ vers le haut)
- $V'=-q$, $M'=V$, $w''=\dfrac M{EI}$, $w'''=\dfrac V{EI}$, $w''''=-\dfrac q{EI}$
- Conditions : encastrement $w=w'=0$ ; pivot $w=w''=0$ ; glissière $w'=w'''=0$ ; libre $w''=w'''=0$ ; raccord $w$ et $w'$ continues ; sauts $V^+=V^--F$, $M^+=M^--M_0$
- Constantes : $2$ par zone si $M(x)$ est connu ; $4$ par zone si on part de $q$
- Superposition $w=\sum w_i$ ; miroir $a\leftrightarrow b$, $x\to L-x$ (moment inversé)
- Cantilever : $F$ bout $-\dfrac{FL^3}{3EI}$, $\theta=-\dfrac{FL^2}{2EI}$ ; $q$ : $-\dfrac{qL^4}{8EI}$, $\theta=-\dfrac{qL^3}{6EI}$ ; $M_0$ bout : $\dfrac{M_0L^2}{2EI}$, $\theta=\dfrac{M_0L}{EI}$
- $F$ en $a$ (cantilever) : $w(L)=-\dfrac{Fa^2(3L-a)}{6EI}$ ; $q$ sur $0..a$ : $-\dfrac{qa^3(4L-a)}{24EI}$
- Triangles (cantilever) : max à l'encastrement $-\dfrac{q_0L^4}{30EI}$ ; max au bout $-\dfrac{11q_0L^4}{120EI}$
- Appuis simples : $F$ milieu $-\dfrac{FL^3}{48EI}$, $\theta=\pm\dfrac{FL^2}{16EI}$ ; $q$ : $-\dfrac{5qL^4}{384EI}$, $\theta=\pm\dfrac{qL^3}{24EI}$ ; $F$ en $a$ : $w(a)=-\dfrac{Fa^2b^2}{3LEI}$
- $M_0$ aux deux bouts : $-\dfrac{M_0L^2}{8EI}$ ; $M_0$ à un bout : $\theta=\dfrac{M_0L}3$ (côté du moment), $\dfrac{M_0L}6$ (autre côté)
- Cantilever matriciel : $\begin{bmatrix}\tilde w\\\theta\end{bmatrix}=\begin{bmatrix}1/3&1/2\\1/2&1\end{bmatrix}\begin{bmatrix}\tilde F\\\tilde M\end{bmatrix}$, $\tilde w=w/L$, $\tilde F=FL^2/EI$, $\tilde M=ML/EI$ ; inverse $\begin{bmatrix}12&-6\\-6&4\end{bmatrix}$
- Débord après un appui : $w_C=-\dfrac{Fc^2(L+c)}{3EI}$ (appuis $0$ et $L$, force à $c$ après $L$)

> [!warning] Pièges
> - **Signes du tableau** : Gere & Goodno donnent $v$ avec $y$ **haut** et $\delta_B$ positif **vers le bas**. Ne pas mélanger $w$ et $\delta$.
> - **Moment antihoraire ou horaire** : le tableau a un sens de $M_0$ ; un moment horaire donne le signe opposé (série 8a.2 et 8a.4).
> - **$x\to L-x$** : pour les cas non symétriques ou avec moment, inverser aussi le signe du moment ; pour une poutre encastrée la symétrie n'existe pas (ne pas l'appliquer).
> - **Poutre inclinée ou repère** : $x$ le long de la poutre ; $w'(0)=0$ à l'encastrement ne dépend pas de l'angle.
> - **$EI$ constant ?** Une zone de section différente a son propre $I_i$ ; ne pas utiliser $\langle EI\rangle$ pour deux tronçons.
> - Oublier de **raccorder $w'$ ET $w$** (deux conditions par jonction).
> - Utiliser $V$ ou $M$ d'**une zone** dans une autre : $M(x)$ est propre à chaque zone, réaction comprise.
> - $q>0$ **vers le bas** : $w''''=-q/EI$ (signe moins).
> - Une zone après la dernière charge sur un cantilever est **droite**, pas parabolique.
> - **Sens d'une réaction redondante** : un appui en trop pousse dans le sens qui annule la flèche (vers le bas si la charge pousse vers le haut) ; dessiner ce sens avant de remplacer dans le tableau.
> - Donner le résultat **analytique** (en $F,L,EI$) avant le numérique ; l'examen n'accorde aucun point à un résultat purement numérique.
> - Résultat final : toujours vérifier que **la poutre va dans le sens de la charge** et que $w=0$ aux appuis.
> - Erreurs de source relevées : p. 46 "$a>x>L$" (lire $a<x<L$) ; série 8a.2 p. 10, constante intermédiaire "14080/3" (la valeur correcte est $14720/3$ ; le polynôme final est juste) ; série 8a.4 p. 26, la formule de $w_1$ avec "$-M_0x(\dots)$" suppose $M_0$ antihoraire (pour le moment horaire de l'énoncé, il faut $+\tfrac{M_0x}{24LEI}(L^2-4x^2)$) ; examen 2025 Q2d, la solution écrit "$R_A=R_B$" par symétrie, il faut lire $R_A=R_C$.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 8a.1 | Cantilever, $q$ plus force ponctuelle ($L=8$ m, $a=5$ m) | réactions, $V$, $M$, double intégration en 2 zones, puis superposition (tableaux 1 et 5). $R_A=205$ N, $M_A=845$ N m, $EIw(8)=-13499.2$ | ⭐ |
| 8a.2 | Poutre sur appuis, $F$ et moment, $M(x)$ donné (3 zones) | deux méthodes : intégration par étapes et superposition (A2 plus A10, changement de variable). $EIw'(0)=-880/3$, $EIw(4)=-2720/3$ | normale |
| 8a.3 | Retrouver $q$, $V$, $M$, réactions depuis $w(x)$ | dérivation, sauts de $V$ (réactions), diagramme. $R_A=\tfrac9{16}q_0L$, $R_C=\tfrac12q_0L$, $R_B=-\tfrac1{16}q_0L$ | normale |
| 8a.4 | Poutre avec force à $45^\circ$ et moment | réactions, $V$, $M$, contrainte max (axial plus flexion, 60 kPa), flèche (intégration ou superposition avec changement de variable) | normale |
| 8a.5 | Trois zones, $M$ donné | intégration pas à pas avec continuité, $w'(0)=-35.12/EI$, $EIw(2)=-40.91$ ; long, à faire pour la technique | normale |

Repères : 8a.1 $V(5^-)=92.5$, $V(5^+)=67.5$, $M(5)=-101.25$ ; 8a.2 flèche max $-956.8$ en $x=5.17$ m ; 8a.4 $R_B=20$ N, $R_{Ay}=10$ N, $R_{Ax}=30$ N ; 8a.5 $q=20$ N/m sur $0..2$ m, $F=10$ N en $3.2$ m, $R_A=32$ N, $R_B=18$ N.

## Liens
- [[08_Forces_Internes_Poutres]]
- [[09_Flexion_Pure_Moment_Quadratique]]
- [[10_Charges_Axiales_Poutres_Composites]]
- [[12_Lames_Flexibles_Raideurs]]
- [[13_Poutres_Hyperstatiques]]
- [[14_Energie_De_Deformation_Impact]]
- [[15_Flambage]]
- [[_MICRO-200]]
