---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [14]
source: ["Roulements_2022.pdf", "SOL_ROU.pdf", "SOL_TE18.pdf"]
tags: [roulements, angle-de-contact, montage-en-o-et-x, precharge, rigidite, charge-tournante, duree-de-vie-l10, charge-equivalente, ajustements]
---
# 23 — Roulements (optionnel)

> [!info] Scope
> **Chapitre optionnel : il n'est pas au programme de l'examen 2026-2027.** À lire seulement s'il reste du temps. Il a été au programme avant (Travail écrit de décembre 2018, Ex 4, résolu plus bas).
> Semaine 14. Slides `Roulements_2022` p. 1-45 (numéros du PDF ; la pastille rouge de la slide). Série 15 (`SOL_ROU`, solutions seulement) : Ex 15.1, 15.2, 15.3a à 15.3i, tous *optionnels* ici. Examen : TE18 Ex 4 (PDF p. 5).
> Prérequis : [[16_Ressorts_Oscillateurs]] (raideur, ressorts en série et parallèle), [[18_Guidages_Flexibles_Cinematique]] (degrés de liberté bloqués ou libres).
> Aucun clicker dans les slides. Valeurs de catalogue (SKF) : celles de la série, pas à connaître.

## Intuition

> [!tip] Un roulement est une articulation qui bloque 5 degrés de liberté sur 6 (p. 3)
> Il laisse libre la rotation autour de l'axe et transmet des forces dans les 5 autres directions. On **roule** au lieu de **glisser** : 80 à 95 % de frottement en moins (pour une bille $\mu\approx0.0015$ à $0.002$), et frottement statique $\approx$ dynamique (pas de collage-glissement). Contrepartie : sensible aux salissures et aux chocs, plus encombrant, bruyant à haute vitesse.

> [!tip] L'angle de contact dit dans quelle direction le roulement est fort (p. 7-8)
> Le roulement est le plus raide et supporte le plus quand la charge est **alignée avec ses lignes de force** (la droite qui passe par les points de contact bille-bagues). Ligne de force radiale ($\alpha\approx0^\circ$) : charges radiales. Ligne de force axiale ($\alpha=90^\circ$) : charges axiales. Entre les deux : charges combinées, mais dans **un seul sens axial**.

> [!tip] Deux roulements en opposition + une précharge = zéro jeu (p. 12, 25-28)
> Une charge axiale **de précharge** appuie les deux roulements l'un contre l'autre : plus de jeu, et plus de raideur. Prix : plus de frottement et d'usure. On précharge par la **géométrie** (rattrapage de jeu fixe : très raide, couples de frottement mal contrôlés) ou par un **ressort** (force constante, raideur de l'ordre de celle d'un seul roulement).

