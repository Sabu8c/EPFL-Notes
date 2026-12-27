---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-23
updated: 2026-12-23
lectures:
  - 1
source:
  - Semaine1a Rappel- statique -diag_forces2026_afterclass.pdf
  - Solutions CdM1 Serie 1a.pdf
  - Quiz CdM Parties 1_2.pdf
  - Examen DBriand CdM I 2022 Solutions.pdf
  - Examen DBriand CdM I 2023 Solutions.pdf
  - Examen DBriand CdM I 2024 Solutions.pdf
tags:
  - statique
  - diagramme-des-forces
  - liaisons
  - moments
  - equilibre
---
# 01 — Statique et diagrammes des forces

> [!info] Scope
> Rappel de statique : forces, moments, couples, liaisons, diagramme des forces (Free Body Diagram, FBD), systèmes et sous-systèmes, équilibre.
> Semaine 1a (slides p. 1-61), série 1a (1a1 à 1a5). À l'examen : question a) des problèmes 2022 Q1, 2023 Q1 et Q3, 2024 Q1 (« dessiner le diagramme des forces et donner la réaction »).
> Prérequis : vecteurs, produit vectoriel, lois de Newton. Suite : [[02_Contraintes_Deformations_1D]].

**Pourquoi ce chapitre** (p. 2-4) : la mécanique des structures vise (1) la **rigidité** voulue (matériau + géométrie, pour limiter la déformation et assurer la précision) et (2) la **résistance à la défaillance** (contraintes internes sous les seuils critiques avec une marge de sécurité). Cela touche performance, coût, faisabilité, écologie, recyclage, production, design. Pour savoir comment ça se déforme (ou casse), il faut les **forces internes**, donc d'abord la statique.

## Intuition

> [!tip] Découper l'objet
> Un FBD, c'est découper un objet avec des ciseaux, jeter tout le reste (murs, supports, câbles, sol) et **remplacer chaque chose coupée par la force ou le moment qu'elle exerçait**. Rien d'autre.

> [!tip] La règle des liaisons en une phrase
> Le support **empêche un mouvement** → il exerce de quoi l'empêcher : translation bloquée → **force**, rotation bloquée → **moment**. Mouvement libre → rien dans cette direction.

> [!tip] Interne ou externe = choix de la frontière
> Entoure ton système. Ce qui traverse la frontière est externe (on dessine). Ce qui reste dedans s'annule par paires (on ne dessine pas). Pour faire apparaître une force interne, on déplace la frontière pour qu'elle la coupe.

> [!tip] Le sens des inconnues est libre
> Dessine-le au hasard, résous : un résultat négatif signifie « sens opposé à la flèche ». Seule exception : le **frottement**.

## Définitions & formules

### Force (S1, p. 9-12)
Une force est un **vecteur lié à un point**, caractérisé par : point d'application, direction (et sens), norme. Unité : N.

**Sens inconnu** (p. 10-11) : poutre chargée sur deux appuis, la réaction en A est-elle vers le haut ou le bas ? On dessine un sens arbitraire, on résout, on lit le signe.

| Flèche dessinée | Écriture | Si $a>0$ | Si $a<0$ |
|---|---|---|---|
| vers $+x$ | $\vec F = a\,\vec e_x$ | sens $+\vec e_x$ | sens $-\vec e_x$ |
| vers $-x$ | $\vec F = -a\,\vec e_x$ | sens $-\vec e_x$ | sens $+\vec e_x$ |

### Les différents « moments » (S1, p. 13)

| Nom | Unité | Sert à |
|---|---|---|
| Moment d'une force $\vec M_O=\vec{OA}\times\vec F$ | N·m | FBD |
| Moment « pur » = couple externe $\vec M_0$ (ex. : visseuse) | N·m | FBD |
| Moment quadratique (second moment of area) : $I_x=\dfrac{bh^3}{12}$, $I_y=\dfrac{hb^3}{12}$ (rectangle), $I_p=\int_A r^2\,dA$ | m⁴ | flexion, cisaillement, [[07_Torsion]] |
| Moment statique (first moment of area) | m³ | flexion / cisaillement |
| Moment d'inertie de masse (kg·m²), moment cinétique $\vec L_O=\sum \vec r_{O,i}\times\vec p_i$ (kg·m²/s) | | dynamique, **pas dans ce cours** |

