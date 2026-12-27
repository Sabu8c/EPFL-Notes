---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [11]
source: ["Flex_1_INTRO_2021.pdf", "Flex_2_IDEAL_KINEMATICS_2024.pdf", "SOL_GUIF.pdf", "SOL_TE26_light.pdf", "SOL_TE18.pdf"]
tags: [cinematique, degres-de-liberte, mobilite, grubler, hyperstatisme, structures-articulees, liaisons, guidages-flexibles]
---
# 17 — Cinématique des structures articulées : DOF, mobilité de Grübler, hyperstatisme

> [!info] Scope
> Prof. Henein, semaine 11. Slides `Flex_1_INTRO_2021.pdf` p. 1-23 (introduction aux mécanismes flexibles, traitée brièvement) et `Flex_2_IDEAL_KINEMATICS_2024.pdf` p. 1-32 (cinématique des articulations idéales). Les numéros de page sont ceux du **PDF** (le numéro imprimé sur la slide est décalé de 1).
> Série 11 (GUIF) : exercice 11.1 en entier. Examen du 19 janvier 2026, partie 2, exercice 1. Notation aussi vue à l'examen 2018 (ex. 1).
> Prérequis : [[12_Lames_Flexibles_Raideurs]] (la lame comme ressort), [[13_Poutres_Hyperstatiques]] (hyperstatique = trop de liaisons, même idée). Suite : [[18_Guidages_Flexibles_Cinematique]] (la notation $x_1$, $y^{Fp}$ appliquée à des guidages flexibles réels).
> Exclu de l'examen : technologies de fabrication des flexures (Flex_1 p. 6, EDM, DRIE, laser, fabrication additive). Aucune autre remarque d'exclusion dans ces slides.
> Les slides d'exemples (Flex_2 p. 19-23) sont des **questions sans réponse** ; les réponses sont en p. 28-32. La slide p. 25 (Peaucellier) n'a pas de corrigé : il est calculé ici.

## Intuition

> [!tip] DOF se regarde, M se compte
> Le **DOF** (*degree of freedom*) est le nombre de mouvements indépendants que le mécanisme peut **réellement** faire. On le trouve **en regardant** le dessin et en imaginant ce qui bouge. La **mobilité $M$** de Grübler est un **calcul** : on compte les liberté des articulations et on retire 6 équations par boucle fermée. $M$ suppose que toutes les équations sont indépendantes. Quand ce n'est pas vrai, $M$ se trompe, et l'écart $DOH=DOF-M$ mesure exactement l'erreur.

> [!tip] Le banc à 3 pieds, la table à 4 pieds
> Trois pieds posent toujours : le banc est stable, aucun pied n'est de trop. Quatre pieds : trois suffisent déjà à fixer la hauteur et les deux basculements, le quatrième est **en trop**. Si le sol est un peu bosselé, la table boite ou se contraint. C'est l'**hyperstatisme** : une liaison redondante, qui ne change pas la liberté mais qui rend la pièce sensible aux erreurs de forme.

> [!tip] Une boucle fermée = 6 équations
> Chaque fois qu'on referme une chaîne de segments sur elle-même, on impose que la position d'arrivée coïncide avec celle de départ : 6 équations en 3D (3 en 2D). Chaque boucle retire donc 6 (ou 3) à la somme des libertés des articulations. D'où $M=\sum d_i-6b$.

> [!tip] Une tige à rotules tourne sur elle-même
> Une barre avec une rotule à chaque bout peut tourner autour de son propre axe sans rien changer au reste : c'est un **DOF interne**. Il compte dans le DOF et dans $M$, mais personne ne peut le piloter depuis l'extérieur. Le DOF **externe** est celui de l'effecteur ($DOS$), le DOF interne est tout le reste.

> [!tip] Le même mécanisme plan est hyperstatique en 3D
> Un parallélogramme articulé à 4 pivots : en 2D il a 1 DOF et $M=1$, tout va bien. Compté en 3D, $M=-2$ : une mobilité négative, impossible. Cela veut dire que les 4 axes de pivot doivent être **parfaitement parallèles**, sinon le mécanisme se coince. C'est de l'hyperstatisme (DOH = 3), le prix de la précision de montage.

> [!tip] Liaison flexible = liaison idéale en version monolithique
> Une lame mince remplace un pivot ou une glissière : pas de frottement, pas de jeu, pas d'usure. En contrepartie, la lame est une liaison **imparfaite** (elle libère 3 DOF au lieu de 1 et bloque les autres par sa raideur). C'est pourquoi le cours de cinématique introduit une notation qui distingue « libre », « libre avec mouvement parasite », « bloqué une fois », « bloqué deux fois »...

## Définitions & formules

### Introduction aux mécanismes flexibles (Flex_1 p. 1-23)
Slide courte, à lire une fois. Contenu :
- **Lame (blade)**, p. 2 : $L\gg b\gg h$ (longueur $l$ ou $L$, largeur $b$, épaisseur $h$). Axes du cours : $x$ selon l'épaisseur $h$, $y$ selon la largeur $b$, $z$ selon la longueur (la force axiale $P$ de la slide p. 3 est selon $z$).
- **DOF de la lame**, p. 3 :

