---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [11]
source: ["Flex_3_FLEX_KINEMATICS_2026.pdf", "SOL_GUIF.pdf", "SOL_TE18.pdf", "SOL_TE26_light.pdf"]
tags: [guidages-flexibles, cinematique-qualitative, hyperstatisme, mobilite, mouvement-parasite, lames-flexibles, tiges]
---
# 18 — Guidages flexibles : analyse cinématique qualitative

> [!info] Scope
> Henein, semaine 11, deck « Kinematics of flexure-mechanisms » (PDF p. 1-45, en anglais, traduit ici). Série 11 : exercices 11.2 (toutes les figures), 11.3, 11.4. Examens : 2018 Ex 1, janvier 2026 Ex 2 (ce type de question tombe aux deux examens).
> Prérequis : [[17_Cinematique_Grubler_Hyperstatisme]] (Grübler, DOF, DOH, boucles), [[12_Lames_Flexibles_Raideurs]] (raideur d'une lame). Suite : [[19_Guidages_Flexibles_Dimensionnement]] (course admissible, ex. 11.5-11.6).
> Exclu : technologie et fabrication des flexures. Les slides p. 5, 11-12 et 43 sont de la culture générale (une ligne chacune ci-dessous). Ex. 11.1 : voir note 17.
> Les énoncés et figures des exercices 11.3, 11.4 et des examens ne sont pas fournis (solutions seules). Tout ce qui est reconstitué est marqué « (donnée reconstituée) » ou « (solution non officielle) ».

## Intuition

> [!tip] Une tige ne bloque qu'une seule chose (p. 17)
> Une tige (rod) est un fil rigide en traction-compression et mou pour tout le reste. Elle bloque **uniquement la translation le long de son propre axe**. Elle plie facilement (translations transversales, rotations de flexion) et se tord facilement (rotation autour de son axe).

> [!tip] Une lame = trois tiges dans son plan (p. 21-22)
> Une lame (leaf spring) est rigide dans son plan : elle bloque les deux translations du plan et la rotation autour de sa normale. C'est exactement ce que font trois tiges placées dans ce plan (ni toutes parallèles, ni toutes concourantes). Pour compter, on remplace toujours chaque lame par 3 tiges.

> [!tip] Une translation bloquée hors du centre bloque aussi une rotation
> Deux tiges parallèles à $x$ écartées en $y$: le bloc ne peut plus tourner autour de $z$, car la rotation allongerait une tige et raccourcirait l'autre (bras de levier). Si les deux tiges sont au même $y$ (même plan que l'axe), il reste libre de tourner. **Règle : une rotation est libre si son axe coupe (ou est parallèle à) la ligne d'action de chaque tige.**

> [!tip] Libre ne veut pas dire sans défaut : parasite et local (p. 6-14)
> Une tige qui plie se comporte comme un pendule : son extrémité décrit un arc, donc se rapproche légèrement de l'encastrement (mouvement parasite, $\propto x^2$). Si deux tiges tirent le bloc vers des côtés opposés, elles se contrarient : la liberté devient locale (raideur qui augmente vite avec la course).

> [!tip] Hyperstatique = trop de tiges pour les DDL bloqués
> Il n'y a que 6 mouvements possibles. S'il y a plus de contraintes indépendantes possibles que de mouvements à bloquer, certaines sont redondantes. On le note en mettant un indice 2, 3... sur un symbole. Comptabilité : somme des indices = nombre de tiges équivalentes.

## Définitions & formules

### Échelle de complexité (S11, p. 2)
Du plus gros au plus petit : mécanisme flexible (robot, machine) ⊃ structure flexible ⊃ articulation flexible (flexure joint) ⊃ flexion de base (basic flexure). Les articulations et flexions de base sont les « briques » (*basics*) de ce chapitre. Une articulation flexible est un guidage à plusieurs lames/tiges (ex. plateau parallèle) ; un guidage flexible (*flexure bearing*) est un mécanisme complet.

### Les quatre flexions de base (S11, p. 3, 16-20)
Notation $\mathrm{Nom}_{g}^{\,f}$ : indice bas $g$ = **Ground** (nombre de DDL bloqués), exposant $f$ = **Freedom** (DDL libres, DOF). **Toujours $g+f=6$.** Hypothèses : charges inférieures aux charges critiques (pas de flambage), loi de Hooke et théorie des poutres.