### Moment d'une force (S1, p. 14)
$$\vec M_O=\vec{OA}\times\vec F$$
- $A$ : point d'application (**imposé**). $O$ : point de calcul (**choisi par toi**), souvent un axe de rotation mais n'importe quel point convient.
- $\vec M_O$ dépend de $O$, et est perpendiculaire à $\vec F$ et à $\vec{OA}$.
- En 2D : $M_z = x\,F_y - y\,F_x$ avec $(x,y)=\vec{OA}$. Équivalent : $\lvert M\rvert = F\cdot d$, avec $d$ le **bras de levier** (distance perpendiculaire de $O$ à la droite d'action). Signe $+$ = antihoraire.
- Si la droite d'action passe par $O$, le moment est nul.

### Réduction d'un ensemble de forces (S1, p. 15)
Tout ensemble de forces se réduit à une **résultante** et un **moment en $O$** :
$$\vec R=\sum_i \vec F_i \qquad \vec M_O=\sum_i \vec{OA_i}\times\vec F_i$$
$O$ est arbitraire, mais $\vec M_O$ en dépend. On peut parfois choisir $O$ pour que $\vec M_O=0$. (Complément : $\vec M_{O'}=\vec M_O+\vec{O'O}\times\vec R$.)

**Charge répartie** (application, figure de la p. 10) : on la remplace par sa résultante (aire du diagramme) placée au centre de gravité de l'aire : rectangle au milieu, triangle au tiers depuis le côté haut.

### Couple / moment pur (S1, p. 16-17)
Parfois $\vec R=0$ mais l'effet n'est pas nul : volant tenu à deux mains, pédalier, arbre de moteur, tournevis. Deux forces égales et opposées, distantes de $d$, se remplacent par un **couple** $M=F\,d$, sans force associée.
- Des forces réparties variant linéairement de $+F$ à $-F$ sur une section (p. 17) ont $\vec R=0$ : elles équivalent à un moment pur (c'est ce qu'on retrouvera en flexion).
- Le moment d'un couple est le **même en tout point**.

### Équations de la statique (S1, p. 18-19, 52-53)
Hypothèse : **accélération nulle** (2e loi de Newton).
$$\boxed{\sum\vec F_{ext}=0} \qquad \boxed{\sum\vec M_{ext,\ \text{au point }Z}=0}$$
- $Z$ libre (pas forcément un pivot ni un centre de rotation).
- La somme des moments contient les moments de **toutes les forces** calculés en $Z$ **et tous les moments purs**, quel que soit leur point d'application.
- En 2D : $\sum F_x=0$, $\sum F_y=0$, $\sum M_z=0$ → **3 équations par FBD**. En 3D : 6 équations.

Exemple (p. 19), moment pur $\vec M_p$ en $A_3$ et force $\vec F_5$ en $A_5$ :

| Point | $\sum$ moments |
|---|---|
| $A_1$ | $\vec M_p+\vec{A_1A_5}\times\vec F_5$ |
| $A_3$ | $\vec M_p+\vec{A_3A_5}\times\vec F_5$ |
| $A_5$ | $\vec M_p$ (la force passe par le point) |

### Diagramme des forces (S1, p. 20-30)
Le FBD montre **toutes les forces et tous les moments externes sur un objet**, réactions du sol et des murs comprises.
1. Dessiner l'objet **isolé**, son pourtour **sans les supports ni les murs**.
2. Mettre toutes les forces et moments externes : a) charges, b) forces et moments de réaction, c) poids.
3. Nommer (inconnues : $A_x$, $A_y$, $M_A$…).
4. Choisir et **indiquer le système de coordonnées**.

Exemples des slides :
- **Carton poussé** (p. 25) : poussée $\vec W$ à la hauteur $h$, poids $\vec P$ au centre, normale $\vec N$ en un point $Q$ (à une distance $d$ du coin), frottement $\vec F_{fr}$ opposé à $\vec W$. Le point d'application de $\vec N$ n'est pas forcément au centre.
- **Console** (p. 26) : encastrement en A, 1200 N à 2 m, longueur 6 m → $F_{Ax}$, $F_{Ay}$, $M_A$, $F_1$ en B, poids $P$ en G (milieu).
- **Chariot sur un plan** (p. 21-22) : à **ne jamais faire**, tout mélanger sur un seul dessin (internes et externes). FBD correct du chariot seul : $\vec P_1$ vers le bas, $\vec N_C$ et $\vec N_D$ vers le haut.