> [!tip] Montage en O ou en X : où est le pivot ? (p. 22-23)
> Chaque roulement oblique a un **centre de pivotement** (là où sa ligne de force coupe l'axe). Les deux centres sont des « rotules » virtuelles. Loin l'un de l'autre (montage en **O**), l'arbre ne peut presque pas basculer : grande rigidité angulaire, rotulage admissible nul. Proches (montage en **X**), il peut un peu basculer : rigidité angulaire faible, rotulage admissible plus grand.

> [!tip] Qui tourne par rapport à la charge ? Cette bague-là est serrée (p. 20, 24)
> Une bague qui voit **tourner la charge** subit des déformations cycliques sur tout son pourtour : si elle est libre, elle « marche » (glissements de quelques microns) et s'use (corrosion de contact). Elle doit être **ajustée avec serrage**. La bague qui voit une **charge fixe** peut être montée avec jeu : c'est plus facile à monter et cela laisse l'axe se dilater.

## Définitions & formules

### Éléments, frottement, capacité de charge (S14, p. 3-6)
- Éléments : bague extérieure, bague intérieure, corps roulants (bille, rouleau, aiguille, cône), cage, lubrifiant, joint (optionnel). Diamètres : intérieur (alésage) $d$, extérieur $D$.
- **Couple de frottement** d'un roulement (p. 5) : $M\approx\dfrac{\mu P d}{2}$ avec $\mu\approx0.0015$ (billes, SKF), $P$ charge dynamique équivalente, $d$ diamètre intérieur. Pour un palier lisse : $M\approx\mu F d/2$ avec $\mu$ de 0.04 (téflon sur acier) à 0.15 ou plus (acier sec) ; un palier hydrodynamique lubrifié atteint $0.001<\mu<0.002$ (seulement si $\omega$ assez élevé).
- Capacité de charge et rigidité augmentent avec : un contact **linéaire** (rouleaux, aiguilles) plutôt que **ponctuel** (billes) ; un grand nombre de corps roulants (roulement sans cage ou à encoche de remplissage) ; une charge **parallèle aux lignes de force** (angle de contact).

### Angle de contact $\alpha$ (S14, p. 7-9)
$\alpha$ = angle entre la ligne de force et le plan radial. Valeurs typiques :

| Roulement | $\alpha$ | Supporte |
|---|---|---|
| Rouleaux | $0^\circ$ | grandes charges radiales |
| Billes à gorges profondes | $4^\circ$ à $10^\circ$ (dépend du jeu) | grandes charges radiales, faibles charges axiales dans les 2 sens |
| Billes à contact oblique | $10^\circ$ à $40^\circ$ | grandes charges radiales **et** axiales dans **1 seul sens** |
| 4 points de contact | plus grand que gorges profondes | petites charges radiales, grandes charges axiales dans les 2 sens ; très peu encombrant |
| Butée axiale | $90^\circ$ | charges axiales |

Pour un roulement à gorges profondes, $\alpha$ (et la capacité axiale) est **d'autant plus grand que le jeu radial est grand** (p. 9). Le jeu radial interne (en µm, classes C2, Normal, C3, C4, C5) dépend du montage : un **ajustement serré** le réduit, la **dilatation thermique** (bague intérieure chaude, extérieure froide) aussi (p. 10-11).

### Rigidité et précharge (S14, p. 12-13, 25-29)
- La précharge augmente la rigidité (mais aussi le frottement et l'usure). Les courbes de déformation en fonction de la charge sont **non linéaires** (contact de Hertz) : plus $\alpha$ est grand, plus le roulement est raide en axial (p. 12). Un roulement 6210 est bien moins raide en axial qu'une butée 51210 ou 81210 (p. 13).
- **Type I, précharge géométrique** (p. 25-27) : deux roulements A et B appariés, montés côte à côte, jeu axial rattrapé par la géométrie (bagues décalées de $G$). Chaque roulement est chargé de $F_0$. Les deux roulements sont **en parallèle** : une force axiale $K_a$ déplace A de $\delta$ et décharge B de la même quantité. Avec des raideurs $C_A$, $C_B$ (linéarisées) :
$$\Delta F_A=C_A\delta,\quad\Delta F_B=C_B\delta,\quad \Delta F_A+\Delta F_B=K_a\ \Rightarrow\ \delta=\frac{K_a}{C_A+C_B}$$
  B se **décolle** (charge nulle) quand $\Delta F_B=F_0$, donc $\delta=F_0/C_B$ et
$$\boxed{K_a=F_0\left(1+\frac{C_A}{C_B}\right)}$$
  Avant décollement la raideur vaut $C_A+C_B$ ; après, seulement $C_A$ (un roulement, comme sans précharge : $\delta_a=K_a/C_A$, p. 28).
- **Type II, précharge élastique** (p. 25, 28-29) : un ressort (rondelle élastique, ressort hélicoïdal) pousse sur **l'une des bagues extérieures**, qui doit être libre de coulisser. Le ressort est très mou : la force est quasi constante $=F_0$, le second roulement ne contribue pas à la raideur. Raideur axiale $\approx$ celle **d'un seul** roulement, soit environ **2 fois inférieure** au type I (p. 28-29).
- Intérêt du type II en microtechnique (p. 29) : construction et montage simples ; **2 roulements** suffisent ; contrôle précis de la précharge (faibles couples de frottement) ; peu sensible aux dilatations thermiques ; réalisable avec des roulements à gorges profondes. Inconvénient : rigidité axiale $\approx$ moitié.
- Éléments élastiques (p. 30) : rondelle **Belleville** (disque conique), rondelle ondulée, ressort de compression. Combinaisons de $n$ rondelles : en parallèle $k=4k_1$ ($F_{max}\times4$, même course) pour deux ; en série $k=k_1/4$ ; série-parallèle $k=k_1/2$ (courses et forces : plus de course ou plus de force selon le cas). Les raideurs se combinent comme des ressorts (voir [[16_Ressorts_Oscillateurs]]).

### Rotulage (déversement) et montages en O et en X (S14, p. 14-17, 22-23)
- **Rotulage** : angle de basculement que le roulement tolère (flexion de l'arbre, désalignement des logements). Valeurs admissibles (p. 15) : gorges profondes $0.03^\circ$ à $0.15^\circ$ ; paire à contact oblique en **O** : pratiquement $0^\circ$ ; en **X** : $0.03^\circ$ à $0.15^\circ$ ; à rotule sur billes $1.5^\circ$ à $3^\circ$ ; butée à rotule sur rouleaux $0.3^\circ$ à $3^\circ$.
- Appariement (p. 17) : tandem (deux dans le même sens, double capacité axiale dans 1 sens), **O** (dos à dos), **X** (face à face). Les roulements à contact oblique s'achètent par paires pour un jeu précis ou une précharge contrôlée.

```
 O : lignes de force divergent vers l'intérieur   X : lignes de force se croisent entre les roulements
     \  |           |  /                              /  |            |  \
      \ |           | /                              /   |            |   \
   pivot ⊕         ⊕ pivot                            pivots ⊕⊕ (proches)
   (éloignés)
```

| | Centres de pivotement | Rigidité angulaire | Rotulage admissible |
|---|---|---|---|
| **O** | éloignés | **grande** | **réduit** (≈ 0°) |
| **X** | rapprochés | faible | **plus grand** |

La différence O/X est surtout marquée quand les roulements sont côte à côte (p. 23). Attention aux dilatations thermiques des arbres longs (p. 22).

### Charge tournante ou fixe : quelle bague serrer (S14, p. 20, 24, 36-39)
Charge **tournante sur une bague** : la charge tourne par rapport à cette bague (ex. balourd, charge fixe dans l'espace sur un arbre qui tourne).

| Bague intérieure | Bague extérieure | Direction de charge | Charge sur la bague int. | Exemple | Bague serrée |
|---|---|---|---|---|---|
| tourne | fixe | constante | **tournante** | arbre entraîné par courroie | **intérieure** (extérieure libre possible) |
| fixe | tourne | constante | fixe | galet tendeur, roue de voiture | **extérieure** (intérieure libre possible) |
| tourne | fixe | tourne avec l'int. | fixe | moteur vibrant, crible | **extérieure** |
| fixe | tourne | tourne avec l'ext. | tournante | concasseur giratoire | **intérieure** |

Règle (p. 24, 4) : la bague qui voit la charge tourner **doit** être serrée ; sinon elle **peut** être montée avec jeu. En général, dans un même montage, **une bague serrée et l'autre avec jeu** (le jeu simplifie les assemblages). Sans serrage, risque d'**usure de contact** (*fretting corrosion*) : petits mouvements relatifs oscillants, même de 1 µm.
- **Tolérances** (p. 36-39) : arbre en minuscules (g6, h6, js5, k5, m6, n6...), alésage en majuscules (H7, J7, K7, M7, N7, P7...) ; $\Delta d_{mp}$ = tolérance du diamètre d'alésage du roulement (ex. $-8$ à $0$ µm pour $d\le18$ mm : la bague intérieure est toujours en dessous du nominal). Charge fixe sur la bague intérieure : g6 ou h6 (jeu). Charge tournante : js5 à k6 (faibles), k5 à m6 (normales), n6 à p6 (très grandes charges et chocs). Logement, bague extérieure fixe : H7 (général), H8 (transmissions simples) ; bague extérieure tournante : K7 à P7 selon la charge (P7 charges fortes et chocs, N7 normal, M7 faible). Jeu théorique : jeu max = alésage max $-$ arbre min ; serrage max = alésage min $-$ arbre max (négatif).
- **Montage et démontage** (p. 35) : on pousse la bague serrée, jamais à travers les billes.

### Règles de montage (S14, p. 24, 30-32)
1. Un arbre est supporté par **un ou deux** roulements (ou groupes).
2. Avec deux : **un seul** bloque la position axiale de l'arbre dans une direction (l'autre est axialement flottant), idem dans l'autre direction ; chaque roulement doit si possible avoir du rotulage.
3. Grande rigidité angulaire : écarter les centres de pivotement (**O**). Rotulage requis : les rapprocher (**X**).
4. Bague avec charge tournante : serrée ; sinon elle peut être avec jeu ; une serrée, une avec jeu.
5. Verrouillage **par obstacle** (épaulement, bague d'arrêt élastique, écrou à rondelle-frein, flasque) pour les bagues serrées, qui résiste aux vibrations et chocs.
- **Guide pour un montage précontraint élastiquement** (p. 32) : (1) choisir O ou X ; (2) sens de la précharge sur les bagues (où sont les contacts bille-bague) ; (3) ajustements (jeu ou serrage) ; (4) sens de la charge axiale externe ; (5) ressort sur les bagues **à jeu**, et éviter que la charge axiale externe ne passe par le ressort ; (6) appuis axiaux : boucle d'efforts fermée, bagues à jeu libres de bouger sous la précharge ; (7) arrêts de sécurité **seulement** sur les bagues serrées. Exemples en classe : p. 33-34.

### Dimensionnement : charges statiques et dynamiques (S14, p. 38, 41-45)
- **Usure** (p. 38, 40) : déformations élastiques cycliques sous la surface de contact (ellipse de Hertz) : **fatigue**.
- **Statique** : $S_0=C_0/P_0$, avec $C_0$ charge statique de base (catalogue), $P_0$ charge statique équivalente. $S_0\ge0.5$ (peu de chocs), $\ge1$ (normal), $\ge4$ (chocs importants).
- **Dynamique** : durée de vie nominale à 90 % de fiabilité, en millions de tours :
$$\boxed{L_{10}=\left(\frac{C}{P}\right)^{3}}\qquad\boxed{L_{10h}=\frac{10^6}{60\,n}\,L_{10}}$$
$C$ charge dynamique de base (catalogue), $P$ charge dynamique équivalente, $n$ en tr/min, $L_{10h}$ en heures. Pour roulements à rouleaux l'exposant est $10/3$ (Complément, non traité en série). Autres fiabilités (p. 42) : $L_5=0.62L_{10}$ (95 %), $L_4=0.53L_{10}$, $L_3=0.44L_{10}$, $L_2=0.33L_{10}$, $L_1=0.21L_{10}$ (99 %).
- **Charges équivalentes** (p. 43-45), $F_r$ charge radiale (au centre de pivotement), $F_a$ charge axiale :

| Roulement | Statique $P_0$ | Dynamique $P$ |
|---|---|---|
| Gorges profondes (p. 43) | $0.6F_r+0.5F_a$ si $\ge F_r$, sinon $F_r$ | $F_a/F_r>e$ : $XF_r+YF_a$ ; sinon $F_r$ ($e,X,Y$ du catalogue, fonction de $f_0F_a/C_0$) |
| Contact oblique **individuel** (p. 44) | $0.5F_r+0.26F_a$ si $\ge F_r$, sinon $F_r$ | $F_a/F_r>1.14$ : $0.35F_r+0.57F_a$ ; sinon $F_r$ |
| **Paire** à contact oblique, O ou X (p. 45) | $P_{0,paire}=F_r+0.52F_a$, $C_{0,paire}=2C_0$ | $F_a/F_r>1.14$ : $0.57F_r+0.93F_a$ ; sinon $F_r+0.55F_a$ ; $C_{paire}=1.62\,C$ |

Un roulement à contact oblique **individuel** : les forces ne passent pas au centre du roulement, mais au centre de pivotement (décalé de $a$ vers l'extérieur). $F_a$ vient de la méthode SKF (coefficient $R$, tableau des cas 1a, 1b...).

## Méthodes

> [!abstract] 1. Concevoir un montage précontraint à jeu nul (TE18 Ex 4, Ex 15.1)
> 1. Pas de jeu et frottement interdit : **deux** roulements en **opposition**, précontrainte **élastique** (la géométrique est plus rigide mais impose un frottement élevé et mal contrôlé).
> 2. Rotulage demandé : rapprocher au maximum les centres de pivotement : montage en **X**.
> 3. Direction de la charge par rapport aux bagues : fixe sur extérieures (biellette), tournante sur intérieures : intérieures **serrées**, extérieures **avec jeu**.
> 4. Le ressort agit sur une bague **extérieure** (la seule à jeu) ; au moins une bague extérieure doit être libre axialement.
> 5. Verrouiller les bagues intérieures par obstacle (épaulement, bague d'arrêt).

> [!abstract] 2. Durée de vie $L_{10}$ d'un arbre (Ex 15.2, 15.3a-c)
> 1. Statique de l'arbre : $F_r$ et $F_a$ sur le roulement le plus chargé (en prenant le centre de pivotement pour les roulements obliques).
> 2. Rapport $F_a/F_r$ contre $e$ (ou 1.14) ; formule de $P$ du tableau.
> 3. $L_{10}=(C/P)^3$ puis $L_{10h}=10^6L_{10}/(60n)$.
> 4. Un seul des deux roulements limite la vie : le plus chargé.

> [!abstract] 3. Ajustements et jeu radial (Ex 15.3d-i)
> 1. Quelle bague voit tourner la charge ? Cette bague est serrée (k5, js5, g6...), l'autre avec jeu (H7).
> 2. Jeu théorique de chaque ajustement à partir des écarts (arbre et alésage, tolérance du roulement).
> 3. Réduction du jeu interne : $\Delta r=\Delta_1f_1+\Delta_2f_2$ ($\Delta_k$ serrage théorique, $f_k$ lu sur le diagramme en fonction de $d/D$) ; jeu interne résiduel $=\max(j_{int}-\Delta r,\ 0)$ (jamais négatif, sinon usure prématurée).
> 4. Jeu total $=$ jeu extérieur max $+$ jeu intérieur max $+$ jeu interne résiduel max (min : avec les valeurs minimales).

## Exemples

> [!example] 1. TE18 Ex 4 = Ex 15.1 : montage de roulements à billes (manivelle-bielle)
> Énoncé reconstitué : arbre (manivelle) dans une bielle ; pas de jeu, frottement interdit, rotulage demandé ; précharge géométrique interdite.
> Solution du professeur : (a) l'absence de jeu vient d'un rattrapage par précontrainte ; (b) frottement interdit : deux roulements montés **en opposition** ; (c) rotulage : rapprocher (idéalement faire coïncider) les centres de pivotement : montage en **X** ; (d) la force bielle-manivelle est toujours alignée avec l'axe de la bielle : la charge est **fixe** sur les bagues extérieures et **tournante** sur les intérieures : ajustement **serré** pour les bagues intérieures ; (e) l'élément élastique agit donc seulement sur les bagues extérieures ; (f) ajustement avec jeu pour les bagues extérieures (montage), mais au moins une doit être libre axialement sous le ressort ; (g) bagues intérieures bloquées par épaulements sur l'arbre et bagues d'arrêt élastiques ; ressort hélicoïdal ou rondelles élastiques ; couvercle vissé sur la bielle. Rappel : pour des gorges profondes, $\alpha$ de $4^\circ$ à $10^\circ$ selon le jeu interne.

> [!example] 2. Ex 15.3a : durée de vie d'un roulement à gorges profondes
> Données reconstituées : $F=100$ N à $\alpha=45^\circ$ de l'axe, bras de levier $\ell_b/\ell_a=100/80$, $n=5000$ tr/min ; catalogue : $C=5.4$ kN, $C_0=2.36$ kN, $f_0=13$.
> $F_a=F\cos\alpha=70.7$ N, $F_r=\dfrac{\ell_b}{\ell_a}F\sin\alpha=88.4$ N ; $f_0F_a/C_0=0.39\approx0.4\Rightarrow e=0.22$, $X=0.56$, $Y=1.99$. $F_a/F_r=0.8>e$ : $P=XF_r+YF_a=190.2$ N.
> $L_{10}=(5400/190.2)^3=22\,881$ millions de tours, $L_{10h}=10^6L_{10}/(60\cdot5000)=76\,269$ h $\approx8.7$ ans.

> [!example] 3. Ex 15.3b et 15.3c : paire de contact oblique, puis deux roulements séparés (mêmes forces)
> **Paire** ($C=7.61$ kN, $C_{paire}=1.62\,C=12.33$ kN) : $F_a/F_r=0.8<1.14\Rightarrow P=F_r+0.55F_a=127.3$ N ; $L_{10}=(12328/127.3)^3=908\,712$ M tours, $L_{10h}=3.03\cdot10^6$ h $=345.8$ ans.
> **Deux roulements individuels** (a = 14 mm, B = 10 mm, longueurs corrigées $\ell_a'=\ell_a-B+2a=98$, $\ell_b'=\ell_b-B/2+a=109$ mm) : $F_{rA}=F\sin\alpha\,(\ell_b'-\ell_a')/\ell_a'=7.9$ N, $F_{rB}=F\sin\alpha\,\ell_b'/\ell_a'=78.6$ N, $K_a=F\cos\alpha=70.7$ N ; $K_a/C=0.0093\Rightarrow R\approx0.92$ ; $K_a\ge R(F_{rB}-F_{rA})$ : cas 1b : $F_{aA}=RF_{rA}=7.3$ N, $F_{aB}=F_{aA}+K_a=78.0$ N ; $F_{aB}/F_{rB}=0.99\le1.14\Rightarrow P=F_{rB}$ ; $L_{10}=(7610/78.6)^3=905\,936$ M tours, $344.7$ ans.
> Le roulement oblique est **individuel** : on corrige les distances par le décalage $a$ du centre de pivotement.

> [!example] 4. Ex 15.2 : rotor avec balourd (données reconstituées)
> De la solution : $m=4$ kg ($mg=39.24$ N), $n=15\,000$ tr/min, excentricité $r=0.05$ mm. Force centrifuge $F_c=mr\omega^2=\dfrac{\pi^2}{900}mrn^2=493.5$ N. Équilibre des moments autour du roulement à gorges profondes : $F_r(L-B/2+a)-F_c\,L/2-mgr=0\Rightarrow F_r=232.1$ N (le terme $mgr$ est négligeable). $F_{a,tot}=mg=39.24$ N (pire cas : tout l'axial sur le roulement oblique), $F_a/F_r=0.17<1.14\Rightarrow P=F_r$. $L_{10}=(C/P)^3=27\,660$ M tours, soit $C\approx7.0$ kN (déduit), $L_{10h}=30\,733$ h $=3.5$ ans.
> Q4 : charge tournante sur la bague intérieure, donc intérieure **serrée**, extérieure avec jeu ; le ressort agit sur la bague à jeu (extérieure) ; pour un montage en **O**, il pousse la bague extérieure du roulement à gorges profondes vers le haut.

> [!example] 5. Ex 15.3d : calcul du jeu radial, deux roulements à billes
> Bague intérieure : charge tournante, serrée (js5 : $\pm2.5$ µm ; bague $-8$ à $0$ µm) ; extérieure : charge fixe, H7 ($0$ à $+18$) : jeu extérieur max $j_2=18+8=26$ µm, min 0.
> $\Delta_1$ max $=10.5$ µm, $\Delta_2=0$, $f_1=0.78$ ($d/D=0.46$) : $\Delta r_{max}=8.2$ µm. Jeu interne normal $2$ à $13$ µm : résiduel min $=\max(2-8.2,0)=0$ (la perte de jeu annonce une usure prématurée), max $=13$. Jeu radial total : min $0$ ; max $=26+2.5+13=41.5$ µm (le même à gauche et à droite).

## Réflexes QCM

| Si... | alors... |
|---|---|
| $P$ ×2 | $L_{10}$ ÷8 (exposant 3) |
| $n$ ×2 | $L_{10}$ (en tours) inchangé ; $L_{10h}$ ÷2 |
| $C$ ×2 | $L_{10}$ ×8 |
| $\alpha\uparrow$ | meilleur en axial, moins bon en radial |
| distance entre pivots $\uparrow$ (O) | rigidité angulaire $\uparrow$, rotulage $\downarrow$ |

- Charge fixe sur la bague : bague avec jeu possible ; charge tournante : bague **serrée**.
- Précharge : $\uparrow$ rigidité, $\uparrow$ frottement, $\uparrow$ usure.
- Type I (géométrique) : raideur $\approx C_A+C_B$ jusqu'au décollement $K_a=F_0(1+C_A/C_B)$ ; type II (ressort) : $\approx$ un seul roulement, 2 fois plus mou.
- Un roulement à contact oblique reprend l'axial dans **un seul** sens : il en faut **deux** en opposition.
- Faux : « la précharge diminue le frottement » ; « O rapproche les pivots » (c'est X).

## À mettre sur le formulaire

- $L_{10}=(C/P)^3$ ; $L_{10h}=10^6L_{10}/(60n)$ ; $S_0=C_0/P_0$.
- $P=XF_r+YF_a$ si $F_a/F_r>e$, sinon $P=F_r$ ; contact oblique : $0.35F_r+0.57F_a$ ($F_a/F_r>1.14$) ; paire : $0.57F_r+0.93F_a$ ou $F_r+0.55F_a$, $C_{paire}=1.62C$.
- $K_a=F_0(1+C_A/C_B)$ ; $M=\mu Pd/2$.
- $\Delta r=\Delta_1f_1+\Delta_2f_2$ ; jeu interne résiduel $\ge0$.

> [!warning] Pièges
> - O = pivots **éloignés** (rigide en flexion), X = pivots **rapprochés** (rotulage possible) ; ne pas les inverser.
> - Le serrage va sur la bague qui voit la charge **tourner**, pas sur celle qui tourne.
> - $L_{10}$ en millions de tours, pas en heures ; $n$ en tr/min dans $60n$.
> - Roulement à contact oblique seul : calculer avec le centre de pivotement ; paire : formule de paire ($C_{paire}=1.62C$, pas $2C$).
> - Dans les solutions, « $j_{1,min}$ » désigne le serrage **minimal** (le moins serré) et « $j_{1,max}$ » le serrage maximal, avec le signe du jeu (négatif pour un serrage).
> - Le ressort de précharge ne s'appuie pas sur une bague serrée.
> - Le numéro imprimé des slides est décalé de 2 par rapport au PDF à partir de la p. 43 (« voir p. 41 à 43 » = PDF p. 43-45).

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| *15.1* | Montage de roulements à billes (= TE18 Ex 4) | O/X, précharge élastique, charge tournante, ajustements | *optionnel* (chapitre hors programme 2026) |
| *15.2* | Rotor avec balourd | $F_c=493.5$ N, $F_r=232.1$ N, $L_{10}=27\,660$ M tr, $30\,733$ h | *optionnel* |
| *15.3a* | Durée de vie, gorges profondes | $P=190.2$ N, $L_{10h}=76\,269$ h | *optionnel* |
| *15.3b* | Durée de vie, paire à contact oblique | $P=127.3$ N, $L_{10h}=3.03\cdot10^6$ h | *optionnel* |
| *15.3c* | Deux roulements à contact oblique séparés | $F_{rB}=78.6$ N, $F_{aB}=78.0$ N, $344.7$ ans | *optionnel* |
| *15.3d* | Ajustements, jeu radial (2 gorges profondes) | jeu $0$ à $41.5$ µm | *optionnel* |
| *15.3e-i* | Même type, avec rouleaux, paires en X et O, douilles | jeux $0$ à $80.2$ µm (e), $0$ à $40$ µm (f, g, i), $0$ à $28$ µm (h) ; forces radiales selon la statique | *optionnel* |

## Liens
- [[16_Ressorts_Oscillateurs]] : raideurs de ressorts en série ou parallèle (précharge).
- [[18_Guidages_Flexibles_Cinematique]] : degrés de liberté du roulement.
- [[22_Engrenages_Developpante]] : les engrenages sont portés par des roulements.
- [[_MICRO-200]]