| Flexion | Symbole | Bloque (en mots) | Libre | Symboles | Slide |
|---|---|---|---|---|---|
| Lame (leaf spring) | $L_3^3$ | translation selon sa longueur $x$, translation selon sa largeur $y$ (les deux dans son plan), rotation autour de sa normale $z$ | $z$ (flexion en S), $ry$ (flexion), $rx$ (torsion) | $x_1\ y_1\ z^{Fp}\ rx^{F}\ ry^{Fp}\ rz_1$ | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=18\|p. 18]] |
| Tige (rod) | $R_1^5$ | translation selon son axe $x$ seulement | $y$, $z$ (flexion), $ry$, $rz$ (flexion), $rx$ (torsion) | $x_1\ y^{Fp}\ z^{Fp}\ rx^{F}\ ry^{Fp}\ rz^{Fp}$ | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=17\|p. 17]] |
| Lame d'angle (corner blade) | $C_1^5$ | translation selon sa ligne d'action $z$ (l'arête du coin) seulement | tout le reste, sans parasite | $x^{F}\ y^{F}\ z_1\ rx^{F}\ ry^{F}\ rz^{F}$ | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=20\|p. 20]] |
| Soufflet (bellows) | $B_1^5$ | rotation autour de son axe (torsion) seulement ; l'axe est $x$ (déduit de $rx_1$) | 3 translations, 2 rotations de flexion | $x^{F}\ y^{F}\ z^{F}\ rx_1\ ry^{F}\ rz^{F}$ | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=19\|p. 19]] |

Image clé : tige = 1 ligne d'action (son axe) ; lame = 3 lignes d'action dans son plan (lignes selon $x$ et $y$ sur la slide p. 18) ; lame d'angle = 1 ligne d'action selon l'arête du coin ; soufflet = pas de translation bloquée, seule la torsion.

Équivalences (p. 21-22, 40) : la lame d'angle $C_1^5$ bloque la même chose qu'une tige selon sa ligne d'action ($z_1$), mais la tige a des parasites ($x^{Fp}\ y^{Fp}\ z_1\ rx^{Fp}\ ry^{Fp}\ rz^{F}$) alors que la lame d'angle a des libertés sans parasite. Une lame $L_3^3$ = 3 tiges $R_1^5$ dans son plan, mêmes blocages. Slide p. 40 : d'autres formes cinématiquement équivalentes (lames : biseautées, épaisses, croisées en 2D ; tiges : fils, tiges à rotules entaillées) : tout ce qui bloque les mêmes DDL est équivalent.

### Un DDL et sa raideur : bloqué, libre, local (S11, p. 4, 13)
Un DDL est caractérisé par sa courbe charge $P, M$ en fonction du déplacement $x, \alpha$ (rupture = étoile) :

| Symbole | Nom | Raideur | Courbe | Fin de course |
|---|---|---|---|---|
| $\ldots_1$ | bloqué (blocked) | très haute | droite quasi verticale | rupture pour un déplacement minuscule |
| $\ldots^{F}$ | libre (free) | basse | droite à faible pente | grande course admissible |
| $\ldots^{LF}$ | libre localement (local freedom) | basse au départ, puis qui croît vite | courbe progressive | rupture bien avant le libre |

Slide p. 4 : charge $M$ sur une lame : le bloc tourne de $\alpha$ peu (DDL bloqué $rx_1$) ou beaucoup (DDL libre $rx^{F}$). Slide p. 13 : le même bloc de guidage sous la force $P$ est rigide selon $x_1$, mou selon $x^{F}$, progressif selon $x^{LF}$.

### Notation (S11, p. 15)
$x, y, z$ : translations parallèles aux axes ; $rx, ry, rz$ : rotations autour d'axes parallèles aux axes.

| Notation | Sens |
|---|---|
| $x_1$ | translation selon $x$ bloquée **une** fois (une articulation) |
| $x_n$ | bloquée $n$ fois : hyperstatisme de degré $n-1$ |
| $x^{F}$ | translation rectiligne libre |
| $x^{Fp}$ | libre, accompagnée d'un mouvement **parasite** (p = parasitic) |
| $x^{LF}$ | libre **localement** (apparition de contraintes élevées, raideur qui augmente beaucoup pour les grandes courses) |
| $x^{LFp}$ | libre localement et avec parasite |
| $rx^{F}$, $rx_1$... | idem pour la rotation autour de $x$ (axe parallèle à $x$) |

Règle d'indices : $\ldots_1$ = bloqué une fois ; $\ldots_2$ = bloqué deux fois, DOH = 1 ; $\ldots_3$ = trois fois, DOH = 2. Indice absent ou lettre $F$ : libre. Rappel du schéma de la slide : Freedom $\to$ `_`, F, Fp, LF, LFp ; Ground $\to$ `_`, 1, 2, 3, 4, 5...

### Mouvement parasite (S11, p. 6-10)
**Translation par lame ou tige (pas de rotation de l'extrémité)** (p. 6-7). Le bloc suit une translation curviligne : translation rectiligne $x$ plus un décalage parasite $\lambda$ selon $y$ (le long de la tige) :
$$\boxed{\lambda\approx 0.6\,\frac{x^2}{L}}$$
$x$ : déplacement transversal, $L$ : longueur de la lame. Équivalence : une tige rigide articulée de longueur $L_{eq}=\tfrac56 L$ tournant sur un cercle donne $\lambda_{eq}\approx 0.5\,x^2/L_{eq}$. Avec $L_{eq}=5L/6$ : $0.5/(5/6)=0.6$, donc $\lambda_{eq}\approx\lambda$. Courbe réelle : parabole ; modèle : cercle de rayon $5L/6$. Vérifié par intégration : pour une lame guidée sans rotation d'extrémité, $\theta(s)=6x(s-s^2/L)/L^2$ et $\lambda=\int_0^L\theta^2/2\,ds=\tfrac{3}{5}\,x^2/L$. Dimension : m. Exemple (Complément) : $L=20\ \mathrm{mm}$, $x=1\ \mathrm{mm}$ donne $\lambda=0.6\times1/20=0.03\ \mathrm{mm}$ ; $x\times2$ donne $\lambda\times4$.

**Rotation par lame ou tige (pivot, flexion pure)** (p. 8-9). Rotation autour d'un axe parallèle à $z$ plus un décalage du centre de rotation dans le plan $xy$ (symbole $rz^{Fp}$). Pour de petits angles, une lame en flexion pure (longueur $L$) a la même cinématique qu'un **pivot idéal situé à $L/2$**. (Complément, vérifié : extrémité tournée de $\alpha$ : flèche $\alpha L/2$, raccourcissement parasite $\alpha^2L/6$.) La slide donne le vecteur de décalage parasite $\overrightarrow{PP'}$ (composantes $PP'_x$, $PP'_y$) du point $P$ du bloc.

**Torsion** (p. 10). Pour une rotation autour de l'axe naturel de torsion d'une tige ou lame, on néglige le raccourcissement : parasite $\approx 0$. Donc $rx^{F}$ (sans $p$) pour la torsion.

### Liberté locale (S11, p. 13-14)
Causes (deux possibles) :
1. conflit entre les mouvements parasites d'**au moins deux** articulations flexibles ;
2. conflit entre le mouvement parasite d'une articulation et le DDL **bloqué** d'une autre.

Conséquences : raideur faible pour les micro-déplacements (pente à l'origine proche des DDL libres : le bloc peut vibrer, fréquence propre basse) ; caractéristique force-déplacement progressive (grandes forces pour de grands déplacements) ; contraintes élevées dans les articulations et distorsion des segments rigides ; courses admissibles courtes par rapport à un DDL libre. Les deux figures p. 14 sont deux exemples (double guidage chargé selon la direction libre ; bloc suspendu à deux côtés).

### Mécanismes à sur-contrainte tangentielle, ToC (S11, p. 5, 11-12) (culture générale)
Un mécanisme ToC (tangentially over-constrained) a des contraintes redondantes qui ne se contrarient qu'en tangence (image : wagon sur deux rails courbes qui se touchent). Ordre 1 ou 2 ; l'objectif est d'approcher le mécanisme idéal exactement sur-contraint (EoC).

| Type (guidage à 1 DDL en translation) | Performance multi-critères | Robustesse aux défauts géométriques |
|---|---|---|
| Exactement contraint (EC) | non élevée | robuste |
| Sur-contraint (OC) | non élevée | non robuste |
| ToC ordre 1 | non élevée | non robuste |
| ToC ordre 2 | élevée | non robuste |

P. 5 : radar des 5 approches d'optimisation du plateau parallèle (lames redondantes, lames renforcées, lames opposées symétriques, empilées en miroir, DOF internes couplés) : chacune améliore un critère au détriment d'un autre ; la ToC est la 1re contribution sans compromis.

### DOF, DOH, mobilité M et contrôles (S11, p. 25)
Sur la slide (plateau parallèle, 2 lames) :
$$\boxed{DOF=\#\,\text{symboles }F\ (F,Fp,LF,LFp)},\qquad \boxed{DOH=\sum(\text{indices}-1)\ \text{sur les symboles bloqués}}$$
- **Contrôle 1** : la somme des DDL bloqués par toutes les articulations vaut la somme des indices Ground : $L_3^3+L_3^3=6$ et $1+1+1+1+2=6$.
- **Contrôle 2** : $DOH=DOF-M$ avec Grübler $M=\sum d_i-6b$, où $d_i$ = DDL de l'articulation $i$ (lame 3, tige 5), $b=k-n+1$ = boucles indépendantes ($k$ articulations, $n$ segments y compris le bâti). Ici $M=2\times3-1\times6=0$, $DOH=1-0=1$.

**Raccourci (Complément, vérifié)** quand il n'y a qu'un bloc mobile relié au bâti par $k$ flexions de Ground $g_i$ ($n=2$, $b=k-1$, $d_i=6-g_i$) :
$$\boxed{M=6-\sum g_i=6-\#\text{tiges équivalentes}},\qquad DOH=DOF-M$$
Vérification : plateau parallèle $\sum g=6$, $M=0$ ; examen 2018 $\sum g=5$, $M=1$ ; examen 2026 $\sum g=4$, $M=2$ ; support de miroir 3D $\sum g=9$, $M=-3$. En 2D on utilise $3b$ au lieu de $6b$ (examen 2026 Ex 1, note 17).

### Lignes d'action et libertés : tableau de décision (Complément, vérifié par calcul de rang)
Pour un bloc relié au bâti par des tiges (lames remplacées par 3 tiges), $n$ tiges donnent le rang $r\le n$ ; $DOF=6-r$, $DOH=n-r$.

| Disposition des lignes d'action | Bloqué | Libre / remarque |
|---|---|---|
| 1 tige selon $x$ | $x_1$ | tout le reste |
| 2 tiges colinéaires selon $x$ | $x_2$ | rien d'autre ; DOH = 1 |
| 2 tiges parallèles selon $x$, écartées en $y$ | $x_1\ rz_1$ | $ry$ libre ; si écartées en $z$ : $x_1\ ry_1$ |
| 3 tiges parallèles selon $x$ coplanaires | $x\ rz$ (rang 2) | une redondante, DOH = 1 |
| 3 tiges parallèles selon $x$ non coplanaires | $x_1\ ry_1\ rz_1$ | série 2(b) |
| 2 tiges concourantes ($x$ et $y$, plan $xy$) | $x_1\ y_1$ | $rz$ libre (autour du point de croisement) |
| 3 tiges orthogonales concourantes | $x_1\ y_1\ z_1$ | 3 rotations libres : rotule |
| 3 lignes coplanaires, ni parallèles ni concourantes (= une lame) | 2 translations du plan + rotation autour de la normale | 3 DDL libres : $z, rx, ry$ |
| plus de lignes que le rang | | hyperstatique : indice 2, 3... |

### Catalogue des mécanismes du cours (S11, p. 17-45)
Symboles, DOF = nombre de F, DOH = somme des (indice-1), $M=\text{DOF}-\text{DOH}$ (vérifié : $M=6-\sum g$). Valeurs imprimées sur les slides, toutes recontrôlées.

| Mécanisme | Composition | Symboles | DOF | M | DOH | Slide |
|---|---|---|---|---|---|---|
| Lame $L_3^3$ | 1 lame | $x_1\ y_1\ z^{Fp}\ rx^{F}\ ry^{Fp}\ rz_1$ | 3 | 3 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=18\|p. 18]] |
| Tige $R_1^5$ | 1 tige | $x_1\ y^{Fp}\ z^{Fp}\ rx^{F}\ ry^{Fp}\ rz^{Fp}$ | 5 | 5 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=17\|p. 17]] |
| Soufflet $B_1^5$ | 1 soufflet | $x^{F}\ y^{F}\ z^{F}\ rx_1\ ry^{F}\ rz^{F}$ | 5 | 5 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=19\|p. 19]] |
| Lame d'angle $C_1^5$ | 1 lame d'angle | $x^{F}\ y^{F}\ z_1\ rx^{F}\ ry^{F}\ rz^{F}$ | 5 | 5 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=20\|p. 20]] |
| Tige équivalente à $C_1^5$ | 1 tige selon $z$ | $x^{Fp}\ y^{Fp}\ z_1\ rx^{Fp}\ ry^{Fp}\ rz^{F}$ | 5 | 5 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=21\|p. 21]] |
| Glissière (flexure parallèle, plateau parallèle) | 2 lames $L_3^3$ parallèles (= 6 tiges) | $x_1\ y_1\ z^{Fp}\ rx_1\ ry_1\ rz_2$ | 1 | 0 | 1 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=24\|p. 24]] |
| Plateau parallèle avec entaille | $L_2^4$ + $L_3^3$ (= 5 tiges) | $x_1\ y_1\ z^{Fp}\ rx_1\ ry_1\ rz_1$ | 1 | 1 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=26\|p. 26]] |
| Pivot à lames croisées | 2 lames $L_3^3$ en croix | $x_1\ y_2\ z_1\ rx_1\ ry^{Fp}\ rz_1$ | 1 | 0 | 1 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=28\|p. 28]] |
| Pivot RCC (remote center compliance) | 2 lames $L_3^3$ | $x_1\ y_2\ z_1\ rx_1\ ry^{Fp}\ rz_1$ | 1 | 0 | 1 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=29\|p. 29]] |
| Pivot à torsion (cage d'écureuil) | 2 lames $L_3^3$ | $x_1\ y_1\ z_1\ rx^{Fp}\ ry_2\ rz_1$ | 1 | 0 | 1 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=30\|p. 30]] |
| Pivot torsion-flexion | 2 lames $L_3^3$ | $x_2\ y_1\ z_1\ rx^{Fp}\ ry_1\ rz_1$ | 1 | 0 | 1 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=31\|p. 31]] |
| Cardan (universal joint) | 1 lame $L_3^3$ + 1 tige $R_1^5$ | $x_1\ y_1\ z_1\ rx^{Fp}\ ry_1\ rz^{Fp}$ | 2 | 2 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=32\|p. 32]] |
| Rotule (ball joint) | 3 tiges $R_1^5$ orthogonales concourantes | $x_1\ y_1\ z_1\ rx^{Fp}\ ry^{Fp}\ rz^{Fp}$ | 3 | 3 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=33\|p. 33]] |
| Bipode (miroir) | 2 tiges $R_1^5$ | $x_1\ y_1\ z^{Fp}\ rx^{Fp}\ ry^{Fp}\ rz^{Fp}$ | 4 | 4 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=45\|p. 45]] |
| Anneau de montage de miroir (3 bipodes) | 6 tiges | $x_1\ y_1\ z_1\ rx_1\ ry_1\ rz_1$ | 0 | 0 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=45\|p. 45]] |
| Support de miroir 2D (3 lames dans le plan) | 3 lames $L_3^3$ | $x_1\ y_1\ rz_1$ | 0 | 0 | 0 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=44\|p. 44]] |
| Support de miroir 3D (3 lames verticales) | 3 lames $L_3^3$ (9 tiges) | $x_1\ y_1\ z_1\ rx_3\ ry_2\ rz_1$ | 0 | -3 | 3 | [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=44\|p. 44]] |