```
      P1
      v
  [ chariot ]
   ^       ^
   NC      ND
```

**Carré dans une glissière en L** (p. 27-30) : carré de 0.3 m de côté, incliné à 30°, coin A sur la glissière horizontale ($v_A=8$ m/s vers la droite), coin B sur la glissière verticale.
- Sans frottement : $\vec P$ au centre, $\vec F_A$ verticale (⊥ glissière horizontale), $\vec F_B$ horizontale. Dessiner $F_A$ vers le haut et $F_B$ vers la droite est correct ; les dessiner en sens inverse est **aussi correct** (le calcul donne le signe).
- Avec frottement : $\vec F_{Af}$ **vers la gauche** (opposé à $v_A$) et $\vec F_{Bf}$ **vers le haut** (A s'éloigne du coin, AB rigide, donc B descend).

> [!warning] Frottement : sens imposé
> $F_{fr}=\mu N$ avec $\mu>0$ : la relation fixe le signe, donc le frottement doit être dessiné dans son **sens physique**, contre le mouvement (ou le mouvement éventuel).

### Liaisons élastiques (S1, p. 31-32)
Les **forces de liaison** décrivent le contact entre deux solides : un groupe de forces et de moments (selon le point de vue on parle d'articulations ou de contraintes). Les liaisons sont soit **parfaites** (infiniment rigides, bloquent 1 ou plusieurs degrés de liberté), soit **élastiques**.

Une liaison élastique **ne bloque pas** de degré de liberté ; elle résiste proportionnellement au mouvement :
$$F=-kx \quad(\text{ressort en extension, } k\text{ en N/m})\qquad M=-k_\theta\,\theta \quad(\text{ressort en torsion, } k_\theta\text{ en N·m/rad})$$
Exemple (p. 32) : poutre guidée à gauche par des roulettes verticales, ressort dessous, masse $M$ au bout. Le slide dessine $F_{ress}=ky$ vers le haut ($y$ = écrasement) et $Mg$ vers le bas, donc $y=Mg/k$.

> [!warning] Slide p. 32 incomplet
> Le guidage à roulettes verticales bloque aussi la **rotation** : il faut un moment de réaction $M_g$ au bord gauche (la force horizontale est nulle par $\sum F_x=0$). Sans lui, $\sum M=0$ est impossible car ressort et poids ne sont pas alignés. Avec le ressort à l'abscisse $a$ et la masse à $L$ : $M_g=Mg(L-a)$ (antihoraire).

### Liaisons parfaites en 2D et 3D (S1, p. 33-47)

> [!important] Règle générale (2D et 3D, p. 38 et 46)
> Translation empêchée dans une direction → **force** de réaction (opposée au mouvement empêché). Rotation empêchée → **moment** de réaction.

Contact entre deux corps : forces **égales et opposées** (action = réaction, p. 33). L'encastrement donne $F_x$, $F_y$, $M$ sur la poutre, et l'opposé sur le mur.

| Symbole (p. 39) | Bloqué | Libre | Réactions |
|---|---|---|---|
| Pivot (pin, hinge) | $x$, $y$ | rotation | $F_x$, $F_y$ |
| Pivot sur roulettes (roller) | $y$ | $x$, rotation | $F_y$ |
| Encastrement (fixed support) | $x$, $y$, rotation | rien | $F_x$, $F_y$, $M$ |

**Tableau complet 2D** (p. 40-42, Hibbeler) :

| # | Liaison | Inconnues | Réaction |
|---|---|---|---|
| 1 | Câble | 1 | traction **le long du câble**, tire sur la pièce |
| 2 | Bielle sans masse (weightless link) | 1 | le long de l'axe de la bielle (traction ou compression) |
| 3 | Roulette (roller) | 1 | ⊥ à la surface |
| 4 | Galet ou goupille dans une rainure lisse | 1 | ⊥ à la rainure (deux sens) |
| 5 | Appui basculant (rocker) | 1 | ⊥ à la surface |
| 6 | Contact lisse | 1 | ⊥ à la surface |
| 7 | Coulisseau articulé sur tige lisse | 1 | ⊥ à la tige |
| 8 | Pivot lisse | 2 | $F_x$, $F_y$ (ou norme $F$ et angle $\phi$, **pas forcément** l'axe de la pièce) |
| 9 | Coulisseau encastré sur tige lisse | 2 | force ⊥ à la tige + moment |
| 10 | Encastrement | 3 | $F_x$, $F_y$, $M$ |

La série 1a ajoute le **patin / glissière à roulettes** (slider) : force ⊥ à la paroi + moment.

**Photos réelles** (p. 43-45) : câble sur une chape → une force dans la direction du câble ; colonne de bâtiment articulée en tête → 2 composantes (pivot) ; appui à bascule d'un pont → force verticale seule, le pont peut se dilater thermiquement. Sur les modèles de poutres, on note des « relâchements » internes (releases) : axial, tranchant, moment de flexion, moment de torsion (chaque symbole indique ce qui **n'est pas** transmis).

**3D** (p. 46) :

| Liaison | Inconnues |
|---|---|
| Surface lisse | 1 : $F$ normale |
| Rotule (ball and socket) | 3 : $F_x,F_y,F_z$ |
| Palier lisse simple (journal bearing) | 4 : 2 forces et 2 moments ⊥ à l'arbre |
| Charnière simple (hinge) | 5 : 3 forces et 2 moments (rotation libre autour de l'axe) |

### Exemple de support à liaisons parfaites (S1, p. 34)
Deux poutres fixées au mur en A et D, masse au bout. Sur le slide les deux fixations sont des encastrements : en A $F_{Ax},F_{Ay},M_A$ ; en D $F_{Dx},F_{Dy},M_D$.
**Méthode** : traiter **un support à la fois**, sans penser d'abord à l'équilibre du système entier.

> [!warning] Coquille p. 34 (et p. 37)
> Le texte p. 34 intervertit les indices : « Point D : $F_{Ax},F_{Ay},M_D$ ». Il faut lire D : $F_{Dx},F_{Dy},M_D$ et A : $F_{Ax},F_{Ay},M_A$ (le dessin est juste). P. 37, « Pivot en A : pas de moment sur la poutre en D » : lire **en A**.

### Forces internes et externes (S1, p. 47-50)
- **Internes** : échangées entre objets appartenant au système. **Externes** : échangées avec des objets hors du système.
- La même force est interne ou externe **selon le système choisi**.
- Toujours (3e loi de Newton) : $\sum \vec F_{\text{internes}}=0$ (idem pour leurs moments) → on les ignore en statique.

Exemple (p. 48-49) : poutre bleue AC + barre brune BC. Système {poutre + barre} : les forces en C sont internes, on ne les dessine pas. Système {poutre seule} : la force de BC sur la poutre en C est externe.

### Comptage : isostatique, hyperstatique, mécanisme (S1, p. 55-57)
Comparer le nombre d'inconnues au nombre d'équations indépendantes (3 par corps en 2D).
- Égal : en général résoluble par la statique (isostatique).
- Plus d'inconnues : **indéterminé / hyperstatique**. Souvent (pas toujours) résoluble en découpant en sous-systèmes ; sinon il faut les déformations ([[05_Deformation_Axiale_Thermique_Energie]]).
- Complément : si une équation devient contradictoire (ex. $F_{ext}=0$ imposé), le système est un **mécanisme** qui bouge.

## Méthodes

> [!abstract] M1 — Recette de statique (p. 55)
> 1. Définir le système (**dessin**), choisir les coordonnées.
> 2. Mettre toutes les forces **externes à ce système** (FBD).
> 3. Quelles inconnues ? Combien ?
> 4. $\sum F=0$, $\sum M=0$ (3 équations en 2D). Seulement si nécessaire (plus d'inconnues que d'équations) : isoler des sous-systèmes et refaire leur FBD.
> 5. Interpréter.
>
> Les 3 étapes en bref (p. 51) : FBD → équations → analyser.

> [!abstract] M2 — Méthode générale en physique (p. 54), celle qu'attend l'examen
> 1 dessin ; 2 données ; 3 demandé ; 4 quelle physique, quelles équations ; 5 calcul **symbolique** ; 6 vérifier les unités ; 7 application numérique ; 8 réponse avec unité ; 9 interpréter.
> Les examens 2022-2024 notent l'expression analytique : une résolution purement numérique d'un système ne rapporte aucun point.

> [!abstract] M3 — Choisir intelligemment l'ordre et le point Z (p. 52, 57)
> - Prendre $Z$ là où passent le plus de forces inconnues (souvent le pivot) : elles disparaissent.
> - Commencer par l'équation à une seule inconnue (ex. $\sum F_x=0$ s'il y a une seule inconnue horizontale).
> - Scalaire négatif = sens opposé à l'hypothèse. **Ne pas redessiner** en cours de calcul.

> [!abstract] M4 — Sous-systèmes (série 1a)
> 1. FBD du système entier.
> 2. Couper aux liaisons. Au point de contact, mettre sur chaque pièce des forces **égales et opposées** avec le **même nom** (minimise les inconnues).
> 3. Poulie idéale (sans frottement, sans masse de câble) : même tension des deux côtés.
> 4. Pièce sans masse, sans charge, articulée aux deux bouts (two-force member) : force **le long de la droite joignant les pivots**.
> 5. Un ressort spiral entre deux pièces : $+M$ sur l'une, $-M$ sur l'autre ; interne au système entier.

> [!abstract] M5 — Force interne par coupe (outil des examens, suite dans [[05_Deformation_Axiale_Thermique_Energie]] et [[07_Torsion]])
> 1. Trouver la réaction au mur (FBD global).
> 2. Couper dans le segment voulu, garder un côté (le plus simple).
> 3. Dessiner $N$ (ou le couple $T$) sortant de la face coupée (traction positive).
> 4. $\sum F_x=0$ (ou $\sum M_x=0$). Une coupe par tronçon entre deux charges.

## Exemples

> [!example] Ex. 1 — Grue : réactions, renversement (slides p. 58-60)
> Grue de masse $M$ (pieds A et B à la distance $p$ de part et d'autre de C), bras de longueur $b$ incliné de $\theta$, poulie de rayon $r$, charge $m$. Poulie, câble et bras sans masse.
> **FBD du système complet** : $mg$, $Mg$ (en C), $N_A$, $N_B$. Pas de moment au sol (la grue peut pivoter), pas de forces horizontales (rien à équilibrer en $x$).
> La charge pend à la distance horizontale $b\cos\theta+r$ à gauche de C.
> $$\sum F_y=N_A+N_B-Mg-mg=0$$
> $$\sum M_C=-N_Ap+N_Bp+mg\,(b\cos\theta+r)=0$$
> $$\boxed{N_A=\frac{Mg}{2}+\frac{mg}{2}\left[1+\frac{b\cos\theta+r}{p}\right]}\qquad\boxed{N_B=\frac{Mg}{2}+\frac{mg}{2}\left[1-\frac{b\cos\theta+r}{p}\right]}$$
> **Renversement** (autour de A) quand $N_B=0$. La grue tient tant que $N_B\ge0$, soit $mg\,(b\cos\theta+r-p)\le Mg\,p$. Pire cas : $\theta=0$. Si $b\cos\theta+r\le p$, aucun risque.

> [!example] Ex. 2 — Force sur l'axe de la poulie (slide p. 61)
> **Sous-système : poulie seule**. $T_1$ vers le bas, $T_2$ le long du bras (vers le bas à droite, angle $\theta$), réaction $R$ vers le haut à gauche, angle $\varphi$ avec l'horizontale.
> $\sum M_{\text{centre}}=0 \Rightarrow T_1r=T_2r$, donc $T_1=T_2=T$.
> $$\sum F_x=T\cos\theta-R\cos\varphi=0\qquad\sum F_y=-T-T\sin\theta+R\sin\varphi=0$$
> $$\boxed{\tan\varphi=\frac{1+\sin\theta}{\cos\theta}}$$
> Indépendant de $m$ et $M$. Complément : $\varphi=45°+\theta/2$ et, avec $T=mg$ (la charge est à l'équilibre), $R=mg\sqrt{2(1+\sin\theta)}$.
> Cas limites : $\theta=0$ → $\varphi=45°$, $R_x=R_y=R/\sqrt2$ ; $\theta=90°$ → $\varphi=90°$, $R_x=0$, $R=2mg$.
> (Le slide dit « 4 inconnues » : $T$ se trouve en isolant la charge.)

> [!example] Ex. 3 — Série 1a5 : mur, poulie et ressort spiral (type examen)
> Barre AD (A au mur, pivot), bielle horizontale CB (C au mur à la hauteur $d_2$), poulie de rayon $r$ en D (hauteur $d_1+d_2$, distance horizontale $L_1$), câble horizontal vers E, cylindre $m$. Un ressort entre AD et la poulie exerce $+M_r$ (antihoraire) sur la poulie, donc $-M_r$ sur la barre. Masses négligées sauf $m$. Chercher $A_x$, $A_y$, $T$ (tension en E).
> **Système complet** : $A_x,A_y,C_x,C_y,T$ = 5 inconnues pour 3 équations → sous-systèmes.
> **Poulie + cylindre** : $-T+D_x=0$ ; $D_y-mg=0$ ; $\sum M_D=Tr+M_r-mgr=0$
> $$T=mg-\frac{M_r}{r}=D_x,\qquad D_y=mg$$
> **Bielle CB** (two-force member) : $B_y=C_y=0$, $C_x=-B_x$.
> **Barre AD** ($-D_x$, $-D_y$, $-M_r$ en D ; $-B_x$ en B) :
> $$A_x-B_x-D_x=0,\quad A_y-D_y=0,\quad \sum M_A=B_xd_2+D_x(d_1+d_2)-D_yL_1-M_r=0$$
> $$\boxed{A_x=mg\,\frac{L_1-d_1}{d_2}+\frac{M_r}{d_2}\left(1+\frac{d_1}{r}\right),\quad A_y=mg,\quad T=mg-\frac{M_r}{r}}$$
> **Interprétation** : $M_r=0$ → simple bras de levier $A_x=mg(L_1-d_1)/d_2$. $L_1=d_1$ → $A_x$ ne dépend plus de $m$. $M_r>0$ grand : $A_x$ grand, $T$ petit (au-delà d'un seuil la masse monte et la statique ne s'applique plus). $A_x=0$ pour $M_r=-mg\,\dfrac{L_1-d_1}{1+d_1/r}$. $M_r$ n'apparaît pas dans le FBD global (interne).

> [!example] Ex. 4 — Série 1a4 : joyeux ouvrier (poulies)
> Poulies : haute $2m$, P1, P2, P3 de masse $m$, grande $3m$ ; barre $5m$, longueur $5L$, inclinée de $\alpha$ ; ouvrier $4m$ à la distance $d$ de A. La grande poulie est reliée à P2 et à la barre (en $2L$) par une chape ; la corde 3 passe sous la grande poulie et s'attache à la barre en $3L$.
> Système 1 (P1) : $2T_1-T_3-mg=0$. Système 2 (P3) : $T_2-2T_3-mg=0$. Système 3 (P1, P2, P3, grande poulie, barre, ouvrier) : $4T_1+T_2-15mg=0$.
> $$T_1=2mg,\quad T_2=7mg,\quad T_3=3mg$$
> Barre : $T_x=0$ ; $T_y+3mg-4mg-5mg=0 \Rightarrow T_y=6mg$.
> $$\sum M_A:\ \big[4mg\,d+5mg\tfrac{5L}{2}-6mg(2L)-3mg(3L)\big]\cos\alpha=0\ \Rightarrow\ \boxed{d=\tfrac{17}{8}L}$$
> Indépendant de $\alpha$ (toutes les forces sont verticales : $\cos\alpha$ se simplifie).

> [!example] Ex. 5 — Charge répartie (figure du slide p. 10, résolue ici)
> Pivot en A, roulette en B à 3 m, longueur 7 m ; charge de 0 à 300 N/m sur 3 m puis 300 N/m sur 4 m.
> Résultantes : $F_1=\tfrac12\cdot300\cdot3=450$ N à $x=2$ m ; $F_2=300\cdot4=1200$ N à $x=5$ m.
> $\sum M_A$ : $3B_y-450\cdot2-1200\cdot5=0 \Rightarrow B_y=2300$ N.
> $\sum F_y$ : $A_y=1650-2300=-650$ N : la réaction en A est **vers le bas**. $A_x=0$.

> [!example] Ex. 6 — Série 1a2 (e) et (f), poussés jusqu'au calcul
> **(e)** Poutre : pivot A, câble BD vertical (B à 2 m), câble ED (E à 4 m, pente 3-4-5 vers la gauche) passant sur la même poulie D, poids $W$ en C (5.5 m). Même tension $T$ des deux côtés.
> $\sum M_A$ : $2T+4\cdot\tfrac45T-5.5W=0 \Rightarrow T=\dfrac{55}{52}W$. Puis $A_x=\tfrac35T=\dfrac{33}{52}W$ ; $A_y=W-\tfrac95T=-\dfrac{47}{52}W$ (vers le bas).
> **(f)** Pivot A, appui B (réaction verticale) à 8 m horizontalement, pente 5/12 ; 500 N ⊥ à la poutre en B (composantes $+500\cdot\frac5{13}$, $-500\cdot\frac{12}{13}$) ; couple 800 N·m horaire au bout.
> $AB=8\cdot\frac{13}{12}=8.667$ m. $\sum M_A$ : $8B_y-500\cdot8.667-800=0 \Rightarrow B_y=641.7$ N.
> $A_x=-192.3$ N (vers la gauche) ; $A_y=461.5-641.7=-180.1$ N (vers le bas).

> [!example] Ex. 7 — Réactions à l'examen
> - **2022 Q1a** : mur en A, $2F$ vers $-x$ en B, $F$ vers $+x$ en C. $R_A-2F+F=0\Rightarrow R_A=F$. Coupes : $N_{AB}=-F$, $N_{BC}=+F$, $N_{CD}=0$.
> - **2023 Q1a, d** : sol en A, $F$ vers le haut en C, $2F$ et $F$ vers le bas en D et E. $R_A=2F$. Coupes : $N_{CD}=-3F$, $N_{DE}=-F$ (compression).
> - **2023 Q3** : arbre, moteur en A (50 kW à 10 Hz), engrenages B (35 kW) et C (15 kW). $T=P/(2\pi f)$ : $T_A=796$, $T_B=557$, $T_C=239$ N·m ; $\sum M_x=0$ : $T_A=T_B+T_C$. Internes : $T_{AB}=796$, $T_{BC}=239$ N·m.
> - **2024 Q1a** : mur en A, $F_B$ vers $-x$, $F_C$ vers $+x$. $-R-F_B+F_C=0$ avec $R$ dessinée vers $-x$. Deux barres parallèles identiques : $R/2$ chacune.

> [!example] Ex. 8 — Quiz S14 Q2 : quand la statique ne suffit pas
> Poutre ABC sur 3 appuis, charges $F$ en $L/4$ et $3L/4$. Inconnues $R_A,R_B,R_C$ ; équations utiles : 2 ($\sum F_y$, $\sum M_B$). $\sum M_B=0\Rightarrow R_A=R_C$ ; $R_A+R_B+R_C=2F$. **Hyperstatique de degré 1** : la compatibilité (flèche nulle en B, partie Karampinos) donne $R_B=\frac{11}{8}F$, $R_A=R_C=\frac5{16}F$.

## Réflexes QCM

**Questions de cours (clickers)**
- **Avion à vitesse constante** (p. 5-7) : poussée horizontale des réacteurs par rapport au frottement ? → **égale** (pas d'accélération, $\sum F=0$). Piège : « plus grande, puisqu'il avance ».
- **FBD du système chariot + plan** (p. 23-24) ? → **C** : seulement $P_1$, $P_2$, $F_A$, $F_B$. $N_C,N_D$ sont internes (A et B les dessinent à tort) ; D oublie les réactions d'appui.
- **Carré avec frottements** (p. 29-30) ? → **dessin 2** : $F_{Af}$ vers la gauche, $F_{Bf}$ vers le haut.
- **Grue à bras et mur, réactions en A et D** (p. 35-37) ? → **réponse 2** : $F_x$, $F_y$ en A et en D, **aucun moment** (pivots). Piège choisi par 32 % : ajouter des moments. Ici BD (pivots aux deux bouts, sans charge ni masse) donne en plus une réaction en D dirigée selon BD.

**Vérifications rapides**
- Force dont la droite passe par $Z$ → moment nul.
- Couple : même moment partout ; $\sum F=0$ mais effet non nul.
- Forces doublées → réactions doublées. Toutes les longueurs multipliées par le même facteur, sans couple pur → mêmes réactions ; les moments de réaction sont multipliés par ce facteur.
- Distance $d$ au pivot doublée → moment doublé ; bras de levier d'appui doublé → réaction divisée par 2.
- Charge au-delà de l'appui → l'autre appui peut « tirer » vers le bas.
- Pivot → jamais de moment. Roulette → une seule force, ⊥ à la surface. Glissière → force ⊥ + moment. Câble → ne fait que tirer.
- Ressort : ne bloque aucun degré de liberté.
- Changer le point $Z$ change les termes, pas les solutions.
- Changer la section d'un arbre ou d'une barre ne change **pas** les efforts d'un système isostatique (2023 Q3e : 0 %), seulement les contraintes.
- Résultat négatif = sens opposé, pas une erreur.

## À mettre sur le formulaire
- $\vec M_O=\vec{OA}\times\vec F$ ; 2D : $M_z=xF_y-yF_x$ ; $+$ antihoraire.
- $\sum F_x=0$, $\sum F_y=0$, $\sum M_Z=0$ (+ tous les couples purs).
- Pivot $F_x,F_y$ ; roulette $F_\perp$ ; encastrement $F_x,F_y,M$ ; glissière $F_\perp,M$.
- Charge répartie : rectangle au milieu ; triangle $\frac12 qL$ à $L/3$ du côté haut.
- $F=-kx$, $M=-k_\theta\theta$ ; couple $=Fd$ ; $T=P/(2\pi f)$.
- Two-force member : force selon l'axe des pivots. Poulie idéale : $T_1=T_2$.

> [!warning] Pièges
> - Dessiner les supports, murs ou câbles sur le FBD.
> - Mélanger forces internes et externes sur le même dessin.
> - Oublier le **poids** quand la pièce a une masse, ou les **moments de réaction** d'un encastrement ou d'une glissière.
> - Oublier les couples purs dans $\sum M$, ou les multiplier par une distance.
> - Frottement dessiné dans un sens arbitraire.
> - Action et réaction dessinées dans le même sens sur les deux pièces.
> - Pas de repère indiqué ; rpm ou Hz non convertis en rad/s.

## Exercices de la série

| Exercice | Sujet | Entraîne | Priorité |
|---|---|---|---|
| 1a1 | FBD de 3 poutres + supports | liaisons, action-réaction | normale |
| 1a2 | FBD de 6 cas (pivot, roulette, glissière, pivots internes, câble, couple) | dessiner vite et juste | normale |
| 1a3 | 3 tiges, coulisseaux : système et sous-systèmes | forces internes, moments de glissière | normale |
| 1a4 | Ouvrier et poulies : $T_1,T_2,T_3,d$ | choix des sous-systèmes | normale |
| 1a5 | Mur, poulie, ressort spiral : $A_x,A_y,T$ | calcul analytique multi-pièces, interprétation | ⭐ |

> [!warning] Corrigé de la série 1a
> - **1a1 a)** : le poids $P$ manque sur le FBD alors que l'énoncé donne une masse aux poutres. Correct : $P$ vers le bas au centre de gravité et $F_y$ au point d'appui ($F_y=P$ vers le haut ; équilibre possible seulement si l'appui est sous le centre de gravité).
> - **1a2 c)** (remarque) : sans charge ni poids, toutes les réactions sont nulles (la glissière impose $B_y=0$, et la barre inclinée BC ne peut porter qu'une force selon BC).
> - **1a3 a)** : les FBD sont utilisables, mais le système n'est **pas en équilibre** si $F_{ext}\ne0$ : le coulisseau C glisse sans frottement, donc $\sum F_x$ sur CD donne une force horizontale nulle en D, alors que DE exige $F_{ext}$. CD + DE translatent librement (mécanisme). Les noms $R_D$ (au point C ou A) et $R_E$ (au point D) du corrigé sont trompeurs.

## Liens
- [[02_Contraintes_Deformations_1D]]
- [[05_Deformation_Axiale_Thermique_Energie]]
- [[07_Torsion]]
- [[_MICRO-200]]
