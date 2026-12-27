---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [9]
source: ["2026_Semaine9b_poutre_energie_def_afterclass.pdf"]
tags: [energie-de-deformation, flexion, impact, superposition, conservation-de-l-energie]
---
# 14 — Énergie de déformation en flexion et impact

> [!info] Scope
> Semaine 9 (cours du 12.11), deck `2026_Semaine9b_poutre_energie_def_afterclass.pdf`, **pages PDF 1-21**. La suite du deck (p. 22-44) est dans [[15_Flambage]].
> Objectifs du cours (p. 3) : comprendre que l'énergie de déformation (*strain energy*) est **toujours positive** ; la calculer pour une poutre chargée ; trouver la **flèche sous impact** par l'énergie (objectif entouré par le prof).
> Livre : Gere & Goodno, chap. 9.8 et 9.10 (p. 1). Série : aucune. Examens 2022 et 2025 : aucune question sur ce thème.
> Prérequis : [[08_Forces_Internes_Poutres]] ($M_z(x)$), [[09_Flexion_Pure_Moment_Quadratique]] ($\sigma_x$, $I_{z,y_0}$), [[11_Fleche_Des_Poutres]] ($w$ et les tables), [[05_Deformation_Axiale_Thermique_Energie]] ($u_0$, $U=F\delta/2$).
> **Exclu** : théorème de Castigliano (p. 4 : « pas à l'examen ! » ; p. 21).

## Intuition

> [!tip] Une poutre est un ressort
> On appuie : le travail de la force est stocké dans la matière. On relâche : il est rendu. C'est le jouet en caoutchouc de la p. 4 (demi-sphère retournée qui saute quand elle reprend sa forme).

> [!tip] Pourquoi le facteur 1/2
> La charge monte **progressivement** de 0 à $F_0$ pendant que le point descend de 0 à $\delta$. La force moyenne vaut $F_0/2$ : le travail est l'aire du triangle sous la droite $F(\delta)$, donc $\frac12F_0\delta$.

> [!tip] L'énergie se loge là où le moment est grand
> Chaque tranche $dx$ stocke $M_z^2\,dx/(2EI)$. Pas de moment, pas d'énergie. Le signe ne compte pas : courber vers le haut ou vers le bas coûte autant. Console avec une force au bout : la moitié côté encastrement contient $7/8$ de l'énergie.

> [!tip] Un carré, donc pas de superposition
> Deux forces $F$ égales au même point : la force double, la flèche double, donc $U$ est multipliée par **4**, pas par 2.

> [!tip] Impact : la masse dépasse sa position d'équilibre
> Quand la masse passe à $\delta_0$ (là où la poutre porte juste le poids), elle a encore de la vitesse. Elle continue jusqu'à $\delta_{max}$, où toute l'énergie est dans la poutre et où la force dépasse largement le poids. Même lâchée au contact ($h=0$), elle descend à $2\delta_0$, comme l'aiguille d'une balance qui dépasse la bonne valeur avant de se stabiliser.

## Définitions & formules

### Travail des charges = énergie stockée (S9b, p. 4-6)
Sans pertes, le travail $W$ d'une charge externe devient de l'énergie élastique $U$, en $\mathrm{J=N\,m}$.

| Charge ponctuelle | Déplacement associé | Énergie |
|---|---|---|
| Force $F_0$ | $\delta$ : déplacement **du point d'application**, dans le sens de $F_0$ | $U=\tfrac12F_0\,\delta$ |
| Moment $M_0$ | $\theta$ [rad] : rotation de la section où agit $M_0$ | $U=\tfrac12M_0\,\theta$ |

**Flexion pure** (p. 5) : deux couples $M$ opposés aux deux bouts. La poutre devient un arc de cercle, $L=\rho\,\theta$, avec $1/\rho=M/EI$ :
$$\theta=\frac{L}{\rho}=\frac{ML}{EI},\qquad\boxed{U=\frac{M\theta}{2}=\frac{M^2L}{2EI}=\frac{EI\,\theta^2}{2L}}$$
- $\rho$ [m] : rayon de courbure. $\theta$ : angle **total** entre les deux sections d'extrémité (chacune tourne de $\theta/2$).
- Intérêt de l'énergie (p. 4) : relier force et déplacement ($F$-$\delta$, $M$-$\theta$) là où l'équilibre statique ne suffit pas, par exemple pour un impact.

### Densité d'énergie, cisaillement négligé (S9b, p. 7)
$u_0$ [$\mathrm{J/m^3}$] est l'énergie par unité de volume : l'aire **sous** la droite $\sigma$-$\varepsilon$ (l'aire au-dessus, $u_0'$, est l'énergie complémentaire, égale à $u_0$ en linéaire). C'est la même notion que dans [[05_Deformation_Axiale_Thermique_Energie]] :
$$U=\int_Vu_0\,dV,\qquad u_0=\tfrac12\left(\sigma_x\varepsilon_x+\sigma_y\varepsilon_y+\sigma_z\varepsilon_z+\tau_{xy}\gamma_{xy}+\tau_{yz}\gamma_{yz}+\tau_{zx}\gamma_{zx}\right)$$
Dans une poutre de longueur selon $x$, il ne reste que deux termes, et on garde seulement le premier :
$$u_0=\tfrac12\left(\sigma_x\varepsilon_x+\tau_{xy}\gamma_{xy}\right)\approx\tfrac12\,\sigma_x\varepsilon_x$$
**Pourquoi** : l'énergie de cisaillement est plus petite que celle de flexion, d'un facteur de l'ordre de $(\text{épaisseur}/\text{longueur})^2$. (Complément) Console rectangulaire d'épaisseur $t$, force au bout : le rapport vaut $\frac35(1+\nu)(t/L)^2$, soit $0.8\,\%$ pour $L/t=10$ et $\nu=0.3$.

### Énergie de flexion : la formule centrale (S9b, p. 5 et 8)
Hypothèses : élastique linéaire, un seul matériau, poutre élancée (cisaillement négligé), pas d'effort axial. Le titre de la p. 8 dit « flexion pure », mais le prof a écrit « general » à côté : le calcul vaut pour **tout** $M_z(x)$.

On met $\sigma_x=-\dfrac{M_z(x)}{I_{z,y_0}}(y-y_0)$, $\varepsilon_x=-\dfrac{y-y_0}{\rho}$ et $\rho=\dfrac{EI_{z,y_0}}{M_z(x)}$ dans $U=\frac12\int_V\sigma_x\varepsilon_x\,dV$. L'intégrale sur la section redonne $I_{z,y_0}$ :
$$U=\frac12\int_0^L\frac{M_z(x)^2}{E\,I_{z,y_0}^2}\underbrace{\left(\int_A(y-y_0)^2\,dy\,dz\right)}_{I_{z,y_0}}dx$$
$$\boxed{U=\frac12\int_0^L\frac{M_z(x)^2}{EI_{z,y_0}}\,dx=\frac12\int_0^LEI_{z,y_0}\,w''(x)^2\,dx}$$
- $M_z(x)$ [$\mathrm{N\,m}$] : moment **interne**. $E$ [Pa], $I_{z,y_0}$ [$\mathrm{m^4}$]. $w''=M_z/(EI_{z,y_0})$ [1/m] : courbure.
- **$U$ est toujours positive** (p. 3, 5, 8) : on intègre un carré. Elle n'est nulle que si $M_z=0$ partout.
- $M_z$, $E$ ou $I$ change le long de la poutre : découper en tronçons et additionner les énergies **des tronçons** (c'est permis, l'intégrale se découpe).
- (Complément) Poutre composite : remplacer $EI_{z,y_0}$ par $\langle EI_{z,y_0}\rangle$ ([[10_Charges_Axiales_Poutres_Composites]]).

### Deux chemins, le même résultat (S9b, p. 5-9)

| Chemin | Formule | Quand l'utiliser |
|---|---|---|
| Travail des charges | $\frac12F_0\delta$ ou $\frac12M_0\theta$ | une seule charge ponctuelle, $\delta$ ou $\theta$ connu (table) |
| Moment interne | $\displaystyle\int_0^L\frac{M_z^2}{2EI}dx$ | toujours : il suffit de connaître $M_z(x)$ |
| Déformée | $\displaystyle\int_0^L\frac{EI}{2}\,w''^2dx$ | si $w(x)$ est donnée |

(Complément) Travail des charges dans les autres cas : charge répartie $U=\frac12\int_0^Lq\,\lvert w\rvert\,dx$ ; plusieurs charges $U=\frac12\sum F_i\delta_i+\frac12\sum M_j\theta_j$, où $\delta_i$ et $\theta_j$ sont les déplacements **totaux**, dus à toutes les charges ensemble.

**Toujours la même formule** : $U=\dfrac{\text{charge}^2}{2k}=\dfrac{k\cdot\text{déplacement}^2}{2}$, seule la raideur $k$ change.

| Élément | $U$ par la charge | $U$ par le déplacement | Raideur $k$ | Où |
|---|---|---|---|---|
| Ressort | $F^2/2k$ | $kx^2/2$ | $k$ | [[16_Ressorts_Oscillateurs]] |
| Barre en traction | $F^2L/2EA$ | $EA\,\delta^2/2L$ | $EA/L$ | [[05_Deformation_Axiale_Thermique_Energie]] |
| Arbre en torsion | $T^2L/2GI_p$ | $GI_p\phi^2/2L$ | $GI_p/L$ | [[07_Torsion]] |
| Poutre, flexion pure | $M_0^2L/2EI$ | $EI\,\theta^2/2L$ | $EI/L$ | p. 5, 13 |
| Console, force au bout | $F_0^2L^3/6EI$ | $3EI\,\delta^2/2L^3$ | $3EI/L^3$ | p. 6, 13, 21 |
| Deux appuis, force au milieu | $F_0^2L^3/96EI$ | $24EI\,\delta^2/L^3$ | $48EI/L^3$ | p. 17-18 |

### Pas de superposition pour l'énergie (S9b, p. 10-14)
La superposition ne marche que pour ce qui est **proportionnel** aux charges. $U$ contient $M_z^2$ : elle est quadratique. Avec deux charges, $M_z=M_1+M_2$ (les moments, eux, s'additionnent) :
$$\boxed{U_{tot}=\int_0^L\frac{(M_1+M_2)^2}{2EI}\,dx=U_1+U_2+\underbrace{\int_0^L\frac{M_1M_2}{EI}\,dx}_{\text{terme croisé}}}$$

| On peut superposer | On ne peut pas superposer |
|---|---|
| $V$, $M_z$, $\sigma$, $\varepsilon$, $\theta$, $w$, réactions | $U$, $u_0$ |

- Ordre correct : superposer les **moments**, puis élever au carré, puis intégrer.
- (Complément) **Sens du terme croisé** : la charge 1 est déjà en place avec toute sa valeur quand la charge 2 déplace son point d'application. Elle fournit un travail $F_1\times(\text{déplacement dû à la charge 2})$, sans le facteur 1/2.
- (Complément) Ce terme est positif si les deux charges plient la poutre dans le même sens, négatif si elles s'opposent, nul si la charge 2 ne déplace pas le point d'application de la charge 1.
- (Complément) Exception utile : effort axial, flexion et torsion ne se mélangent pas. On additionne $\int\frac{N^2}{2EA}dx+\int\frac{M_z^2}{2EI}dx+\int\frac{T^2}{2GI_p}dx$.

### Impact : hypothèses et déroulement (S9b, p. 15-16)
Une masse $M$ lâchée sans vitesse tombe d'une hauteur $h$ sur la poutre. On cherche la flèche maximale $\delta_{max}$.
```
         [ M ]                                     flèche maximale :
           :  h                                    la masse est arrêtée
  A =======:======= B                 A =__                   __= B
  ^                 o                 ^    `--.__[ M ]__.--'      o
  |<- L/2 ->|<- L/2 ->|                          |  delta_max
```
1. **Toute l'énergie potentielle de la masse passe dans la poutre** : le bloc ne rebondit pas, il « se plaque » à la poutre, et rien n'est perdu (chaleur, bruit).
2. (Implicite sur les slides) Poutre sans masse, comportement élastique linéaire, et à l'instant de $\delta_{max}$ la déformée est celle que donnerait une force **statique** $F_0$ au point d'impact.

La masse descend de $h$, **puis encore de $\delta_{max}$** avec la poutre :
$$E_{pot}=Mg\,(h+\delta_{max})$$
Ce qui se passe dans le temps (graphe de la p. 16) :
```
   w
   0 ----.------------------------------------------------> t
          \
           \              __
 -d0 . . . .\. . . . . ./. .\. . . . . .__. . . . ______   position statique finale
             \         /     \        /   \      /
              \       /       `-.__.-'     `-__-'
-dmax . . . . .`-.__.-'
```
- $\delta_{max}$ : le premier creux, là où la vitesse s'annule. Ensuite la poutre oscille, les pertes amortissent le mouvement, et elle finit à $\delta_0$.
- $\delta_0$ : flèche **statique** due à la masse $M$ (sans impact).
- (Complément) Sans pertes, l'oscillation autour de $\delta_0$ aurait l'amplitude $\delta_{max}-\delta_0$ et la pulsation $\omega=\sqrt{k/M}=\sqrt{g/\delta_0}$ ([[16_Ressorts_Oscillateurs]]). Les vraies pertes rendent la flèche plus petite que le calcul : le résultat est prudent.

### Flèche maximale d'impact (S9b, p. 17-20)
**1. La poutre sous une force $F_0$ au milieu** (deux appuis, p. 17-18). $M_z=\frac{F_0}2x$ jusqu'à $x=\frac L2$, puis $\frac{F_0}2(L-x)$. Par symétrie :
$$U_{F_0}=2\,\frac{F_0^2}{8EI}\int_0^{L/2}x^2dx=\frac{F_0^2}{12EI}\left(\frac L2\right)^3=\frac{F_0^2L^3}{96EI}$$
La table (p. 18) donne la flèche au milieu $\delta=\dfrac{F_0L^3}{48EI}$. On élimine $F_0$ :
$$U_{F_0}=\frac{24EI}{L^3}\,\delta_{max}^2$$
**2. Masse posée très doucement** : $\delta_0=\dfrac{MgL^3}{48EI}$.

**3. Bilan d'énergie** entre le lâcher et $\delta_{max}$ (vitesse nulle aux deux instants) :
$$Mg\,(h+\delta_{max})=\frac{24EI}{L^3}\,\delta_{max}^2$$
**4. Équation du second degré** : on divise par $24EI/L^3$ et on reconnaît $\delta_0$ :
$$\delta_{max}^2-2\delta_0\,\delta_{max}-2h\,\delta_0=0\;\Rightarrow\;\delta_{max}=\delta_0\pm\sqrt{\delta_0^2+2h\delta_0}$$
On garde la racine positive (l'autre serait une flèche vers le haut) :
$$\boxed{\frac{\delta_{max}}{\delta_0}=1+\sqrt{1+\frac{2h}{\delta_0}}}\qquad\text{soit}\quad\delta_{max}=\frac{MgL^3}{48EI}\left(1+\sqrt{1+h\,\frac{96EI}{MgL^3}}\right)$$
**D'où viennent 48, 24 et 96** : ce sont $k$, $\frac k2$ et $2k$ (en $EI/L^3$). $\delta_0=\frac{Mg}{k}$, $U=\frac12k\,\delta^2$, $\frac{2h}{\delta_0}=\frac{2k\,h}{Mg}$. Retenir $k$ suffit.

| Cas limite (p. 19-20) | Résultat | Lecture |
|---|---|---|
| $h=0$ (lâchée au contact) | $\delta_{max}=2\,\delta_0$ | minimum possible : $\delta_{max}\ge2\delta_0$ toujours |
| $h\gg\delta_0$ | $\delta_{max}\approx\sqrt{2h\,\delta_0}$ | on néglige $Mg\,\delta_{max}$ devant $Mgh$ |

(Complément) $\sqrt{2h\delta_0}$ est toujours **trop petit** : $-11\,\%$ à $h/\delta_0=40$, $-7\,\%$ à 100. $\delta_0+\sqrt{2h\delta_0}$ est bien meilleur ($-0.6\,\%$ à 40).

> [!warning] La courbe dessinée p. 20 ne correspond pas à sa formule
> La slide affiche $\delta_{max}/\delta_0=1+\sqrt{1+2h/\delta_0}$, mais la courbe tracée est $2+\sqrt{h/\delta_0}$ (courbe relevée point par point). Les deux ne coïncident qu'à $h/\delta_0=0$ et $4$. À $h/\delta_0=10$, on lit $5.16$ sur le graphe ; la bonne valeur est **5.58**. Calculer, ne pas lire la courbe.

### Force et contrainte maximales (S9b, p. 17 et 19)
La force dans la poutre suit la flèche, $F_0=k\,\delta_{max}$ :
$$\boxed{F_0=Mg\left(1+\sqrt{1+\frac{2h}{\delta_0}}\right)}\;\ge2Mg$$
(Complément) Tout est proportionnel à $F_0$. On définit donc un seul **facteur d'impact** $n$ :
$$n=1+\sqrt{1+\frac{2h}{\delta_0}},\qquad\delta_{max}=n\,\delta_0,\qquad F_0=n\,Mg,\qquad\sigma_{max}=n\,\sigma_0$$
avec $\sigma_0=\dfrac{\lvert M_z\rvert_{max}\,c}{I}$ la contrainte **statique** sous le poids $Mg$ ($c$ : distance de l'axe neutre à la fibre extrême). Le facteur de sécurité est divisé par $n$.

> [!warning] Notations et coquilles du deck
> - $M$ = **masse** (p. 15-20), $M_z$ et $M_0$ = **moments**. $F_0$ = charge statique (p. 6, 12-14), puis force **maximale d'impact** (p. 17-19).
> - $U_0$ (p. 19) = énergie potentielle perdue par la masse, notée $E_{pot}$ ici. Rien à voir avec la densité $u_0$.
> - p. 18 : la table du livre écrit $v$ et $P$ pour nos $w$ et $F_0$.
> - p. 7 : « déjà vu en semaine 4 » ; la densité d'énergie est en **semaine 3**. p. 3 : le titre « Semaine 10a » est une erreur pour 9b.

### Autres poutres : on change seulement $k$ (S9b, p. 19, généralisation) (Complément)
Le bilan $Mg(h+\delta_{max})=\frac12k\,\delta_{max}^2$ ne dépend que de la raideur **au point d'impact**. La formule encadrée reste donc valable avec
$$\delta_0=\frac{Mg}{k}$$

| Poutre et point d'impact | $k=F/\delta$ | $\lvert M_z\rvert_{max}$ sous $F$ |
|---|---|---|
| Deux appuis, milieu (cours) | $48EI/L^3$ | $FL/4$ |
| Deux appuis, à la distance $a$ d'un appui | $3EIL/\left[a^2(L-a)^2\right]$ | $Fa(L-a)/L$ |
| Console, bout libre | $3EI/L^3$ | $FL$ |
| Lame encastrée-guidée, bout guidé ([[12_Lames_Flexibles_Raideurs]]) | $12EI/L^3$ | $FL/2$ |
| Encastrée-appuyée, milieu ([[13_Poutres_Hyperstatiques]]) | $768EI/(7L^3)$ | $3FL/16$ |
| Encastrée aux deux bouts, milieu | $192EI/L^3$ | $FL/8$ |

## Méthodes

> [!abstract] 1. Énergie par le moment interne (p. 8-9, 13-14)
> 1. Réactions, puis $M_z(x)$ avec **toutes** les charges ensemble.
> 2. Un tronçon par expression de $M_z$, ou par valeur de $E$ et $I$. Le signe de $M_z$ ne compte pas : partir du bout le plus simple (console : $x$ depuis le bout libre, $M_z=-F_0x$).
> 3. $U=\sum\int\dfrac{M_z^2}{2EI}\,dx$. Symétrie : deux fois la moitié.
> 4. Contrôles : $U>0$ ; unités $\mathrm{\dfrac{N^2\,m^3}{N\,m^2}=J}$ ; avec une seule force, $U=\frac12F_0\delta$.

> [!abstract] 2. Énergie par le travail des charges (p. 5-6)
> 1. Une seule charge ponctuelle : lire $\delta$ ou $\theta$ **au point d'application** dans la table, puis $\frac12F_0\delta$ ou $\frac12M_0\theta$.
> 2. (Complément) Plusieurs charges : superposer d'abord les déplacements, puis $\frac12\sum F_i\delta_i+\frac12\sum M_j\theta_j$.

> [!abstract] 3. Flèche ou angle à partir de l'énergie (p. 4)
> 1. **Une seule** charge. Calculer $U$ par le moment interne.
> 2. $\delta=2U/F_0$ ou $\theta=2U/M_0$, au point d'application et dans le sens de la charge.
> Exemple : console, $U=F_0^2L^3/6EI$, donc $\delta=F_0L^3/3EI$. Même idée que la méthode 5 de [[05_Deformation_Axiale_Thermique_Energie]].

> [!abstract] 4. Impact : flèche, force, contrainte (p. 15-20)
> 1. Raideur $k$ au point d'impact (table, ou $k=F/\delta$ calculée).
> 2. $\delta_0=Mg/k$ et $\sigma_0=\lvert M_z\rvert_{max}c/I$ sous la charge $Mg$.
> 3. **Écrire le bilan** $Mg(h+\delta_{max})=\frac12k\,\delta_{max}^2$ et résoudre : $n=1+\sqrt{1+2h/\delta_0}$.
> 4. $\delta_{max}=n\delta_0$, $F_0=nMg$, $\sigma_{max}=n\sigma_0$.
> 5. Contrôles : $n\ge2$ ; les deux énergies sont égales ; $\sigma_{max}<\sigma_{yield}$ (sinon le modèle élastique ne vaut plus).

> [!abstract] 5. (Complément) Hauteur de chute admissible
> 1. $n_{adm}=\sigma_{adm}/\sigma_0$ (ou $\delta_{adm}/\delta_0$).
> 2. Inverser $(n-1)^2=1+2h/\delta_0$ :
> $$h_{max}=\frac{\delta_0}{2}\,n_{adm}\,(n_{adm}-2)$$
> 3. Si $n_{adm}<2$ : lâcher la masse au contact ($h=0$) est déjà trop.

> [!abstract] 6. (Complément) Choc à vitesse donnée
> - Chute avec vitesse d'arrivée $v$ : prendre $h=v^2/2g$ dans la formule.
> - Choc **horizontal** : le poids ne travaille pas, $\frac12Mv^2=\frac12k\,\delta_{max}^2$, donc $\delta_{max}=v\sqrt{M/k}$ et $F_0=v\sqrt{kM}$.

## Exemples

> [!example] p. 9 — Deux appuis, charge répartie $q$ : trois calculs, un résultat
> **a) Par le moment** (slide). $R_A=\frac{qL}2$, donc $M_z(x)=\frac q2(Lx-x^2)$ :
> $$U=\frac{q^2}{8EI}\int_0^L(Lx-x^2)^2dx=\frac{q^2}{8EI}\cdot\frac{L^5}{30}=\boxed{\frac{q^2L^5}{240EI}}$$
> **b) Par la déformée** (slide). $w=-\dfrac{qx}{24EI}(L^3-2Lx^2+x^3)$, donc $w''=\dfrac{q}{2EI}(Lx-x^2)=\dfrac{M_z}{EI}$ : même intégrale, même résultat.
> **c) Par le travail de $q$** (Complément). Chaque bout de charge $q\,dx$ descend de $\lvert w(x)\rvert$ :
> $$U=\frac12\int_0^Lq\,\lvert w\rvert\,dx=\frac{q^2}{48EI}\int_0^L(L^3x-2Lx^3+x^4)\,dx=\frac{q^2}{48EI}\cdot\frac{L^5}{5}=\frac{q^2L^5}{240EI}$$
> Piège : $\frac12(qL)\,\delta_{milieu}$ donne $56\,\%$ de trop, car toute la charge ne descend pas de la flèche maximale.

> [!example] p. 12-14 — Console avec une force $F_0$ et un moment $M_0$ au bout
> Encastrée en $x=0$ ; au bout libre $x=L$ : $F_0$ vers le bas et $M_0$ horaire.
> **Chaque charge seule** : $M_{M_0}=-M_0$ et $M_{F_0}=F_0(x-L)$, donc
> $$U_{M_0}=\frac{M_0^2L}{2EI},\qquad U_{F_0}=\frac{F_0^2L^3}{6EI}$$
> **Méthode fausse** : additionner ces deux énergies.
> **Méthode juste** : additionner les moments, $M_z=F_0(x-L)-M_0$, puis intégrer le carré :
> $$U_{total}=\frac1{2EI}\left(\frac{F_0^2L^3}3+M_0^2L+F_0M_0L^2\right)=\boxed{U_{M_0}+U_{F_0}+\frac{F_0M_0L^2}{2EI}}$$
> **Vérification par le travail** (Complément) : $\delta=\frac{F_0L^3}{3EI}+\frac{M_0L^2}{2EI}$ et $\theta=\frac{F_0L^2}{2EI}+\frac{M_0L}{EI}$ (flèches et angles se superposent). $\frac12F_0\delta+\frac12M_0\theta$ redonne exactement $U_{total}$. Le terme croisé vaut $F_0\times\frac{M_0L^2}{2EI}$ : la force multipliée par la flèche due à $M_0$.
> **Ordre de grandeur** : si $M_0=F_0L$, le terme croisé fait $3/7=43\,\%$ de l'énergie totale.
> **Signe** : si $M_0$ est antihoraire, le terme croisé devient négatif. Avec $M_0=F_0L/2$, $U=\frac{F_0^2L^3}{24EI}$, quatre fois moins que la force seule : c'est la lame encastrée-guidée ($k=12EI/L^3$).

> [!example] p. 15-19 — Impact au milieu d'une poutre sur deux appuis
> **Analytique** : $k=\frac{48EI}{L^3}$, $\delta_0=\frac{MgL^3}{48EI}$, bilan $Mg(h+\delta_{max})=\frac{24EI}{L^3}\delta_{max}^2$, d'où $\delta_{max}=\delta_0\left(1+\sqrt{1+\frac{2h}{\delta_0}}\right)$ et $F_0=Mg\left(1+\sqrt{1+\frac{2h}{\delta_0}}\right)$.
> **Application numérique** (Complément, données choisies ; la slide reste littérale) : $E=200$ GPa, section $b\times t=50\times20$ mm², $L=1$ m, $M=16$ kg, $g=10\ \mathrm{m/s^2}$, $h=20$ mm.
> $I=\frac{bt^3}{12}=3.33\cdot10^{-8}\ \mathrm{m^4}$, $k=320$ kN/m, $\delta_0=\frac{160}{320\,000}=0.5$ mm.
> $\sigma_0=\frac{MgL}4\cdot\frac{t/2}{I}=12$ MPa. $\frac h{\delta_0}=40$, donc $n=1+\sqrt{81}=10$.
> $$\delta_{max}=5\ \mathrm{mm},\qquad F_0=1.6\ \mathrm{kN},\qquad\sigma_{max}=120\ \mathrm{MPa}$$
> Contrôle : $Mg(h+\delta_{max})=160\cdot0.025=4$ J et $\frac12k\delta_{max}^2=4$ J.
> Leçon : une chute de 2 cm multiplie la contrainte par 10. Au contact ($h=0$) : 1 mm, 320 N, 24 MPa.

> [!example] (Complément) Même choc, poutre encastrée aux deux bouts
> $k=\frac{192EI}{L^3}$ : 4 fois plus raide. $\delta_0=0.125$ mm, $\sigma_0=\frac{MgL}8\cdot\frac{t/2}I=6$ MPa, $n=1+\sqrt{321}=18.9$.
> $\delta_{max}=2.36$ mm, $F_0=3.03$ kN, $\sigma_{max}=113$ MPa.
> Leçon : raidir divise la flèche par 2, mais **double la force** et ne change presque pas la contrainte.

## Réflexes QCM

> [!question] p. 10-11 — Poutre avec deux charges $F_1$ et $F_2$. Peut-on écrire $U_{tot}=U_{F_1}+U_{F_2}$ ?
> Choix : A. oui, la superposition s'applique ; B. non ; C. oui, mais seulement si la déformation est petite.
> **B : non.** $U$ est l'intégrale du **carré** du moment interne : il manque le terme croisé. C est faux aussi : avec de petites déformations, $M_z$ et $w$ sont linéaires, mais $U$ reste quadratique. (Résultat en classe : B 57 %, A 29 %, C 14 %.)

C'est la seule question clicker de cette partie.

**Charge statique imposée** (force ponctuelle $F$, section $b\times t$) : $U=\dfrac{F^2}{2k}\propto\dfrac{F^2L^3}{E\,b\,t^3}$

| Si... | $\delta$ | $\sigma_{max}$ | $U$ |
|---|---|---|---|
| $F\times2$ | $\times2$ | $\times2$ | $\times4$ |
| $L\times2$ | $\times8$ | $\times2$ | $\times8$ |
| $E\times2$ | $\div2$ | = | $\div2$ |
| $b\times2$ | $\div2$ | $\div2$ | $\div2$ |
| $t\times2$ | $\div8$ | $\div4$ | $\div8$ |

- $q$ imposée : $U\propto q^2L^5/EI$ ($L\times2$ : $\times32$). $M_0$ imposé : $U\propto M_0^2L/EI$.
- Même **force** : la poutre la plus souple stocke le plus ($F^2/2k$). Même **flèche** : la plus raide stocke le plus ($k\delta^2/2$).

**Impact, $h\gg\delta_0$** (Complément) : $\delta_{max}\approx\sqrt{\dfrac{2Mgh}{k}}$, $F_0\approx\sqrt{2Mgh\,k}$, $\sigma_{max}\approx\sqrt{\dfrac{18\,E\,Mgh}{b\,t\,L}}$

| Si... | $\delta_{max}$ | $F_0$ | $\sigma_{max}$ |
|---|---|---|---|
| $h\times2$ ou $M\times2$ | $\times\sqrt2$ | $\times\sqrt2$ | $\times\sqrt2$ |
| $E\times2$ | $\div\sqrt2$ | $\times\sqrt2$ | $\times\sqrt2$ |
| $L\times2$ | $\times2\sqrt2$ | $\div2\sqrt2$ | $\div\sqrt2$ |
| $t\times2$ | $\div2\sqrt2$ | $\times2\sqrt2$ | $\div\sqrt2$ |

- La formule de $\sigma_{max}$ vaut pour une section rectangulaire, deux appuis (milieu), console (bout) ou bi-encastrée (milieu). Seul le **volume** $btL$ compte. Contrairement au cas statique, un matériau plus raide augmente la contrainte et une poutre plus longue la diminue.
- À $h=0$, tout vaut exactement $2\times$ le cas statique : mêmes proportions que le premier tableau.

**Valeurs rondes de $n$** pour contrôler un calcul

| $h/\delta_0$ | 0 | 1.5 | 4 | 7.5 | 12 | 24 | 40 |
|---|---|---|---|---|---|---|---|
| $n=\delta_{max}/\delta_0$ | 2 | 3 | 4 | 5 | 6 | 8 | 10 |

**Vrai / faux**
- Un moment négatif donne une énergie négative : **faux** ($M_z^2$).
- Doubler toutes les charges double $U$ : **faux** ($\times4$).
- Ajouter une charge augmente toujours $U$ : **faux** (terme croisé négatif si elle s'oppose à la première).
- On peut superposer les moments puis calculer $U$ : **vrai**.
- Une masse lâchée au contact ($h=0$) donne la flèche statique : **faux** ($2\delta_0$).
- À $\delta_{max}$, la force dans la poutre égale le poids : **faux** ($F_0\ge2Mg$, la masse est freinée puis repart vers le haut).
- La vitesse de la masse est maximale au contact : **faux** (elle accélère encore jusqu'à $\delta_0$, tant que la poutre pousse moins que le poids).
- Après les oscillations, la poutre se stabilise à $\delta_0$ : **vrai**.
- Une poutre plus raide réduit la flèche d'impact et augmente la force d'impact : **vrai**.
- L'énergie de cisaillement compte pour une poutre élancée : **faux** (rapport en $(t/L)^2$).

## À mettre sur le formulaire

- $U=\frac12F\delta=\frac12M\theta$ ; flexion pure $U=\frac{M^2L}{2EI}=\frac{EI\theta^2}{2L}$, $\theta=\frac{ML}{EI}$
- $U=\frac12\int\frac{M_z^2}{EI}dx=\frac12\int EI\,w''^2dx\ge0$ ; composite : $\langle EI\rangle$
- $u_0=\frac12\sigma_x\varepsilon_x$, $U=\int u_0\,dV$ ; cisaillement négligé, rapport $(t/L)^2$
- Console $F$ : $\frac{F^2L^3}{6EI}$ ; deux appuis $F$ milieu : $\frac{F^2L^3}{96EI}$ ; deux appuis $q$ : $\frac{q^2L^5}{240EI}$
- **Pas** de superposition : $U_{tot}=U_1+U_2+\int\frac{M_1M_2}{EI}dx$
- Une seule charge : $\delta=2U/F$, $\theta=2U/M$
- Impact : $Mg(h+\delta_{max})=\frac12k\delta_{max}^2$, $\delta_0=Mg/k$
- $n=1+\sqrt{1+2h/\delta_0}$ ; $\delta_{max}=n\delta_0$, $F_0=nMg$, $\sigma_{max}=n\sigma_0$
- $h=0$ : $n=2$ ; $h\gg\delta_0$ : $\delta_{max}\approx\sqrt{2h\delta_0}$ ; $h_{max}=\frac{\delta_0}2n(n-2)$
- $k$ : $\frac{3EI}{L^3}$ console, $\frac{48EI}{L^3}$ deux appuis, $\frac{192EI}{L^3}$ bi-encastrée

> [!warning] Pièges
> - Additionner les énergies de deux charges : il manque le terme croisé.
> - Oublier le facteur $\frac12$, ou le carré de $M_z$, ou intégrer sur la moitié sans multiplier par 2.
> - Utiliser la flèche maximale au lieu de la flèche **au point d'application**.
> - $\theta$ en degrés au lieu de radians.
> - Impact : écrire $Mgh$ au lieu de $Mg(h+\delta_{max})$. C'est l'approximation $h\gg\delta_0$, à justifier.
> - Impact : écrire $Mg(h+\delta_{max})=F_0\,\delta_{max}$ sans le $\frac12$ : la force dans la poutre croît de 0 à $F_0$.
> - Croire que $h=0$ donne $\delta_0$.
> - Garder $48EI/L^3$ pour une console ou une poutre encastrée : changer $k$ **et** $\lvert M_z\rvert_{max}$.
> - Mélanger mm et m dans $2h/\delta_0$ : même unité pour $h$ et $\delta_0$.
> - Confondre $M$ (masse) et $M_z$, $M_0$ (moments).

## Exercices de la série

Aucune série ne porte sur ce chapitre : les séries 9a à 9c entraînent l'hyperstatique et le flambage. Quatre problèmes d'entraînement faits pour cette note, réponses vérifiées par calcul :

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| E14.1 (Complément) | Console de longueur $L$, charge $q$ uniforme vers le bas. Calculer $U$ par $M_z$, puis par le travail de $q$. Comparer à la poutre sur deux appuis. | Méthodes 1 et 2. $M_z=-\frac q2(L-x)^2$, $U=\frac{q^2L^5}{40EI}$ : 6 fois plus que sur deux appuis | normale |
| E14.2 (Complément) | Deux appuis, force $F$ au milieu **et** charge $q$ uniforme. Trouver $U_{tot}$ et interpréter le terme croisé. | Superposer les moments. $U_{tot}=\frac{F^2L^3}{96EI}+\frac{q^2L^5}{240EI}+\frac{5FqL^4}{384EI}$ ; terme croisé = $F$ fois la flèche au milieu due à $q$ | normale |
| E14.3 (Complément) | Console en acier, $E=200$ GPa, $b\times t=40\times10$ mm², $L=0.5$ m. Une masse de 2 kg tombe sur le bout libre ($g=10\ \mathrm{m/s^2}$). a) $\delta_0$, $\sigma_0$. b) $\delta_{max}$, $F_0$, $\sigma_{max}$ pour $h=5$ mm. c) $h_{max}$ pour $\sigma_{adm}=150$ MPa. | Méthodes 4 et 5, avec $k=3EI/L^3=16$ kN/m. a) 1.25 mm, 15 MPa. b) $n=4$ : 5 mm, 80 N, 60 MPa. c) $n_{adm}=10$ : $h_{max}=50$ mm | ⭐ |
| E14.4 (Complément) | Même lame, frappée **horizontalement** au bout par une masse de 1.6 kg à 0.5 m/s. $\delta_{max}$, $F_0$, $\sigma_{max}$ ? | Méthode 6, énergie cinétique ($0.2$ J). 5 mm, 80 N, 60 MPa | *optionnel* (choc horizontal absent des slides) |

## Liens

- [[05_Deformation_Axiale_Thermique_Energie]] : même énergie en traction, $F^2L/2EA$, et densité $u_0$
- [[07_Torsion]] : même énergie en torsion, $T^2L/2GI_p$
- [[08_Forces_Internes_Poutres]] : trouver $M_z(x)$
- [[09_Flexion_Pure_Moment_Quadratique]] : $\sigma_x$, $I_{z,y_0}$, $\rho$
- [[11_Fleche_Des_Poutres]] : flèches, tables, superposition (permise pour $w$)
- [[12_Lames_Flexibles_Raideurs]] et [[13_Poutres_Hyperstatiques]] : raideurs $k$ pour l'impact
- [[15_Flambage]] : la méthode de l'énergie (S10a, p. 16-17) part de $\frac12\int EI\,w''^2dx$ et cherche les minima de l'énergie totale
- [[16_Ressorts_Oscillateurs]] : énergie stockée dans un ressort, oscillation de la masse après l'impact
- [[_MICRO-200]]