Remarques sur la géométrie (déduites des slides) :
- **Glissière p. 23-25** : deux lames horizontales (plans $xy$, normale $z$) décalées en $z$. Les lignes selon $x$ (4, en rectangle) bloquent $x, ry, rz$ (une redondante), les 2 selon $y$ bloquent $y$ et $rx$. D'où $x_1\ y_1\ rx_1\ ry_1\ rz_2$, libre $z^{Fp}$ (flexion en S, parasite $\lambda$ selon $x$). P. 25 : « Intuitive method » : $x_1,y_1,rx_1,ry_1$ bloqués une fois ; $z^{Fp}$ libre avec parasite ; $rz_2$ bloqué deux fois : 1 degré d'hyperstatisme. P. 26 : l'entaille ($L_2^4$) fait perdre une contrainte à une lame : $rz_2\to rz_1$, $M=1$, $DOH=0$.
- **Pivots p. 28-31** : le DDL libre est la rotation autour de l'axe commun aux deux lames (intersection de leurs plans pour la croix et le RCC ; axe de torsion des lames pour p. 30-31). M = 0 et DOH = 1 (2 lames = 6 tiges). Les images de couleur (FEM) montrent la déformation.
- **Cardan p. 32** : lame horizontale (plan $xz$, bloque $x, z, ry$) + tige verticale selon $y$ : reste $rx$ et $rz$.
- **Rotule p. 33** : 3 tiges orthogonales concourantes au centre du bloc.
- **Membrane p. 37** : un disque porté par 3 lames spirales tangentielles : 3 tiges dans un plan, voir 3(b) ci-dessous. La slide montre le mouvement parasite d'une lame pendant le mouvement axial $z$.
- **Mécanismes rectilignes p. 43** : exemple d'application, imageur Close-up du rover EXOMARS (CSEM), guidage en translation par lames. P. 41 (résumé) : DOF $\approx$ caractéristique de raideur ; DOF, DOS, M, DOH ; combinaison de joints flexibles en paliers flexibles ; méthode d'analyse avec contrôles croisés.