| Mouvement | Raideur | DOF |
|---|---|---|
| translation $x$ (flexion, dans l'épaisseur) | faible | **libre** (*free*) |
| translation $y$ (dans le plan de la lame, sens de la largeur) | forte | bloqué |
| translation $z$ (axiale) | forte | bloqué |
| rotation $x$ (dans le plan de la lame) | forte | bloqué |
| rotation $y$ (flexion, moment d'axe $y$) | faible | **libre** |
| rotation $z$ (torsion de la lame) | faible | **libre** |

  Résumé : une lame libère **3 DOF** ($x$, $ry$, $rz$) et en bloque 3. C'est le joint $L_3^3$ de la section suivante.
- **Joints idéaux et leur équivalent flexible**, p. 4-5 : glissière (*prismatic*) ↔ guidage à lames parallèles ; pivot (*revolute*) ↔ pivot à lames croisées ; robot Delta ↔ robot Delta-cube monolithique (p. 5 et 9). Voir [[Flex_1_INTRO_2021.pdf#page=4|slide p. 4]] pour les dessins.
- **Avantages**, p. 7 : pas de frottement de contact (rendement élevé, pas de lubrification, pas d'usure, pas de particules) ; monolithique (pas d'assemblage, moins de pièces) ; précision et répétabilité du mouvement ; compatible avec environnements extrêmes (vide, cryogénie, hautes températures, radiations) ; miniaturisable ; stockage d'énergie.
- **Défis**, p. 7 : course limitée ; force de rappel élastique ; encombrement (rapport longueur de flexure sur course) ; **mouvement parasite** ; raideur de support ; outils de dimensionnement analytiques ; fabrication et tolérances.
- **Besoins nouveaux**, p. 6 : précision nanométrique, environnements extrêmes (vide, cryogénie, espace), longue durée de vie, mécanismes simplifiés, haut rendement, microsystèmes. Les technologies de fabrication de la p. 6 sont exclues.
- **Applications**, p. 8-23 (une ligne chacune) :
  - robotique : Delta-cube pour micro-usinage EDM (p. 9) ;
  - spatial : pivot papillon (*Butterfly Flexure Pivot*, mandat ESA, 2003, p. 10) ;
  - astrophysique : spectromètre MOSFIRE du télescope Keck, masque à 46 fentes à -150 °C, précision $\pm30\,\mu\mathrm{m}$ (p. 11) ;
  - instruments de laboratoire : micro-balance en silicium, empreinte 9 × 9 mm (p. 12) ; nanoconvertisseur (p. 13-15) ;
  - médtech : capteurs de force triaxiaux in vivo, palpation de la chaîne ossiculaire (p. 16), dispositif de ponction chirurgicale à course réglable (p. 17) ;
  - horlogerie : oscillateurs à pivots flexibles (p. 18-21, Genequand, Zenith Defy Lab, Ulysse Nardin Freak NeXt, Frédérique Constant Slimline ; Co-RCC, RDCO, TRIVOT, $f=16\,\mathrm{Hz}$), oscillateurs flexibles à 2 DOF (p. 22), ancre flexible, correcteur d'isochronisme, réglage de fuseau horaire (p. 23).
- **Nanoconvertisseur** (p. 14-15) : transducteur monolithique à rapport de réduction **constant 1:100**, étages entrée / intermédiaire / sortie reliés par une lame de conversion. L'étage intermédiaire se déplace de $x_1\simeq x$ avec un mouvement parasite $y_1=-\dfrac{3x_1^2}{5L}$ ; la lame de conversion de forme parabolique, décalée de $x_0$, donne
$$y=\frac{3(x+x_0)^2}{5L}-\frac{3x^2}{5L}=\frac{6x_0}{5L}\,x+\frac{3x_0^2}{5L}\quad\Rightarrow\quad \boxed{i=\frac{x}{y}=\frac{5L}{6x_0}}$$
  Vérifié par développement : $(x+x_0)^2-x^2=2xx_0+x_0^2$. Le terme en $x^2$ s'annule, la sortie est **linéaire** en $x$. (Complément) Pour $i=100$ : $x_0=5L/600=L/120$. Le terme $3x^2/(5L)$ est le mouvement parasite d'un guidage à deux lames parallèles de longueur $L$ (voir [[18_Guidages_Flexibles_Cinematique]]).

### Notions de base : DOF, DOS, M, DOH (Flex_2 p. 2, 26)
- **DOF d'une articulation (joint)** : nombre de variables indépendantes qui définissent la position relative des deux segments qu'elle relie.
- **DOF d'une structure articulée** : nombre de variables indépendantes qui définissent la position de **tous** les segments. On le compte en supposant la géométrie **idéale** : les problèmes d'hyperstatisme ne sont pas pris en compte, les singularités sont ignorées.
- **DOS** (*degree of spatiality*) d'un segment : DOF d'un solide rigide attaché à la base fixe par une ou plusieurs chaînes de segments et d'articulations. $0\le DOS\le 6$.
- **$M$** : mobilité de Grübler = somme des DOF des articulations moins 6 fois le nombre de boucles fermées.
- **DOH** (*degree of hyperstaticity*) :
$$\boxed{DOH=DOF-M}$$

### DOF des articulations idéales (Flex_2 p. 3-4)
| Articulation | DOF | Mouvements |
|---|---|---|
| pivot (*revolute*) | 1 | 1 rotation |
| glissière (*prismatic*) | 1 | 1 translation |
| cardan (*universal*) | 2 | 2 rotations |
| rotule (*ball*) | 3 | 3 rotations |

Table normalisée NF EN 23952 / ISO 3952-1 (p. 4), translations + rotations = DOF :

| Liaison | T | R | DOF | | Liaison | T | R | DOF |
|---|---|---|---|---|---|---|---|---|
| encastrement | 0 | 0 | 0 | | rotule | 0 | 3 | 3 |
| pivot | 0 | 1 | 1 | | appui plan | 2 | 1 | 3 |
| glissière | 1 | 0 | 1 | | linéaire rectiligne | 2 | 2 | 4 |
| hélicoïdale | 1 (couplée) | 1 | 1 | | linéaire annulaire (sphère-cylindre) | 1 | 3 | 4 |
| pivot glissant | 1 | 1 | 2 | | ponctuelle (sphère-plan) | 2 | 3 | 5 |
| sphérique à doigt | 0 | 2 | 2 | | | | | |

Hélicoïdale : translation et rotation sont **liées** par le pas, donc 1 seul DOF. En 2D, les joints courants sont le pivot (1), la glissière (1) et l'appui « 2 DOF » (rouleau : translation + rotation, slide p. 13).

### DOF d'une articulation flexible et notation (Flex_2 p. 5-6)
Les flexures élémentaires sont des « articulations » avec **plusieurs** DOF (p. 5). Notation $X_{\text{Ground}}^{\text{Freedom}}$ : indice bas = DOF **bloqués** (*Ground*), indice haut = DOF **libres** (*Freedom*), leur somme vaut toujours 6.

| Flexure | Nom | DOF libres | Notation |
|---|---|---|---|
| lame | *leaf spring* | 3 | $L_3^3$ |
| tige | *rod* | 5 | $R_1^5$ (seule la translation axiale est bloquée) |
| lame en coin | *corner-blade* | 5 | $C_1^5$ |
| soufflet | *bellows* | 5 | $B_1^5$ |

Hypothèses de la p. 5 : toutes les charges sont inférieures aux charges critiques (**pas de flambage**), loi de Hooke et théorie classique des poutres.

**Notation des DOF** (p. 6), pour un mécanisme complet :
- $x,y,z$ : translations selon les axes ; $rx,ry,rz$ : rotations autour d'axes parallèles aux axes.
- Exposant (mouvement **possible**) : $^F$ libre (*free*), ex. $x^F$ translation rectiligne pure selon $x$ ; $^{Fp}$ libre **avec mouvement parasite** ; $^{LF}$ libre **localement** (*local freedom*, « libre de vibrer » : contraintes élevées et raideur qui augmente beaucoup pour les grandes courses) ; $^{LFp}$ libre localement avec mouvement parasite.
- Indice (mouvement **bloqué**) : $_1$ bloqué une fois ; $_2$ bloqué deux fois, donc **DOH = 1** ; $_3$ bloqué trois fois, **DOH = 2** ; $_n$ bloqué $n$ fois, DOH $=n-1$ (rappel de l'examen 2018).
- Pour chaque direction on écrit **une** des lettres libre (`_`, F, Fp, LF, LFp) ou un nombre de blocages (1, 2, 3...). Le DOF de la structure = nombre de $F$, $Fp$, $LF$, $LFp$. Le DOH = somme des $(n-1)$ sur les directions bloquées.

> [!example] Application directe : TE18 ex. 1 (rappel de notation)
> Bloc A, DOF $x^{Fp}\,y_1\,z_1\,rx_1\,ry_1\,rz_1$ (donnée de l'énoncé, retrouvée dans la solution). Un seul exposant $F$ : $DOF=1$, mouvement libre en translation selon $x$ accompagné d'un mouvement parasite selon $y$. Structure : une lame ($d=3$, joint $L_3^3$) et deux tiges ($d=5$ chacune) entre le bâti et le bloc A, soit $n=2$ segments, $k=3$ articulations, $b=2$ boucles. $M=3+5+5-2\cdot6=1$, $DOH=DOF-M=0$. Vérifié par script.

### DOS d'un segment, DOF externes et internes (Flex_2 p. 7-9)
**DOF d'une structure** (p. 7) : mêmes quatre exemples que p. 18.

**DOS** (p. 8) : DOF d'un segment par rapport à la base, par la chaîne qui le porte. Sur le parallélogramme (pivots) : les deux barres ont $DOS=1$, le plateau $DOS=1$. Si une barre est remplacée par une tige à pivots, la tige a $DOS=2$ (elle balance et tourne sur elle-même). Avec deux tiges suspendues, chaque tige a $DOS=3$ et le plateau $DOS=4$ (deux tiges bloquent chacune 1 des 6 mouvements du plateau d'après l'exemple, le plateau reste à 4 DOS).

**DOF externes et internes** (p. 9, pour une structure avec **effecteur**) :
$$\boxed{DOF_{ext}=DOS_{effecteur}}\qquad\boxed{DOF_{int}=DOF-DOF_{ext}}$$
- Externe : ce qu'on peut **piloter** depuis l'extérieur pour déplacer l'effecteur.
- Interne : mouvements propres de segments, sans effet sur l'effecteur. Exemple typique : la **rotation d'une tige autour de son axe**.
- Exemples de la p. 9 : parallélogramme ($DOF=1$, $DOF_{ext}=1$, $DOF_{int}=0$) ; parallélogramme dont une barre devient une tige à rotules ($DOF=2$, $DOF_{ext}=1$, $DOF_{int}=1$).

### Mobilité de Grübler : démonstration en trois étapes (Flex_2 p. 10-12)
Idée : on part de segments libres (6 DOF chacun), chaque articulation retire les DOF qu'elle **bloque**, et chaque boucle ferme le circuit.

1. **1 segment libre** : $M=6$. $n$ segments libres : $M=6n$.
2. **$n$ segments, 1 articulation de $d_i$ DOF libres** : elle bloque $f_i=6-d_i$ mouvements, donc $M=6n-(6-d_i)$.
3. **$n$ segments, $k$ articulations** : $M=6n-\sum_{i=1}^{k}(6-d_i)=6n-6k+\sum d_i$.
4. **Si un segment est fixé** (la base) : il ne bouge pas, on retire 6 : $M=6n-6k+\sum d_i-6$. **Ici $n$ compte la base.** Forme équivalente : $M=6(n-1)-\sum_i(6-d_i)$ (les $n-1$ segments mobiles, moins les blocages).
5. **Boucles fermées** : $b=k-n+1$ (théorème d'Euler, graphe connexe : arêtes moins sommets plus 1). Alors
$$M=\sum d_i-6(k-n+1)\quad\Longrightarrow\quad\boxed{M_{3D}=\sum_{i=1}^{k}d_i-6\,b}\qquad\boxed{M_{2D}=\sum_{i=1}^{k}d_i-3\,b}$$
avec $b=k-n+1$, $n$ **base comprise**, $k$ articulations, $d_i$ DOF libres de l'articulation $i$, $b$ nombre de boucles indépendantes. En 2D chaque segment libre a 3 DOF (2 translations + 1 rotation) donc le 6 devient 3 : $M_{2D}=3(n-1)-\sum(3-d_i)=\sum d_i-3b$.

> [!warning] Source : notation et libellé
> Les slides p. 10-11 notent le nombre de segments $m$ au début (« $M=6.m$ ») puis $n$ à partir de la p. 11 : c'est le même nombre. Les slides p. 10-11 écrivent aussi $f_i=6-d_i$ pour les DOF **bloqués**.

### Comment compter $n$, $k$, $b$ sans se tromper (Complément à partir des slides)
| Règle | Pourquoi |
|---|---|
| **$n$ inclut la base** (le bâti fixe compte 1) | la démonstration retire 6 pour la base fixe : sans elle, la formule est fausse |
| Une pièce rigide, même compliquée (disque, plateau, bras en L), compte **1 seul segment** | tous ses points bougent ensemble |
| Un segment qui porte plusieurs articulations compte **1 fois** | on compte des segments, pas des articulations |
| Une articulation partagée par **3 segments** compte pour **2** articulations ; par $s$ segments, $s-1$ | un pivot où se rejoignent 3 barres = 2 pivots empilés. C'est la remarque de la slide Peaucellier : « O, A, B, C sont des pivots doubles, donc à 2 DDL » (p. 25) |
| Une glissière ou un pivot dessiné **entre une tige et le bâti** compte **une** articulation | on compte une fois chaque contact entre deux segments |
| Une articulation à plusieurs DOF (cardan 2, rotule 3, appui plan 3...) est **une** articulation avec $d_i$ = son nombre de DOF | $\sum d_i$ additionne les DOF, pas le nombre d'articulations |
| $b=k-n+1$ : vérifier avec le dessin (nombre de « fenêtres » fermées d'un mécanisme plan) | contrôle rapide |
| Mécanisme parallèle à $c$ chaînes entre la base et l'effecteur : $b=c-1$ | chaque chaîne supplémentaire ferme une boucle (3 jambes : $b=2$ ; 4 jambes : $b=3$) |
| Une **tige à rotule** à chaque bout est un segment à 2 articulations de 3 DOF : sa rotation propre est dans $M$ | c'est le DOF interne |

Recette : (1) numéroter les segments, base = 0 ; (2) lister les articulations une par une avec leur $d_i$ ; (3) $n$, $k$, $b=k-n+1$ ; (4) $M=\sum d_i-6b$ (ou $3b$ en 2D) ; (5) **DOF à vue** ; (6) $DOH=DOF-M$.

### DOF, $M$ et DOH : pourquoi $M$ seul peut se tromper (Flex_2 p. 13-18)
$M$ est un **calcul** qui suppose les équations de boucle indépendantes. Le **DOF** est un fait géométrique. Ils coïncident quand tout est bien conditionné, sinon la différence est le DOH :
- $M=DOF$ : $DOH=0$, structure **isostatique** (la bonne quantité de liaisons).
- $M<DOF$ : $DOH>0$, **hyperstatique** : il y a des liaisons redondantes que $M$ compte comme indépendantes, donc $M$ **sous-estime** le DOF. $M$ peut même être **négatif** alors que le DOF vaut au moins 0 : une mobilité négative ne veut pas dire « le mécanisme est bloqué », elle veut dire « il est très hyperstatique ».
- Dans la convention du cours $DOH\ge0$ (un DOH négatif ne se présente pas : s'il apparaissait, on aurait mal compté).

**Tableau des trois pieds / quatre pieds** (p. 13, un solide posé sur le sol par $N$ pieds, chaque pied est un appui ponctuel « 5 DOF », 3D, $n=2$ segments : sol et corps, $k=N$ articulations, $b=N-1$) :

| $N$ pieds | $b$ | $\sum d_i$ | $M=5N-6(N-1)=6-N$ | DOF (à vue) | DOH |
|---|---|---|---|---|---|
| 1 | 0 | 5 | 5 | 5 | 0 |
| 2 | 1 | 10 | 4 | 4 | 0 |
| **3** (trépied, p. 13) | **2** | 15 | **3** | **3** | **0** |
| **4** (table, p. 13) | **3** | 20 | **2** | **3** | **1** |
| 5 | 4 | 25 | 1 | 3 | 2 |
| 6 | 5 | 30 | 0 | 3 | 3 |

Lecture : le DOF vaut 3 dès qu'il y a 3 pieds non alignés : le corps glisse sur le sol ($x^F$, $y^F$, $rz^F$ en prenant $z$ vertical) et ses 3 autres mouvements ($z$, $rx$, $ry$) sont bloqués. Tout pied supplémentaire ne bloque **rien de plus** mais $M$ le compte : DOH $=N-3$. Avec 4 pieds la notation est $x^F y^F rz^F\,z_1\,rx_1\,ry_2$ (4 appuis, 3 effets, une redondance en rotation, DOH = 1) (Complément). **$M$ passe de 3 à 2 alors que le DOF reste 3** : voilà pourquoi $M$ seul est faux.

**Poutre sur appuis en 2D** (p. 13, chaque appui est un « joint à 2 DOF » : translation + rotation) :
- 2 appuis : $n=2$, $k=2$, $b=1$, $M=2+2-3=1$, DOF = 1 (la poutre translate), DOH = 0.
- 3 appuis : $n=2$, $k=3$, $b=2$, $M=6-6=0$, DOF = 1, DOH = 1.

**Mobilité négative** : voir parallélogramme 3D, $M=-2$, DOF = 1, DOH = 3 (p. 18) : $M<0$ ne veut jamais dire DOF $<0$.

### Causes de l'hyperstatisme (Flex_2 p. 14-16, notation $x_1$, $rz_2$)
Idée générale : on bloque **la même chose plusieurs fois**. Chaque contrainte de translation parallèle exerce une force et donc un **moment** sur le solide ; on compte combien d'effets **indépendants** (translation + rotations) les contraintes bloquent. DOH = (nombre de contraintes) - (nombre d'effets indépendants).

| Situation (corps rigide, contraintes de translation selon $x$) | Notation | DOH | Page |
|---|---|---|---|
| 2 points **sur le même axe** parallèle à $x$ : $x$ bloqué deux fois | $x_2$ | 1 | p. 14 |
| 2 contraintes qui bloquent **une même rotation** $rz$ (ex. deux appuis en rotation sur le même axe) | $rz_2$ | 1 | p. 14 |
| 2 points sur **2 axes distincts** : bloquent 1 translation **et** 1 rotation | $x_1\,rz_1$ | 0 | p. 15 |
| 3 points **dans un même plan** parallèle à $x$ : $x$, $rz$ bloqués, la 3<sup>e</sup> est redondante | $x_1\,rz_2$ | 1 | p. 15 |
| 3 points sur **3 axes distincts** (non coplanaires) : bloquent $x$, $ry$ et $rz$ | $x_1\,y^F z^F rx^F\,ry_1\,rz_1$ | 0 | p. 16 |
| 4 points sur 4 axes distincts : 4 contraintes pour 3 effets, hyperstatisme **en rotation** | $x_1\,y^F z^F rx^F\,ry_2\,rz_1$ ou $\dots ry_1\,rz_2$ | 1 | p. 16 |

Règles à retenir :
- **Même ligne d'action** : deux contraintes sur la même ligne bloquent le même mouvement : $x_2$.
- **Deux points sur deux axes distincts** : un couple de forces parallèles bloque une translation **et** une rotation (le bras de levier entre les deux axes bloque la rotation).
- **Trois points dans un plan** : le troisième ne bloque plus rien de neuf, hyperstatique en rotation.
- **Trois points non coplanaires** : isostatique, 3 effets pour 3 contraintes.
- **Quatre points** : toujours un de trop.
- Les indices se **lisent** sur le mécanisme : le DOH vaut $\sum(n-1)$ sur les directions bloquées.

### Conséquences de l'hyperstatisme (Flex_2 p. 17)
Des **imperfections géométriques** (tolérances de fabrication) ou la **dilatation thermique** créent de fortes contraintes dans les articulations et les segments :
- déformation **parasite** des surfaces optiques ;
- **raideur** « de contrainte » (*stress stiffening*) : de l'énergie élastique se charge et se libère, donc la raideur est **peu prévisible** ;
- problèmes au **montage** (on doit forcer) ;
- **fatigue**, durée de vie réduite ;
- fortes contraintes d'origine thermique (dilatation).

D'où la règle de conception : viser $DOH=0$ ou, en flexures, **placer l'hyperstatisme** là où il est inoffensif (symétries, indices $_2$ ou $_3$ qu'on sait calculer), voir [[18_Guidages_Flexibles_Cinematique]].

### Exemples de Grübler : tableau de comptage (Flex_2 p. 18-23, corrigés p. 28-32)
Toutes les lignes ont été **recomptées** (script `17_check.py`). Notation : $\Sigma d$ = somme des DOF des articulations. En 2D : $M=\Sigma d-3b$ ; en 3D : $M=\Sigma d-6b$ avec les mêmes articulations (pivots et glissières à 1 DOF). Un tiret = non demandé par la slide.

| Slide (corrigé) | Mécanisme | $n$ | $k$ | $b$ | $\Sigma d$ | $M_{2D}$ | $M_{3D}$ | DOF | DOH 2D | DOH 3D |
|---|---|---|---|---|---|---|---|---|---|---|
| p. 13 | trépied (appuis 5 DOF) | 2 | 3 | 2 | 15 | - | 3 | 3 | - | 0 |
| p. 13 | table à 4 pieds | 2 | 4 | 3 | 20 | - | 2 | 3 | - | 1 |
| p. 13 | poutre, 2 appuis 2D | 2 | 2 | 1 | 4 | 1 | - | 1 | 0 | - |
| p. 13 | poutre, 3 appuis 2D | 2 | 3 | 2 | 6 | 0 | - | 1 | 1 | - |
| p. 18 | parallélogramme (4 pivots) | 4 | 4 | 1 | 4 | 1 | -2 | 1 | 0 | 3 |
| p. 18 | trapèze (4 pivots) | 4 | 4 | 1 | 4 | 1 | -2 | 1 | 0 | 3 |
| p. 18 | 1 barre à pivots + 1 tige à 2 rotules | 4 | 4 | 1 | 8 | - | 2 | 2 | - | 0 |
| p. 18 | 2 tiges à 2 rotules | 4 | 4 | 1 | 12 | - | 6 | 6 | - | 0 |
| p. 19 (p. 28) | disque + 3 biellettes | 5 | 6 | 2 | 6 | 0 | -6 | 0 | 0 | 6 |
| p. 19 (p. 28) | bloc + 3 chaînes glissière-pivot-pivot | 8 | 9 | 2 | 9 | 3 | -3 | 3 | 0 | 6 |
| p. 20 (p. 29) | train de barres à 13 pivots | 10 | 13 | 4 | 13 | 1 | -11 | 1 | 0 | 12 |
| p. 21 (p. 30) | X à 4 barres | 7 | 8 | 2 | 8 | 2 | -4 | 2 | 0 | 6 |
| p. 21 (p. 30) | X à 4 barres + chaîne de couplage | 12 | 16 | 5 | 16 | 1 | -14 | 1 | 0 | 15 |
| p. 22 (p. 31) | robot Delta | 11 | 15 | 5 | 39 | - | 9 | 9 | - | 0 |
| p. 23 (p. 32) | Tribias | 8 | 9 | 2 | 18 | - | 6 | 6 | - | 0 |
| p. 25 | Peaucellier-Lipkin | 8 | 10 | 3 | 10 | 1 | -8 | 1 | 0 | 9 |

Détail de chaque comptage (ce qu'il faut savoir **justifier** à l'examen) :

- **Parallélogramme et trapèze** (p. 18, deux barres et un plateau, 4 pivots) : $n=4$ (base, 2 barres, plateau), $k=4$, $b=1$. 2D : $M=4-3=1$ = DOF, DOH 0. 3D : $M=4-6=-2$, DOH $=1-(-2)=3$ : les 4 axes doivent être parallèles. Voir [[Flex_2_IDEAL_KINEMATICS_2024.pdf#page=18|slide p. 18]].
- **Pivot + tige** (p. 18, 3<sup>e</sup> dessin) : une barre à pivots (1+1) et une tige à 2 rotules (3+3) : $\Sigma d=8$, $M=8-6=2$. DOF = 2 = 1 externe (le plateau translate) + 1 interne (la tige tourne sur elle-même).
- **Deux tiges** (p. 18, 4<sup>e</sup> dessin) : $\Sigma d=12$, $M=6$. DOF = 6 = 4 externes (DOS du plateau) + 2 internes (une rotation propre par tige).
- **Disque + 3 biellettes** (p. 19, [[Flex_2_IDEAL_KINEMATICS_2024.pdf#page=28|corrigé p. 28]]) : 3 biellettes à 2 pivots entre bâti et disque : $n=1+1+3=5$, $k=6$, $b=2$. 2D : $M=6-6=0$, DOF 0, DOH 0 (le disque est tenu par 3 barres, isostatique). 3D : $M=6-12=-6$, DOH 6.
- **Bloc + 3 chaînes** (p. 19, corrigé p. 28) : chaque chaîne = glissière (bâti-curseur) + pivot (curseur-bielle) + pivot (bielle-bloc), 2 segments par chaîne : $n=1+1+3\times2=8$, $k=3\times3=9$, $b=2$. 2D : $M=9-6=3$, DOF 3 (le bloc a ses 3 mouvements plans, chaque chaîne n'impose que son propre degré). 3D : $M=9-12=-3$, DOH 6. Ce schéma est **le même** que celui de l'examen 2026 ex. 1 (mêmes $n$ et $b$ en ajoutant une chaîne).
- **Train de barres** (p. 20, corrigé p. 29) : 10 segments (base, 4 barres verticales A-B-C-D, grande barre E, pièce en L porteuse de 3 pivots, barre du haut, barre du bas gauche et barre du bas droite reliées par un pivot), 13 pivots, $b=4$. 2D : $M=13-12=1$, DOF 1, DOH 0. 3D : $M=13-24=-11$, DOH 12 (3 $\times$ 4 boucles ajoutées au DOH 2D). La slide ne donne que la 2D.
- **X à 4 barres** (p. 21, corrigé p. 30) : base, 4 barres, **corps central** (où les 4 barres se croisent), plateau supérieur : $n=7$, 8 pivots, $b=2$. $M=8-6=2$ = DOF.
- **X à 4 barres + mécanisme de couplage** (p. 21, version monolithique photographiée à côté) : le même X, plus les deux barres de gauche, la barre verticale gauche à pivots en haut et en bas et les deux liaisons en Z reliant cette barre au corps central : $n=12$, $k=16$, $b=5$. $M=16-15=1$ = DOF. Le couplage retire 1 DOF au X (de 2 à 1) : 5 segments et 8 pivots ajoutés, $3\cdot5-2\cdot8=-1$ (chaque segment plan ajoute 3, chaque pivot retire 2).
- **Delta** (p. 22, [[Flex_2_IDEAL_KINEMATICS_2024.pdf#page=31|corrigé p. 31]]) : base + 3 bras (pivots moteur) + 6 tiges (2 par bras, 2 rotules à chaque tige) + plateau : $n=1+3+6+1=11$. Articulations : 3 pivots + 12 rotules = 15. $\Sigma d=3\cdot1+12\cdot3=39$. $b=15-11+1=5$ (3 chaînes entre base et plateau = 2 boucles, plus 3 boucles formées par les paires de tiges de chaque bras). $M=39-30=9$. DOF = 9 : 3 externes (plateau, $DOS=3$ : 3 translations) + 6 internes (une rotation propre par tige). DOH 0.
- **Tribias** (p. 23, [[Flex_2_IDEAL_KINEMATICS_2024.pdf#page=32|corrigé p. 32]]) : 3 chaînes identiques base-plateau, chacune = guidage plan XY (2 DOF) + rotule (3) + pivot (1) (thèse de Henein, robot Tribias, Pernette 1998), soit 6 DOF par chaîne. $\Sigma d=3\times6=18$, $b=3-1=2$. $M=6\times3-6\times2=18-12=6$. DOF = $DOS_{plateau}=6$ (6 DOF externes, 0 interne), DOH 0. Avec un guidage XY compté comme une articulation, $n=8$ ($1+1+3\times2$), $k=9$.
- **Peaucellier-Lipkin** (p. 25) : voir l'exemple ci-dessous, c'est le mécanisme de l'examen.

> [!warning] Source : slide p. 31 (Delta)
> La slide écrit « $M=13\times3-6\times5=39-30=9$ ». Le résultat 9 est juste, mais « $13\times3$ » ne veut pas dire « 13 articulations de 3 DOF » : il y a 12 rotules (3 DOF) et 3 pivots (1 DOF), soit $12\times3+3\times1=39$. Le produit $13\times3$ est un raccourci de la même valeur numérique 39.

> [!warning] Source : slide p. 18 (3D du parallélogramme)
> Les deux premiers dessins de la p. 18 donnent « 3D : DOF = 1 ; M = -2 ; DOH = 3 ». C'est juste (recomptage : $4-6=-2$). Mais attention : ce n'est vrai que si les 4 pivots sont **idéaux et parallèles** ; avec des axes non parallèles le mécanisme est bloqué (DOF = 0), voir la section « Pièges ».

> [!tip] Relation utile (Complément)
> Si toutes les articulations ont les mêmes $d_i$ en 2D et en 3D (pivots, glissières) et que le DOF est le même, alors
> $$DOH_{3D}=DOH_{2D}+3b.$$
> Contrôle : parallélogramme $0+3=3$ ; disque $0+6$ ; Peaucellier $0+3\cdot3=9$ ; train de barres $0+3\cdot4=12$. Les mécanismes plans sont donc **toujours** très hyperstatiques vus en 3D.

### Récapitulatif officiel (Flex_2 p. 26)
- **DOF** : articulation, structure articulée (nombre de variables indépendantes qui fixent la position de tous les segments).
- **DOS** : DOF d'un solide rigide attaché à la base par une ou plusieurs chaînes.
- **M** : somme des DOF de toutes les articulations moins 6 fois le nombre de boucles.
- **DOH** : $DOH=DOF-M$.
- Squelette humain (p. 24) : image d'illustration (articulations du bras et de la jambe), pas de calcul.

## Méthodes

> [!abstract] 1. Calculer $M$ et DOH d'un mécanisme dessiné (en 2D puis en 3D)
> 1. Numéroter les segments, **base = 0**. Une pièce rigide = 1 segment.
> 2. Lister **toutes** les articulations, noter chaque $d_i$ (un pivot ou une glissière entre deux pièces = une articulation, une articulation à 3 segments = 2).
> 3. $n$, $k$, $b=k-n+1$.
> 4. $M_{2D}=\sum d_i-3b$, $M_{3D}=\sum d_i-6b$.
> 5. Trouver le DOF **à vue** (voir méthode 2).
> 6. $DOH=DOF-M$ pour chaque dimension.
> 7. Contrôle : en 2D si DOH = 0 alors $M=DOF$ ; en 3D les pivots/glissières donnent $DOH_{3D}=DOH_{2D}+3b$.
> Utilisé dans : tous les exemples de Flex_2 p. 18-25, TE26 ex. 1 Q2-Q5, série 11.1 Q1.

> [!abstract] 2. Trouver le DOF à vue
> 1. Fixer la base. Imaginer qu'on **bouge** un segment : que peut-il faire sans que les autres se cassent ?
> 2. Pour un mécanisme à boucle : chaque boucle plane de $n_b$ barres articulées en 4 points est un parallélogramme/trapèze (1 DOF).
> 3. Une tige à rotules a un DOF interne (rotation propre).
> 4. Un solide posé sur des appuis : compter les mouvements bloqués **indépendants** (méthode 4).
> 5. Contrôle : $DOF\ge M$ et $DOF\ge0$.
> Utilisé dans : p. 7, 13, 18-23, TE26 ex. 1 Q1.

> [!abstract] 3. Séparer DOF externes et internes
> 1. Identifier l'**effecteur** (plateau, nacelle, bloc de sortie).
> 2. $DOF_{ext}=DOS_{effecteur}$ : combien de mouvements indépendants a l'effecteur (translations et rotations) ?
> 3. $DOF_{int}=DOF-DOF_{ext}$ : surtout les **rotations propres des tiges à rotules** (1 par tige).
> 4. Contrôle : chaque moteur pilote 1 DOF externe. Nombre de moteurs $=DOF_{ext}$.
> Utilisé dans : p. 8-9, Delta (p. 22), série 11.1 Q3-Q4.

> [!abstract] 4. Trouver le DOH par les contraintes redondantes
> 1. Pour chaque direction ($x,y,z,rx,ry,rz$), compter combien de fois elle est bloquée.
> 2. Écrire la notation : $x_n$ si $n$ blocages (DOH $=n-1$), $x^F$ si libre.
> 3. Pour des contraintes de translation parallèles : 2 points sur le même axe → $x_2$ ; 3 points dans un plan → $x_1rz_2$ ; 4 points sur 4 axes → une rotation doublement bloquée.
> 4. $DOH=\sum(n-1)$. Vérification avec $DOF-M$.
> Utilisé dans : p. 14-16, guidages flexibles ([[18_Guidages_Flexibles_Cinematique]]), TE18 ex. 1 Q4.

> [!abstract] 5. Cinématique de l'examen : de la question à la formule
> Question « DOF ? » : à vue. « Mobilité ? » : $\sum d_i-6b$ ou $3b$. « DOH en 2D ? » : $DOF-M_{2D}$. « DOH en 3D ? » : $DOF-M_{3D}$ (le DOF est le **même** dans les deux, car on le trouve sur le dessin plan). Rédiger : $n$, $k$, $b$, formule, résultat encadré. Pas de points pour un résultat sans comptage.

## Exemples

> [!example] Table à 4 pieds contre trépied (p. 13)
> **Énoncé** : un corps posé sur le sol par $N$ appuis ponctuels (5 DOF chacun). Calculer $M$, DOF, DOH pour $N=3$ et $N=4$.
> **Solution** : $n=2$, $k=N$, $b=N-1$. $M=5N-6(N-1)=6-N$.
> $N=3$ : $M=3$, DOF = 3 (translation $x,y$ et rotation $rz$ sur le sol), DOH = 0.
> $N=4$ : $M=2$, DOF = 3 (le 4<sup>e</sup> pied ne bloque rien de plus), DOH = 1.
> **Moralité** : DOH $=N-3$. $M$ passe de 3 à 2 alors que le mouvement physique est inchangé.

> [!example] Poutre sur 2 ou 3 appuis, 2D (p. 13)
> 2 appuis : $n=2$, $k=2$, $b=1$, $\Sigma d=4$ (appuis à 2 DOF), $M=4-3=1$, DOF 1, DOH 0.
> 3 appuis : $b=2$, $\Sigma d=6$, $M=0$, DOF 1, DOH 1 (la poutre bouge encore en translation si les 3 appuis sont parfaitement alignés, mais c'est un cas hyperstatique : la flèche de la poutre dépend de l'altitude des appuis, comme dans [[13_Poutres_Hyperstatiques]]).

> [!example] Parallélogramme et trapèze, 2D contre 3D (p. 18)
> $n=4$, $k=4$, $b=1$, $\Sigma d=4$.
> 2D : $M=4-3=1$, DOF = 1, DOH = 0.
> 3D : $M=4-6=-2$, DOF = 1, DOH $=1-(-2)=3$.
> Mêmes chiffres pour le trapèze : le calcul de $M$ ne dépend que du **graphe** (nombre de segments, d'articulations) et pas de la forme.

> [!example] Disque + 3 biellettes ; bloc + 3 chaînes (p. 19, corrigé p. 28)
> **Disque** : $n=5$, $k=6$, $b=2$. 2D : $M=6-6=0$, DOF 0, DOH 0. 3D : $M=6-12=-6$, DOH 6.
> **Bloc + 3 chaînes glissière-pivot-pivot** : $n=8$, $k=9$, $b=2$. 2D : $M=9-6=3$, DOF 3, DOH 0. 3D : $M=9-12=-3$, DOH $=3-(-3)=6$.
> Pour le deuxième, à vue : une chaîne glissière-pivot-pivot a 3 DOF, autant qu'un solide libre dans le plan. Elle n'enlève donc **rien** au bloc ($3-3=0$ contrainte par chaîne), qui garde ses 3 mouvements plans ($x$, $y$, $rz$), pilotés par les 3 glissières. Une biellette (pivot-pivot, 2 DOF) enlève au contraire 1 DOF : 3 biellettes bloquent le disque.

> [!example] Train de barres (p. 20, corrigé p. 29)
> 10 segments (base comprise), 13 pivots : $b=13-10+1=4$. 2D : $M=13-12=1$ = DOF, DOH = 0. (3D, Complément : $M=13-24=-11$, DOH = 12.)

> [!example] X à 4 barres et sa version monolithique (p. 21, corrigé p. 30)
> **X simple** : base, 4 barres, corps central, plateau haut : $n=7$, $k=8$, $b=2$, $M=2$ = DOF, DOH 0.
> **X + couplage** : $n=12$, $k=16$, $b=5$, $M=16-15=1$ = DOF, DOH 0. L'ajout du couplage transforme un mécanisme à 2 DOF en un mécanisme à 1 DOF : $\Delta n=5$, $\Delta k=8$, $\Delta M=3\cdot5-2\cdot8=-1$.

> [!example] Delta (p. 22, corrigé p. 31)
> **Énoncé** : robot Delta à 3 bras et 6 tiges parallèles à rotules ; calculer $M$, DOF, DOH et $DOS$ du plateau.
> **Comptage** : $n=11$ (base, 3 bras, 6 tiges, plateau), $k=3$ pivots + 12 rotules $=15$, $b=15-11+1=5$.
> $M=\sum d_i-6b=3\cdot1+12\cdot3-6\cdot5=39-30=9$.
> DOF = 9 : $DOF_{ext}=DOS_{plateau}=3$ (translations $x,y,z$, le plateau garde son orientation, piloté par les 3 moteurs) et $DOF_{int}=9-3=6$ (rotation propre de chacune des 6 tiges).
> DOH $=9-9=0$.

> [!example] Tribias (p. 23, corrigé p. 32)
> 3 chaînes identiques base-plateau, chacune guidage XY (2) + rotule (3) + pivot (1) $=6$ DOF : $\Sigma d=18$, $b=2$.
> $M=6\times3-6\times2=18-12=6$. DOF = $DOS_{plateau}=6$ (3 actionneurs plans XY = 6 moteurs), $DOF_{int}=0$, DOH $=0$.

> [!example] Peaucellier-Lipkin (p. 25, **sans corrigé**, recalculé ici)
> **Données de la slide** : $OA=OC$, $AD=DC=CB=BA$ (losange $ABCD$), $PB=PO$ ($O$ et $P$ sont des pivots sur le bâti) ; alors $D$ suit **exactement une droite**. « $O$, $A$, $B$, $C$ sont des pivots doubles, donc à 2 DDL ».
> **Comptage** : segments : base, $OA$, $OC$, $AB$, $BC$, $CD$, $DA$, $PB$ : $n=8$. Articulations : $O$ (3 segments : base, $OA$, $OC$) compte 2, $A$ (3 segments : $OA$, $AB$, $AD$) compte 2, $C$ (3 segments : $OC$, $CB$, $CD$) compte 2, $B$ (3 segments : $AB$, $CB$, $PB$) compte 2, $D$ compte 1, $P$ compte 1 : $k=10$. $b=10-8+1=3$.
> 2D : $M=10-9=1$ = DOF (une seule variable, par exemple l'angle de $OA$), DOH = 0.
> 3D : $M=10-18=-8$, DOH $=1-(-8)=9$ ($=3b$).
> Ces nombres sont **exactement** ceux de l'examen du 19 janvier 2026, ex. 1 (voir ci-dessous).

> [!example] Examen du 19 janvier 2026, partie 2, ex. 1 : cinématique à articulations idéales [6 points]
> **Énoncé** (donnée reconstituée à partir du corrigé, qui ne contient pas l'énoncé) : mécanisme **plan** à articulations pivot, sans doute le Peaucellier-Lipkin de la slide p. 25. Une note de l'énoncé dit que si l'on retire un DOF au mécanisme, il n'en reste aucun. Question 1 : DOF ? Question 2 : $M$ en 2D ? Question 3 : DOH en 2D ? Question 4 : $M$ en 3D ? Question 5 : DOH en 3D ?
> **Q1 [1 pt]** : « Selon la Note 3, lorsqu'un DOF est soustrait du mécanisme alors il n'en a plus aucun : donc le mécanisme a **1** degré de liberté. » (DOF = 1.)
> **Q2 [2 pts]** : $n=8$, $k=10$, $b=k-n+1=3$. $M=10\times1-3\times3=\mathbf{1}$.
> **Q3 [1 pt]** : $DOH_{2D}=DOF-M=1-1=\mathbf{0}$.
> **Q4 [1 pt]** : mêmes $n$, $k$, $b$. $M_{3D}=10\times1-6\times3=\mathbf{-8}$.
> **Q5 [1 pt]** : $DOH_{3D}=DOF-M=1-(-8)=\mathbf{9}$.
> Contrôle : $9=0+3b=3\times3$. Recomptage par script : OK.
> Commentaire : le DOF (1) est le même dans les deux calculs. Seul $M$ change, car la 3D impose 3 équations de plus par boucle. Il faut toujours dire dans la réponse « DOH en 3D = 9 : les 10 pivots doivent avoir leurs axes parfaitement parallèles ».

> [!example] Série 11, exercice 11.1 : broche à articulations idéales (analyse cinématique)
> **Énoncé** (donnée reconstituée à partir du corrigé) : broche (machine) dont la **nacelle** est portée par 7 biellettes à rotules aux deux extrémités, 4 chariots moteurs en translation et 1 pivot. La structure ne comporte pas d'hyperstatisme (DOH = 0). 4 questions.
> **Q1 : $M$.** $n=14$ segments y compris la base (base, nacelle, 7 biellettes, 4 chariots, 1 élément pivotant : $1+1+7+4+1=14$). Articulations : 14 rotules (3 DOF), 1 pivot (1 DOF), 4 glissières (1 DOF) : $k=14+1+4=19$. Boucles : $b=k-n+1=19-14+1=6$.
> $$M=\sum d_i-6b=14\times3+1\times1+4\times1-6\times6=42+5-36=\mathbf{11}$$
> **Q2 : DOF.** Par définition $DOH=DOF-M$. Comme $DOH=0$ (donné) : $DOF=M=\mathbf{11}$.
> **Q3 : DOS de la nacelle.** Les 7 biellettes ont chacune un DOF **interne** (elles tournent librement autour de leur propre axe) : $DOF_{int}=7$. Donc
> $$DOS_{nacelle}=DOF_{ext}=DOF-DOF_{int}=11-7=\mathbf{4}.$$
> Ces 4 DOF sont pilotés par les 4 moteurs.
> **Q4 : $DOF_{int}$.** Comme à la question 3 : $\mathbf{7}$.
> Contrôle : $11=4+7$ ; 4 moteurs = 4 DOF externes ; 7 biellettes = 7 DOF internes.

> [!example] Autre exercice de notation : lame + 2 tiges (TE18 ex. 1)
> Voir la section « Définitions » plus haut : $M=3+5+5-2\cdot6=1$, DOH = 0, DOF = 1 ($x^{Fp}$).

## Réflexes QCM

| Si... | Alors... |
|---|---|
| on ajoute une boucle (un segment et une articulation de plus ne la créent pas ; une articulation de plus entre deux segments existants oui) | $b$ augmente de 1, $M$ varie de $d-6$ ($d-3$ en 2D), avec $d$ les DOF de l'articulation ajoutée |
| on ajoute un 4<sup>e</sup> pied à un trépied | $M$ baisse de 1 (3 → 2), DOF inchangé (3), DOH monte de 1 |
| un mécanisme plan est comparé 2D / 3D (pivots seuls) | $M_{3D}=M_{2D}-3b$, $DOH_{3D}=DOH_{2D}+3b$, DOF identique |
| on remplace une barre à pivots par une tige à 2 rotules | $\sum d$ augmente de $+4$ ($3+3$ au lieu de $1+1$), DOF +1 (rotation propre de la tige) |
| $M<0$ | mécanisme **hyperstatique**, pas bloqué : DOF $=M+DOH\ge0$ |
| $M=DOF$ | isostatique, DOH = 0 |
| $M>0$ | la structure est mobile (au moins $M$ DOF) |
| on compte un pivot partagé par $s$ segments | $s-1$ articulations |

> [!question] Slide p. 19 (2D gauche) : disque + 3 biellettes, DOF, M, DOH en 2D et 3D ?
> **Réponse** : 2D DOF = 0, $M=0$, DOH = 0 ; 3D DOF = 0, $M=-6$, DOH = 6 (corrigé p. 28). Raison : $n=5$, $k=6$, $b=2$.

> [!question] Slide p. 19 (droite) : bloc avec glissière et 2 jambes à glissières, DOF, M, DOH ?
> **Réponse** : 2D DOF = 3, $M=3$, DOH = 0 ; 3D DOF = 3, $M=-3$, DOH = 6. Raison : $n=8$, $k=9$, $b=2$, $\Sigma d=9$.

> [!question] Slide p. 20 : train de 13 pivots, DOF, M, DOH en 2D ?
> **Réponse** : DOF = 1, $M=1$, DOH = 0 (corrigé p. 29). Raison : $n=10$, $k=13$, $b=4$.

> [!question] Slide p. 21 : deux mécanismes en X, DOF, M, DOH en 2D ?
> **Réponse** : X simple : DOF = 2, $M=2$, DOH = 0 ; X avec couplage : DOF = 1, $M=1$, DOH = 0 (corrigé p. 30).

> [!question] Slide p. 22 : Delta, $DOS$, $M$, DOF, DOH ?
> **Réponse** : $DOS_{plateau}=3$, $M=9$, DOF = 9 (3 externes + 6 internes), DOH = 0 (corrigé p. 31).

> [!question] Slide p. 23 : Tribias, $DOS$, $M$, DOF, DOH ?
> **Réponse** : $DOS=6$, $M=6\times3-6\times2=6$, DOF = 6, DOH = 0 (corrigé p. 32).

> [!question] Slide p. 25 : Peaucellier-Lipkin, $M$, DOF, DOH en 2D ?
> **Réponse** (pas de corrigé dans les slides, calculé ici) : $n=8$, $k=10$ (4 pivots doubles comptés 2 fois, 2 pivots simples), $b=3$ ; $M=1$, DOF = 1, DOH = 0. En 3D : $M=-8$, DOH = 9.

> [!question] Vrai ou faux
> - Le DOF d'une structure se calcule avec la formule de Grübler. **Faux** : $M$ se calcule, le DOF se trouve à vue.
> - $M<0$ signifie que le mécanisme est bloqué. **Faux** : il est hyperstatique, le DOF peut valoir 1.
> - $DOH=DOF-M$. **Vrai**.
> - Une tige à rotules a un DOF interne. **Vrai** (rotation propre).
> - $DOF_{ext}=DOS_{effecteur}$. **Vrai**.
> - Une articulation partagée par trois segments compte pour trois articulations. **Faux** : deux.
> - $n$ ne compte pas la base. **Faux** : $n$ la compte.
> - Un mécanisme plan à 4 pivots a $M=1$ en 3D. **Faux** : $M=-2$ (DOH = 3).
> - $x_2$ veut dire que la translation $x$ est bloquée deux fois. **Vrai**, DOH = 1.
> - Un hyperstatisme est un défaut de calcul. **Faux** : c'est une propriété réelle, qui rend le mécanisme sensible aux tolérances et à la température.
> - La lame flexible a 3 DOF ($L_3^3$). **Vrai** ($x$, $ry$, $rz$ libres).

**Contrôles rapides**
- $M=\sum d_i-6b$ ; pivot 1, cardan 2, rotule 3, appui ponctuel 5.
- 4 pivots plans, 1 boucle : $M_{2D}=1$, $M_{3D}=-2$.
- Delta : $M=9$ ; Tribias : $M=6$ ; Peaucellier : $M_{2D}=1$, $M_{3D}=-8$.
- Table : $N$ pieds, $M=6-N$, DOH $=N-3$.

## À mettre sur le formulaire

- $M_{3D}=\sum_{i=1}^{k}d_i-6b$ ; $M_{2D}=\sum d_i-3b$ ; $b=k-n+1$ ($n$ avec la base).
- Équivalent : $M=6(n-1)-\sum(6-d_i)$.
- $DOH=DOF-M$ ; $DOF_{ext}=DOS_{effecteur}$ ; $DOF_{int}=DOF-DOF_{ext}$.
- $d_i$ : pivot 1, glissière 1, cardan 2, rotule 3 ; lame $L_3^3$ (3 libres) ; tige $R_1^5$ (5 libres).
- Notation : $x^F$, $x^{Fp}$, $x^{LF}$, $x^{LFp}$ ; $x_1$ bloqué 1 fois ; $x_n$ bloqué $n$ fois, DOH $=n-1$.
- $DOH_{3D}=DOH_{2D}+3b$ (mécanismes plans à pivots).
- Valeurs : Delta $M=9$ ; Tribias $M=6$ ; Peaucellier $M_{2D}=1$, $M_{3D}=-8$, DOH 9.
- Nanoconvertisseur : $y_1=-\dfrac{3x_1^2}{5L}$, $i=\dfrac{5L}{6x_0}$.

> [!warning] Pièges
> - **Oublier la base dans $n$** : $b$ est faux de 1, donc $M$ est faux de 6 (3 en 2D).
> - **Compter une articulation à 3 segments pour une seule** : toujours $s-1$.
> - **Compter une articulation partagée par 3 segments pour trois** : trop. Un pivot où 3 barres se rejoignent = 2.
> - **Confondre DOF et $M$** : le DOF se lit sur le dessin, $M$ se calcule. $M$ peut être négatif, pas le DOF.
> - **Changer le DOF entre 2D et 3D** : le mécanisme est le même, donc le DOF est le même ; seul $M$ change.
> - **Oublier la rotation propre des tiges à rotules** : c'est un DOF interne, il est dans $M$ et dans le DOF, pas dans le DOS.
> - **Un mécanisme plan hyperstatique en 3D n'est pas pour autant impossible** : il fonctionne si les axes de pivot sont parallèles. S'ils ne le sont pas (défaut de montage), il se bloque ou se contraint.
> - **Axes non parallèles** : un parallélogramme dont les axes sont de travers a DOF = 0, mais le calcul de $M$ ne le détecte pas (hypothèse « géométrie idéale »).
> - **Écrire $x_2$ pour deux appuis quelconques** : $x_2$ seulement s'ils bloquent la **même** translation sur la même direction ; deux appuis sur deux axes distincts bloquent $x_1\,rz_1$.
> - **Donner un résultat sans comptage** : le barème de l'examen valorise $n$, $k$, $b$ et la formule.

## Exercices de la série

Série 11 (GUIF) : seul l'exercice 11.1 relève de cette note. Les exercices 11.2 à 11.6 sont dans les notes 18 et 19.

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 11.1 | broche à articulations idéales : $n=14$, $k=19$, $b=6$ | $M=11$, DOF = 11, $DOS_{nacelle}=4$, $DOF_{int}=7$ | ⭐ |

Examens : TE26 ex. 1 (Peaucellier plan, $M_{2D}=1$, $M_{3D}=-8$, DOH 9) ⭐ ; TE18 ex. 1 (notation $x^{Fp}\dots$, $M=1$, DOH = 0).

## Liens
- [[12_Lames_Flexibles_Raideurs]] : raideur d'une lame (la flexure comme ressort).
- [[13_Poutres_Hyperstatiques]] : même vocabulaire d'hyperstatisme pour des poutres.
- [[18_Guidages_Flexibles_Cinematique]] : suite directe, la notation $x_1$, $y^{Fp}$ sur des guidages flexibles réels.
- [[_MICRO-200]]