### Les slides « Examples (n) » : correspondance avec la série 11.2 (S11, p. 27, 34-36, 38-39, 42)
Les slides donnent les figures avec « $x_{\ldots}\ y_{\ldots}\ldots$ DOF=...; M=...; DOH=... » à compléter. Réponses officielles dans la série 11.2 :

| Slide | Figures | Réponses |
|---|---|---|
| Examples (1) [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=27\|p. 27]] | (a)-(f) | série 11.2 n°1 (a)-(f) |
| Examples (2) [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=34\|p. 34]] | (g)-(i) | série 11.2 n°1 (g)-(i) |
| Examples (3) [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=35\|p. 35]] | (a)-(d) | série 11.2 n°2 (a)-(d) |
| Examples (4) [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=36\|p. 36]] | (a) | série 11.2 n°3 (a) |
| Examples (5) [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=38\|p. 38]] | (b) | série 11.2 n°3 (b) |
| Examples (6) [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=39\|p. 39]] | (e), (f) | série 11.2 n°2 (e), (f) |
| Examples (7) [[Flex_3_FLEX_KINEMATICS_2026.pdf#page=42\|p. 42]] | bloc + 5 tiges | pas de réponse imprimée, voir Exemples (solution non officielle) |

## Méthodes

> [!abstract] 1. Remplir les six symboles à partir des lignes d'action (11.2, 11.3, 11.4, 2018 Q1, 2026 Q1)
> 1. Remplacer chaque flexion par ses tiges : tige = 1 ligne (son axe) ; lame = 3 lignes dans son plan ; lame d'angle = 1 ligne selon l'arête ; lame entaillée $L_2^4$ = 2 lignes. Poser $\sum g$ = nombre de lignes.
> 2. Regrouper les lignes par direction. Pour chaque direction $u$ avec des lignes : la translation selon $u$ est **bloquée**.
> 3. **Rotations bloquées par décalage** : un groupe de lignes parallèles à $x$ bloque $x$ ; s'il est écarté en $y$ il bloque aussi $rz$ ; écarté en $z$ aussi $ry$. Colinéaires : $x$ seul. Coplanaires : $x$ + une rotation. Non coplanaires : $x$ + $ry$ + $rz$.
> 4. **Lignes concourantes** en un point $P$ : pas de rotation bloquée autour d'un axe passant par $P$ (rotule, pivot en croix de deux tiges).
> 5. Un mouvement est libre si, pour chaque ligne, le point d'attache ne s'allonge pas : translation perpendiculaire à toutes les lignes, rotation d'axe coupant ou parallèle à toutes les lignes.
> 6. Mettre l'indice 1 sur chaque DDL bloqué. S'il reste des lignes (nombre de lignes $>$ nombre de DDL bloqués) : mettre l'excédent en indice 2, 3... sur un symbole du même groupe (voir méthode 3).
> 7. Mettre $F$ sur les DDL libres, $p$ si une flexion (tige/lame) fait un arc (translation ou rotation par flexion : $Fp$ ; torsion autour de l'axe : $F$), puis $L$ si conflit (méthode 4).
> 8. Contrôle : somme des indices = nombre de lignes ; DOF = nombre de $F$ = $6-$(bloqués distincts).

> [!abstract] 2. DOF, M, DOH (toutes les questions)
> - $DOF$ = nombre de symboles $F$ (compter dans la réponse à la question « symboles »).
> - $M=\sum d_i-6b$ ; $d_i=3$ pour une lame, 5 pour une tige ; $b=k-n+1$. Écrire $k$, $n$, $b$ (le corrigé 2026 le fait). Raccourci un seul bloc : $M=6-\sum g$.
> - $DOH=DOF-M$ ; contrôle : $DOH=\sum(\text{indice}-1)$. Les deux doivent concorder.

> [!abstract] 3. Où mettre l'hyperstatisme : plusieurs réponses acceptées (11.2, 11.3, 11.4, 2026 Q1)
> Les lignes en trop (redondantes) sont des combinaisons des autres : elles peuvent être attribuées à n'importe quel symbole du **même groupe**. Exemple : 3 tiges parallèles à $x$ dans un même plan bloquent $x$ et $rz$ (rang 2) ; la troisième donne $x_2$ **ou** $rz_2$, c'est la même physique. On peut donc mettre l'indice 2 sur une translation ou sur une rotation. On ne peut pas le mettre sur un symbole étranger au groupe (ici $y$ ou $ry$). Le correcteur accepte les attributions correctes : le corrigé 2026 écrit « il y a 2 réponses correctes » ; la série imprime les variantes entre parenthèses. Conseil : donner l'indice sur la rotation (c'est la première réponse imprimée dans presque tous les cas), et citer la variante si la question demande « toutes les solutions » (11.4 : 3 solutions). Les DDL libres et DOF, M, DOH ne changent pas.

> [!abstract] 4. Mettre $F$, $Fp$, $LF$ ou $LFp$
> - $Fp$ par défaut pour une translation ou une rotation de flexion (parasite le long des tiges) ; $F$ pour la torsion, pour la lame d'angle, pour un DDL sans raccourcissement.
> - $LF$ : se demander, pour chaque DDL libre, vers où chaque tige/lame est tirée par son raccourcissement. Si deux flexions tirent vers des côtés opposés (tiges colinéaires de part et d'autre du bloc), ou si le décalage tombe dans une direction bloquée par une flexion qui ne se décale pas pareil, alors $LF$. Tiges toutes du même côté, parallèles : compatibles, $Fp$ (série 1(c) $y^{Fp}$ ; 2(d) $y^{Fp}$).
> - La parenthèse comme $ry^{F(p)}$ ou $rx^{(L)Fp}$ (série 11.2) : (interprétation) l'effet est du second ordre, les deux écritures sont acceptées.

> [!abstract] 5. Estimer le mouvement parasite (11.5, 11.6 en note 19)
> $\lambda=0.6\,x^2/L$ (ou $3x^2/(5L)$) ; $\propto x^2$ et $\propto 1/L$.

> [!abstract] 6. Réponse type pour une question « analyse cinématique d'un guidage »
> Q1 : les six symboles (alternatives si hyperstatique). Q2 : $DOF$ = nombre de $F$, nommer le mouvement libre et son parasite. Q3 : $M=\sum d_i-6b$ avec les valeurs. Q4 : $DOH=DOF-M$.

## Exemples

> [!example] Plateau parallèle, slide p. 25
> Deux lames $L_3^3$. Symboles $x_1\ y_1\ z^{Fp}\ rx_1\ ry_1\ rz_2$ ; $DOF=1$ ; contrôle 1 : $3+3=6=1+1+1+1+2$ ; $M=2\times3-1\times6=0$ ; $DOH=1-0=1=2-1$.

> [!example] Examen 2018, Ex 1 : guidage flexible (bloc A)
> Énoncé non fourni (donnée reconstituée) : un bloc A relié au bâti par une lame et deux tiges.
> **Q1** : $x^{Fp}\ y_1\ z_1\ rx_1\ ry_1\ rz_1$. **Q2** : $DOF=1$, le mouvement libre est la translation selon $x$ avec un parasite selon $y$. **Q3** : $M=3+5+5-2\cdot6=1$ (lame 3, deux tiges 5 ; $k=3$, $n=2$, $b=2$). **Q4** : $DOH=DOF-M=0$.
> Déductions : $\sum g=5=3+1+1$, donc $M=6-5=1$ cohérent. $rx$ bloqué par la lame et $x$ libre par flexion avec parasite selon $y$ : la lame a sa normale selon $x$ (plan $yz$) ; les deux tiges bloquent les rotations $ry$ et $rz$ (réalisation non officielle). L'orientation exacte des tiges n'est pas donnée.

> [!example] Examen janvier 2026, Ex 2 : deux guidages flexibles
> Énoncé et figures non fournis (le corrigé ne traite qu'un mécanisme).
> **Q1 (3 pts)**, 2 réponses correctes : $x^{LFp}\ y^{LFp}\ z_1\ rx_1\ ry_2\ rz^{LFp}$ et $x^{LFp}\ y^{LFp}\ z_2\ rx_1\ ry_1\ rz^{LFp}$ : la redondance est mise sur $ry$ ou sur $z$. **Q2** : on compte les $F$ : $DOF=3$. **Q3** : $n=2$, $k=4$, $b=k-n+1=3$, $M=4\times5-6\times3=2$. **Q4** : $DOH=3-2=1$.
> Déductions : $\sum g=1+1+2=4=k$ : 4 tiges (d'où $d_i=5$). Elles bloquent $z$, $rx$, $ry$ (indices de $z,rx,ry$ somme 4) : par exemple 4 tiges parallèles à $z$ aux coins d'un rectangle (rang 3, DOH 1, libres $x,y,rz$ : vérifié par calcul, solution non officielle). Pourquoi 2 réponses : $z$ et $ry$ sont dans le groupe des 4 lignes parallèles à $z$. Le choix $LFp$ vient de la figure (raison générale : parasites en conflit).

> [!example] Série 11.3 : guidage à 5 tiges orthogonales, bloc B
> Réponses : (Q1) $x_1\ y^{Fp}\ z_1\ rx_1\ ry^{LFp}\ rz_2$ ou $x_2\ y^{Fp}\ z_1\ rx_1\ ry^{LFp}\ rz_1$ ; (Q2) $DOF=2$ ; (Q3) $M=5\times5-4\times6=1$ (5 articulations de 5 DDL, 4 boucles indépendantes) ou $M=6\times1-5\times(6-5)=1$ (1 segment, 5 joints de 5 DDL) ; (Q4) $DOH=2-1=1$.
> Réalisation compatible (non officielle, vérifiée par rang) : 3 tiges parallèles à $x$ dans un même plan (groupe $x$, $rz$, d'où l'alternative $x_2$/$rz_2$), 2 tiges parallèles à $z$ écartées en $y$ (bloquent $z$, $rx$). $y$ libre, $ry$ libre (axe $y$ coupe toutes les lignes) mais local.

> [!example] Série 11.4 : guidage à 5 tiges (plaque)
> Réponses : 3 solutions $x_1\ y_1\ z_1\ rx^{Fp}\ ry^{Fp}\ rz_2$ ; $x_2\ y_1\ z_1\ \ldots\ rz_1$ ; $x_1\ y_2\ z_1\ \ldots\ rz_1$. $DOF=2$ ; $M=5\cdot5-6\cdot4=1$ ; $DOH=2-1=1$.
> Pourquoi 3 : le groupe $x, y, rz$ (4 lignes dans le plan de la plaque, rang 3) accepte la redondance sur $x$, $y$ ou $rz$. Réalisation compatible (non officielle) : 4 tiges dans le plan de la plaque + 1 tige selon $z$ passant par le centre ($rx$, $ry$ libres).

> [!example] Série 11.2 n°1 : tiges et lames selon $x$ (axes $x$ droite, $y$ haut, $z$ vers le lecteur)
> | Fig. | Description | Réponse officielle | DOF ; M ; DOH | Pourquoi |
> |---|---|---|---|---|
> | (a) | 2 tiges colinéaires selon $x$ | $x_2\ y^{LF}\ z^{LF}\ rx^{F}\ ry^{LF}\ rz^{LF}$ | 5 ; 4 ; 1 | $x$ bloqué deux fois ; parasites opposés donc $LF$ ; torsion $F$ |
> | (b) | lame (plan $xy$) + tige selon $x$, bloc au milieu | $x_2\ y_1\ z^{LFp}\ rx^{F}\ ry^{LFp}\ rz_1$ | 3 ; 2 ; 1 | lame : $x,y,rz$ ; tige : $x$ |
> | (c) | 2 tiges parallèles selon $x$ écartées en $y$ | $x_1\ y^{Fp}\ z^{Fp}\ rx^{Fp}\ ry^{F(p)}\ rz_1$ | 4 ; 4 ; 0 | écart en $y$ bloque $rz$ |
> | (d) | 1 lame de $x_1\ y_1\ldots$ | $x_1\ y_1\ z^{Fp}\ rx^{F}\ ry^{F(p)}\ rz_1$ | 3 ; 3 ; 0 | c'est $L_3^3$ |
> | (e) | lame en $y=+a$ + tige en $y=-a$ | $x_1\ y_1\ z^{Fp}\ rx^{(L)Fp}\ ry^{F(p)}\ rz_2$ ; ou $x_2\ y_1\ \ldots\ rz_1$ | 3 ; 2 ; 1 | $x$ et $rz$ doublés |
> | (f) | 2 lames en $y=\pm a$ | $x_1\ y_2\ \ldots\ rz_3$ ; ou $x_2\ y_2\ \ldots\ rz_2$ | 3 ; 0 ; 3 | somme des indices 6 |
> | (g) | bloc entre 2 lames colinéaires | $x_2\ y_1\ z^{LF}\ rx^{F}\ ry^{LF}\ rz_3$ ; ou $x_2\ y_2\ \ldots\ rz_2$ | 3 ; 0 ; 3 | parasites opposés : $LF$ |
> | (h) | 2 tiges $x$ et $y$ concourantes | $x_1\ y_1\ z^{Fp}\ rx^{Fp}\ ry^{Fp}\ rz^{Fp}$ | 4 ; 4 ; 0 | $rz$ libre autour du point de croisement |
> | (i) | tige selon $x$ + lame verticale | $x_1\ y_1\ z^{LFp}\ rx^{F(p)}\ ry^{LFp}\ rz_2$ ; ou $x_2\ y_1\ \ldots\ rz_1$ | 3 ; 2 ; 1 | comme (b) |
> Les figures (e) et (f) : (e) lame et tige sont des déductions de la réponse imprimée (la tige du bas est un trait fin). Les $M$ vérifient $M=6-\sum g$.

> [!example] Série 11.2 n°2 et n°3
> | Fig. | Description | Réponse officielle | DOF ; M ; DOH |
> |---|---|---|---|
> | 2(a) | lame horizontale selon $x$ + lame verticale selon $y$ | $x_1\ y_1\ z^{LFp}\ rx^{LFp}\ ry^{LFp}\ rz_4$ ; ou $x_2\ y_2\ z^{LFp}\ rx^{LFp}\ ry^{LFp}\ rz_2$ | 3 ; 0 ; 3 |
> | 2(b) | 3 tiges parallèles selon $x$, non alignées (triangle), entre deux plaques | $x_1\ y^{Fp}\ z^{Fp}\ rx^{Fp}\ ry_1\ rz_1$ | 3 ; 3 ; 0 |
> | 2(c) | bloc porté par une lame verticale (plan $yz$, à gauche) et une tige verticale (à droite) | $x^{Fp}\ y_1\ z_1\ rx_1\ ry^{Fp}\ rz_1$ | 2 ; 2 ; 0 |
> | 2(d) | 3 tiges selon $x$ (mur gauche) + 2 tiges selon $z$ écartées en $y$ (mur droit) | $x_1\ y^{Fp}\ z_1\ rx_1\ ry_1\ rz_1$ | 1 ; 1 ; 0 |
> | 2(e) | cylindre tenu par 6 tiges tangentielles (3 en haut, 3 en bas, à 120°) | $x_1\ y^{Fp}\ z_1\ rx_1\ ry_2\ rz_1$ | 1 ; 0 ; 1 |
> | 2(f) | cylindre tenu par 6 lames d'angle | $x_1\ y^{F}\ z_1\ rx_1\ ry_2\ rz_1$ | 1 ; 0 ; 1 |
> | 3(a) | plateau tenu par 3 lames dans le plan (9 tiges coplanaires) | $x_1\ y_2\ z^{LFp}\ rx^{LFp}\ ry^{LFp}\ rz_6$ | 3 ; -3 ; 6 |
> | 3(b) | plaque/membrane tenue par 3 tiges tangentielles dans le plan | $x_1\ y_1\ z^{Fp}\ rx^{Fp}\ ry^{Fp}\ rz_1$ | 3 ; 3 ; 0 |
> Explications : 2(d) 3 tiges non coplanaires $\to x, ry, rz$ ; 2 tiges selon $z$ écartées en $y\to z, rx$. 2(e) : 3 tangentes coplanaires par niveau $\to x,z,ry$ ; deux niveaux $\to rx, rz$ ; $ry$ doublé. 2(f) : même comptage, la lame d'angle donne $y^{F}$ sans parasite. 3(a) : 9 lignes coplanaires, rang 3, les DDL hors plan ($z, rx, ry$) restent libres mais locaux.

> [!example] Examples (7), p. 42 : bloc relié à 5 tiges (solution non officielle)
> Figure sans axes. Notons $u$ la direction de 3 tiges parallèles (en haut à gauche, en haut au fond, en bas à gauche), $w$ la direction de 2 tiges parallèles (haut-droite et bas-droite, écartées dans la hauteur), $v$ la verticale. 3 tiges non coplanaires selon $u$ : $u_1$ + 2 rotations ; 2 tiges selon $w$ écartées en hauteur : $w_1$ + rotation. Résultat : seule la translation verticale est libre, avec parasite : $DOF=1$, $M=6-5=1$, $DOH=0$. C'est exactement la structure de la série 2(d) : $x_1\ y^{Fp}\ z_1\ rx_1\ ry_1\ rz_1$ avec $u=x$, $w=z$, $v=y$ (rang 5 vérifié).

> [!example] Support de miroir (p. 44-45)
> 2D : 3 lames dans le plan : $x_1\ y_1\ rz_1$, $DOF=0$. 3D : 3 lames verticales, 9 tiges : $x_1\ y_1\ z_1\ rx_3\ ry_2\ rz_1$, $DOF=0$, $M=9-12=-3$, $DOH=3$. Bipode : $DOF=4$ ; anneau de 3 bipodes : isostatique $DOF=M=DOH=0$.

## Réflexes QCM

Les slides p. 1-45 ne contiennent aucune question clicker (vérifié sur les 12 planches).

| Si... | alors... |
|---|---|
| on ajoute une tige non redondante | un DDL libre de moins, $M-1$ |
| on ajoute une tige redondante | DOF inchangé, $M-1$, $DOH+1$ |
| une lame remplace 3 tiges | mêmes DDL, $d=3$ au lieu de 15 |
| $x$ déplacé de $\times 2$ | $\lambda\times 4$ |
| $L$ doublée | $\lambda$ divisé par 2 |
| deux tiges colinéaires de part et d'autre du bloc | $x_2$ et DDL transversaux $LF$ |
| deux tiges parallèles écartées | translation + rotation bloquées |

Vrai/faux :
- Une tige bloque une translation transversale : faux (seulement celle de son axe).
- $g+f=6$ pour chaque flexion de base : vrai.
- $DOH=DOF-M$ ; $M$ peut être négatif : vrai (ex. $-3$, $-8$ en 3D).
- Une rotation est libre autour d'un axe qui coupe toutes les lignes d'action : vrai.
- Le parasite est négligeable en torsion : vrai.
- $x^{LF}$ a une raideur constante : faux (progressive).
- L'hyperstatisme peut s'écrire sur une translation ou une rotation : vrai (du même groupe).

## À mettre sur le formulaire
- Bases : $L_3^3$ ($x_1y_1rz_1$ plan, libre $z,rx,ry$), $R_1^5$ ($x_1$), $C_1^5$ ($z_1$), $B_1^5$ ($rx_1$) ; $g+f=6$.
- Notation : $\ldots_n$ bloqué $n$ fois, $F$, $Fp$, $LF$, $LFp$.
- $\lambda\approx0.6\,x^2/L$ ; cercle $L_{eq}=5L/6$ ; pivot à $L/2$.
- $DOF=\#F$ ; $DOH=\sum(i-1)$ ; $M=\sum d_i-6b$, $b=k-n+1$ ; $M=6-\sum g$ ; $DOH=DOF-M$.
- Lame = 3 tiges ; lignes parallèles écartées bloquent une rotation ; concourantes : rotation libre.
- Plateau parallèle : $x_1y_1z^{Fp}rx_1ry_1rz_2$, $M=0$ ; cardan DOF 2 ; rotule DOF 3.

> [!warning] Pièges
> - Ne pas confondre indice bas (Ground, bloqué) et exposant (Freedom).
> - Écrire $b=k-n+1$ avec $n$ **y compris le bâti**.
> - Mettre l'hyperstatisme sur un symbole d'un autre groupe de lignes : faux.
> - $M=\sum d_i-6b$ en 3D, $3b$ en 2D (examen 2026 Ex 1).
> - Les alternatives (e), (i) omettent parfois le $p$ ($rx^{(L)F}$) : écarts de style, pas de physique.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 11.2 série n°1 | (a)-(i) tiges/lames selon $x$ | symboles, $LF$, hyperstatisme ; résultats du tableau | ⭐ |
| 11.2 séries n°2 et n°3 | (a)-(f), (a)-(b) | groupes de lignes, plateaux, cylindres | normale |
| 11.3 | 5 tiges orthogonales | $DOF=2$, $M=1$, $DOH=1$ | ⭐ |
| 11.4 | 5 tiges (plaque) | 3 solutions, $DOF=2$, $M=1$, $DOH=1$ | normale |

## Liens
[[17_Cinematique_Grubler_Hyperstatisme]] · [[19_Guidages_Flexibles_Dimensionnement]] · [[12_Lames_Flexibles_Raideurs]] · [[16_Ressorts_Oscillateurs]] · [[_MICRO-200]]
