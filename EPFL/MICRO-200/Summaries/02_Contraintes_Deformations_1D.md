---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-23
updated: 2026-12-23
lectures: [1]
source: ["Semaine1b Contraintes DefRelative1D 2026 après cours.pdf", "Solutions CdM1 Serie 1b.pdf", "Quiz CdM Parties 1_2.pdf", "Examen DBriand CdM I 2022 Solutions.pdf", "Examen DBriand CdM I 2023 Solutions.pdf", "Examen DBriand CdM I 2024 Solutions.pdf"]
tags: [contrainte-normale, cisaillement, deformation-relative, loi-de-hooke, methode-des-sections, jauge-de-deformation]
---

# 02 — Contraintes et déformations en 1D

> [!info] Scope
> Semaine 1, partie b (slides p. 1-58) : buts et hypothèses du cours, forces internes et méthode des sections, contrainte normale et de cisaillement, déformation relative, loi de Hooke 1D, jauges de déformation. Série 1b. Uniquement des charges **axiales** : pas de torsion ([[07_Torsion]]) ni de flexion (semaine 6).
> Examens : diagramme des forces, forces internes et contraintes par tronçon (2022 Q1a-b, 2023 Q1a et d, 2024 Q1a et d), quiz Q1.
> Prérequis : [[01_Statique_Diagrammes_Des_Forces]]. Référence : Gere & Goodno, chapitre 1.

## Intuition

> [!tip] La chaîne de tout le cours (p. 6, 8, 43)
> Forces externes → **forces internes** (équilibre) → **contrainte** (force par surface) → **déformation relative** (loi du matériau) → **déformation** (allongement).
> $$F \;\xrightarrow{\text{statique}}\; N \;\xrightarrow{/A}\; \sigma \;\xrightarrow{/E}\; \varepsilon \;\xrightarrow{\times L}\; \delta$$
> La chaîne se parcourt aussi à l'envers : on mesure une déformation, on en déduit $\varepsilon$, puis $\sigma$, puis la force.

> [!tip] Couper pour voir
> Une force interne est invisible tant que la pièce est entière. On la **coupe en pensée** : la face coupée doit recevoir exactement la force qui maintient le morceau en équilibre.

> [!tip] Normal ou cisaillement : regarder la surface
> La force **traverse** la surface (perpendiculaire) : on tire ou on écrase, c'est $\sigma$. La force **glisse le long** de la surface (parallèle) : les deux faces veulent coulisser, c'est $\tau$.

> [!tip] Rien n'est indéformable (p. 5)
> Toute contrainte déforme le matériau. En microtechnique (robot Delta, accéléromètre ADXL, guidages flexibles), la précision impose de connaître et maîtriser ces déformations.

## Définitions & formules

### But et démarche de la mécanique des structures (S1, p. 4-8)

**But** : assurer la sécurité et le bon fonctionnement d'une structure, avec une solution durable et économe : (a) déformation maîtrisée, (b) rigidité (*stiffness*), (c) fiabilité (*reliability*).

| Étape | Outil | Formule 1D |
|---|---|---|
| 1. Forces internes à partir des forces externes | équation d'**équilibre** | $\sigma = N/A$ |
| 2. Déformation relative à partir des contraintes | équation **constitutive** (Hooke, en 3D dans [[03_Deformations_3D_Loi_De_Hooke]]) | $\sigma = E\varepsilon$ |
| 3. Déformation statique due à la charge | géométrie | $\Delta L = \varepsilon L$ |

**Courbe contrainte-déformation (p. 7)**

```
σ |   | fragile (Si) : casse à la limite élastique
  |   |        ___----___   ductile (acier) : limite de rupture
  |   |    _.-'
  |  /|  ,'  <- limite élastique (ductile)
  | / | /
  |/__|/_______________________ ε
```

- **Fragile** (*brittle*, ex. silicium) : limite élastique = limite de rupture (*ultimate strength*), pas de plasticité.
- **Ductile** (acier) : limite élastique (*elastic limit*), puis déformation plastique (permanente) jusqu'à la limite de rupture et la cassure.
- La pente de la partie linéaire est $E$. **Dans ce cours, uniquement des déformations élastiques.**

### Hypothèses et limites (S1, p. 9-12, 54)

| Hypothèse | Signification | Contre-exemple |
|---|---|---|
| Élastique linéaire | ni plasticité ni non-linéarité | barre avec striction, élastomère gonflé |
| Petites déformations | la déformation ne change (quasi) pas la position des points d'application ni la direction des forces extérieures | tige fortement courbée |
| Continuité | matière continue, on ignore atomes et molécules | échelle atomique |
| Homogénéité | mêmes propriétés en tout point | composite, béton armé |
| Isotropie | mêmes propriétés dans toutes les directions | monocristal (gravure anisotrope du Si) |

- La grande majorité des matériaux ne subit que 1 à 2 % de déformation relative au maximum (sauf les élastomères).
- Pour la forme simple de Hooke : matériau homogène et isotrope, **$E$ et $G$ indépendants de la température** (p. 54). En réalité, pour l'acier, $E/E_{T=0}$ reste proche de 1 jusqu'à environ 200-300 °C, puis chute (environ 0,5 vers 600 °C, 0,1 au-delà de 800 °C).
- Limites de l'approche : systèmes complexes → éléments finis (COMSOL, ANSYS) ; plasticité, fatigue et non-linéarités ignorées. À l'ingénieur de juger si les hypothèses sont acceptables.

### Barre, forces axiales et vocabulaire (S1, p. 15-19)

| Terme | Définition |
|---|---|
| Barre prismatique (*prismatic bar*) | section (forme arbitraire) constante sur toute la longueur |
| Force axiale (*axial force*) | dirigée le long de l'axe de la barre |
| Traction (*tension*) | force qui étire la barre (ex. suspentes métalliques) |
| Compression | force qui comprime la barre (ex. colonnes) |
| Forces internes (*internal forces*) | forces **dans** l'objet dues aux charges externes ; physiquement, les liaisons intermoléculaires qui lui gardent sa forme |
| Contrainte (*stress*) | intensité moyenne des forces internes (si uniforme : force / surface) |
| Contrainte normale (*normal stress*) | perpendiculaire à la section |
| Contrainte de cisaillement (*shear stress*) | parallèle à la section |

Sections typiques (p. 17) : pleines (rond, rectangle), creuses (tube rond ou rectangulaire), profilés ouverts minces (I, U). La force s'applique au **centre de masse** $p_1$ de la section pour avoir une déformation purement axiale.

### Forces internes et convention de signe (S1, p. 20-27)

En 2D, une coupe fait apparaître trois efforts : la **force normale** $\vec N$ (*normal force*), l'**effort tranchant** $\vec V$ (*shear force*) et le **moment de flexion** $\vec M$ (*bending moment*). Ici seul $N$ (et $V$ pour le cisaillement) intervient.

```
   F <---[===========| ---> N        N <--- |=====]---> F
              morceau gauche            morceau droit
```

> [!warning] Convention à respecter absolument
> - On dessine **toujours $N$ sortant de la face coupée**, quelle que soit la direction physique attendue.
> - $N>0$ : **traction**. $N<0$ : **compression**. Un résultat négatif signifie seulement que le vecteur réel est opposé au dessin.
> - Les **réactions** des appuis, elles, se dessinent dans le sens qu'on veut, puis on interprète le signe.

| Charge | Dessin de $N$ | Équation selon $x$ | Résultat |
|---|---|---|---|
| Traction, $F = 100$ N | sortant | $-F+N=0$ | $N=+100$ N, $\sigma=+100/A$ |
| Compression, $F = 100$ N | sortant | $F+N=0$ | $N=-100$ N, $\sigma=-100/A$ |
| Compression, $N$ dessiné **rentrant** (faux, p. 27) | rentrant | $F-N=0$ | $N=+100$ N : on conclut « traction », **faux** |

### Contrainte normale (S1, p. 23-24)

$$\sigma = \frac{N}{A_\perp}\qquad [\mathrm{Pa} = \mathrm{N/m^2}],\qquad 1\ \mathrm{MPa} = 1\ \mathrm{N/mm^2}$$

- $A_\perp$ : aire de la section perpendiculaire à $N$. La contrainte dépend de l'orientation relative de $\vec N$ et de la surface (suite dans [[06_Transformation_Mohr_Defaillance]]).
- Une même force n'a pas le même effet sur deux barres de sections différentes.
- **Validité** : contrainte uniformément répartie, donc $F$ passe par le centre de masse de la section **et** le matériau est homogène. Sinon la barre peut fléchir (semaine 6). Sauf indication contraire, les forces axiales sont au centre.

| Section | Aire |
|---|---|
| Disque plein, diamètre $d$ | $\pi d^2/4 = \pi r^2$ |
| Tube, $d_{int}$ et $d_{ext}$ | $\frac{\pi}{4}(d_{ext}^2-d_{int}^2)$ |
| Carré de côté $b$ | $b^2$ |

### Contrainte de cisaillement (S1, p. 33-39)

$$\tau = \frac{N}{A_\parallel}\quad\text{(notation aussi } \tau = V/A_\parallel\text{)}\qquad [\mathrm{Pa}]$$

$A_\parallel$ est la surface **parallèle à la force** qui devrait glisser pour que ça lâche. C'est une contrainte moyenne.

**Plaques collées (p. 33-35)** : $A_\parallel$ = surface collée. Deux modes de rupture : la plaque se déchire (contrainte normale, sur sa section) ou la colle lâche (cisaillement, sur la surface collée). Agrandir le recouvrement diminue $\tau$ sans changer $\sigma$ dans les plaques.

**Boulon en double cisaillement (p. 37-39)** : une plaque prise dans une chape tire le boulon au milieu, les deux joues le retiennent en haut et en bas. Il y a **deux plans de coupe** (mn et pq) :

```
      F/2 <--||
             || ====> F      deux sections cisaillées : V = F/2 chacune
      F/2 <--||
```

$$\tau = \frac{V}{A_\parallel} = \frac{F/2}{\pi d^2/4}$$

Simplifications (p. 39) : on néglige les concentrations de contraintes et on prend la contrainte uniforme. La pression de contact de la plaque sur le boulon cylindrique est approximée comme uniforme sur le rectangle $L\cdot d$ ($L$ = épaisseur de la plaque, $d$ = diamètre), comme si le boulon était rectangulaire : contrainte de matage (*bearing stress*) $\sigma_m \approx F/(Ld)$.

### Déformation relative normale (S1, p. 43-47)

$$\varepsilon = \frac{L-L_0}{L_0} = \frac{\delta}{L_0}$$

- **Déformation** $\delta = \Delta L$ : changement de longueur, en m.
- **Déformation relative** (*strain*) $\varepsilon$ : « intensité de la déformation », **sans unité** (m/m, mm/mm, %, µm/m $=10^{-6}$).
- $\varepsilon>0$ en traction, $\varepsilon<0$ en compression.
- $L_0$ : **longueur de jauge** (*gauge length*), longueur initiale non déformée de la zone mesurée (partie de section constante d'une éprouvette).

### Loi de Hooke 1D (S1, p. 53-54)

Relation linéaire valable jusqu'à une valeur de $\sigma$ ou $\varepsilon$ au-delà de laquelle elle ne l'est plus.

| | Normal | Cisaillement |
|---|---|---|
| Loi | $\sigma = E\,\varepsilon$ | $\tau = G\,\gamma$ |
| Module [Pa] | $E$ : module de Young ou module élastique (*Young's modulus*) | $G$ : module de cisaillement ou de rigidité (*shear modulus*) |
| Déformation | $\varepsilon = \delta/L_0$ | $\gamma$ : distorsion angulaire (*shear strain*), en rad |

En combinant les trois relations, pour une barre prismatique, homogène, sous $N$ constant :

$$\boxed{\delta = \frac{NL}{EA}}$$

$EA/L$ est la raideur de la barre (développé dans [[05_Deformation_Axiale_Thermique_Energie]]). Ordres de grandeur utilisés : $E_{acier}=200$ GPa, $E_{alu}=70$ GPa.

### Jauges de déformation (S1, p. 48-51)

Piste métallique mince sur un film polymère, **collée** sur la pièce (corps d'épreuve). La pièce se déforme, la piste suit, sa **résistance change**. La piste est en méandre pour atteindre une résistance nominale (300 Ω ou 1 kΩ) ; elle est sensible surtout dans la direction des **longs brins** et insensible à la direction transverse.

$$\frac{\Delta R}{R} = GF\cdot\varepsilon \qquad GF = \frac{\Delta R/R}{\Delta L/L_0}$$

$GF$ : facteur de jauge (*gauge factor*). Traction : $R$ augmente. Compression : $R$ diminue.

| Type | $GF$ |
|---|---|
| Film métallique | 2 |
| Semiconducteur (Si) | 100 |
| Silicium dopé intégré dans un cantilever MEMS | 30 |

Matériaux possibles : fil métallique, couche mince de métal, semiconducteurs (surtout Si dopé).

## Méthodes

> [!abstract] 1. Forces internes par la méthode des sections (p. 20, à chaque examen)
> 1. Diagramme des forces du système **complet** (pas encore de sous-systèmes), trouver les réactions ($\sum F=0$, $\sum M=0$).
> 2. Couper virtuellement à l'endroit voulu. Un **tronçon** s'arrête à chaque force appliquée, changement de section ou de matériau ($N$, lui, ne change qu'aux points où une force s'applique).
> 3. Dessiner le diagramme d'un des morceaux, $N$ **sortant** de la coupe.
> 4. $\sum F = 0$ sur ce morceau. Choisir le morceau le plus simple (souvent le côté libre, sans réaction).
> 5. Signe : + traction, − compression.

> [!abstract] 2. Contrainte, déformation relative, allongement
> Pour chaque tronçon $i$ : $\sigma_i = N_i/A_i$, puis $\varepsilon_i = \sigma_i/E_i$, puis $\delta_i = \varepsilon_i L_i$. Allongement total : $\delta = \sum \delta_i$. Le **déplacement** d'un point = somme des allongements de tout ce qui se trouve entre lui et l'encastrement.

> [!abstract] 3. Treillis (série 1b4)
> Hypothèse : barres en effort **purement axial**. Réactions sur la structure entière. Couper **tout le système** autour d'un nœud (pas une seule barre), poser chaque force interne sortante, décomposer en $x,y$, résoudre $\sum F_x=\sum F_y=0$, diviser par les sections.

> [!abstract] 4. Cisaillement
> 1. Se demander : quelle surface doit glisser pour que la pièce se sépare ?
> 2. Compter les plans cisaillés $n$ (simple : 1, double : 2).
> 3. $\tau = F/(n\,A_\parallel)$. Colle plane : longueur × largeur. Poinçon : $\pi d\,t$. Boulon : $\pi d^2/4$ par plan.

> [!abstract] 5. Dimensionnement : dimension minimale avant rupture
> 1. Lister les modes de rupture (matériau en $\sigma$, colle ou boulon en $\tau$).
> 2. Pour chacun, poser contrainte $\le$ limite et **isoler analytiquement** la dimension.
> 3. Garder la **plus grande** des dimensions minimales : elle désigne le mode critique.
> Avec un facteur de sécurité $FS$, la limite devient $\sigma_{lim}/FS$ (voir [[06_Transformation_Mohr_Defaillance]]).

> [!abstract] 6. Rédaction d'examen
> Diagramme des forces dessiné, expression analytique **avant** toute valeur, puis application numérique avec unités et interprétation du signe. Examen 2024 : « résoudre uniquement numériquement ne rapporte aucun point ».

## Exemples

> [!example] A. Trois boules et trois câbles (p. 28-32)
> Câbles a, b, c (haut en bas), de diamètres 2 ; 1,5 ; 1 mm. Boules A = 2 kg, B = 4 kg, C = 3 kg ; $g=10$ m/s².
> Chaque câble porte **tout ce qui est en dessous** (coupe + équilibre) :
> $$\sigma_a=\frac{(m_A+m_B+m_C)g}{\pi d_a^2/4},\quad \sigma_b=\frac{(m_B+m_C)g}{\pi d_b^2/4},\quad \sigma_c=\frac{m_C g}{\pi d_c^2/4}$$
> 
> | Câble | $N$ [N] | $\sigma$ [MPa] |
> |---|---|---|
> | a | 90 | 28,6 |
> | b | 70 | **39,6** (max) |
> | c | 30 | 38,2 |
>
> **Réordonner** pour minimiser la contrainte maximale : B en haut, puis C, puis A (la plus lourde en haut, elle ne charge que le câble le plus gros). Forces 90, 50, 20 N, soit 28,6 ; 28,3 ; 25,5 MPa. Le maximum tombe à 28,6 MPa ; il ne peut pas descendre plus bas car le câble a porte toujours les 90 N.

> [!example] B. Poinçon sur une plaque (p. 40-42)
> $F=110$ kN, $d=20$ mm, épaisseur $t=8$ mm (valeurs absolues).
> Contrainte normale sous le poinçon (disque de contact) :
> $$\sigma = \frac{F}{\pi d^2/4} = \frac{110\cdot10^3}{3{,}14\cdot10^{-4}} = 350\ \mathrm{MPa}$$
> Cisaillement : la pastille qui serait découpée glisse sur la **paroi cylindrique** :
> $$\tau = \frac{F}{\pi d\,t} = \frac{110\cdot10^3}{5{,}03\cdot10^{-4}} = 219\ \mathrm{MPa}$$

> [!example] C. Barre en acier étirée (p. 46)
> $L=2$ m, $d=1$ cm, $\delta=1{,}4$ mm, $E=200$ GPa.
> $$\varepsilon = \frac{\delta}{L} = \frac{1{,}4}{2000} = 7\cdot10^{-4} = 700\cdot10^{-6} = 0{,}07\,\%$$
> $$F = N = \sigma A = E\varepsilon\,\frac{\pi d^2}{4} = 200\cdot10^9\cdot 7\cdot10^{-4}\cdot 7{,}85\cdot10^{-5} \approx 11{,}0\ \mathrm{kN}$$

> [!warning] Erreur sur la slide p. 46
> La slide annonce $F = 1100$ N. La valeur correcte est $F \approx 11\,000$ N ($\sigma = 140$ MPa sur $78{,}5$ mm²).

> [!example] D. Jauge sur une barre comprimée (p. 50-51)
> $R_0=1$ kΩ, $GF=2$, barre d'acier $L_0=10$ cm raccourcie de 15 µm.
> $$\Delta R = GF\,R_0\,\frac{\Delta L}{L_0} = 2\cdot1000\cdot\frac{-15\cdot10^{-6}}{0{,}1} = -0{,}3\ \Omega$$
> Négatif car compression. $E$ est une donnée inutile ici.

> [!example] E. Deux tuyaux suspendus (p. 55-58, Gere & Goodno ex. 1-5)
> Tuyau supérieur : $d_1=51$, $d_2=60$ mm, $L_1=350$ mm. Inférieur : $d_3=57$, $d_4=63$ mm, $L_2=400$ mm. $P_A=7{,}8$ kN au raccord et $P_B$ en bas, vers le bas. Masse négligée.
> $$A_1=\frac{\pi}{4}(d_2^2-d_1^2)=784{,}6\ \mathrm{mm^2},\qquad A_2=\frac{\pi}{4}(d_4^2-d_3^2)=565{,}5\ \mathrm{mm^2}$$
> Coupes : $N_1=P_A+P_B$, $N_2=P_B$.
> **a)** $\sigma_1 = 14{,}5$ MPa : $P_B=\sigma_1A_1-P_A = 3577$ N.
> **b)** $\sigma_2=P_B/A_2=6{,}33$ MPa.
> **c)** $\sigma_1=\sigma_2$ :
> $$\frac{P_A+P_B}{A_1}=\frac{P_B}{A_2}\;\Rightarrow\; P_B=\frac{P_A A_2}{A_1-A_2}=20\,129\ \mathrm{N}\quad(\sigma = 35{,}6\ \mathrm{MPa})$$
> **d)** (notée e sur la p. 58) Allongement du haut $\delta_1=3{,}56$ mm, **déplacement** du bas $\delta=7{,}63$ mm, donc $\delta_2=\delta-\delta_1=4{,}07$ mm.
> $$\varepsilon_1=\delta_1/L_1=1{,}017\cdot10^{-2},\qquad \varepsilon_2=\delta_2/L_2=1{,}018\cdot10^{-2}$$
> Cohérent : même $\sigma$ et même matériau donnent même $\varepsilon$ ($E=\sigma/\varepsilon\approx3{,}5$ GPa, ce n'est donc pas de l'acier).

> [!example] F. Poutre encastrée ou collée (série 1b3)
> $F=100$ N, rayon $r$. Cas a : encastrée, $\sigma_{max}=50$ MPa. Cas b : collée dans un support en demi-cercle sur $h=10$ cm, $\tau_{max}=25$ MPa.
> Poutre ($A_\perp=\pi r^2$, $N=F$) :
> $$r_{min,\sigma}=\sqrt{\frac{F}{\pi\,\sigma_{max}}}=0{,}80\ \mathrm{mm}$$
> Colle (demi-pourtour : $A_\parallel = \pi r h$) :
> $$r_{min,\tau}=\frac{F}{\pi h\,\tau_{max}}=0{,}013\ \mathrm{mm}$$
> $r_{min,\sigma}>r_{min,\tau}$ : dans les deux cas, c'est la **poutre** qui casse, $r_{min}=0{,}80$ mm.

> [!warning] Erreur dans la solution de la série 1b3
> Le corrigé donne $r_{min,\tau}=0{,}13$ mm. Le calcul $100/(\pi\cdot0{,}1\cdot25\cdot10^6)$ donne $1{,}27\cdot10^{-5}$ m $=0{,}013$ mm. La conclusion ne change pas.

> [!example] G. Treillis (série 1b4)
> Appui fixe en A, rouleau en C, nœud B à 3 m au-dessus de D (milieu de AC, $AD=DC=4$ m), 228 kN vers le bas en B. $A_{AB}=2000$ mm², $A_{AD}=1520$ mm².
> Réactions : $A_x=0$, et $\sum M_A=0$ donne $C_y=P/2$, donc $A_y=P/2=114$ kN.
> Coupe autour de A, avec $\sin\alpha=3/5$, $\cos\alpha=4/5$ ($\alpha=36{,}87°$) :
> $$\sum F_y: A_y+N_{AB}\sin\alpha=0\Rightarrow N_{AB}=-\frac{P}{2\sin\alpha}=-190\ \mathrm{kN}$$
> $$\sum F_x: N_{AD}+N_{AB}\cos\alpha=0\Rightarrow N_{AD}=+152\ \mathrm{kN}$$
> $$\sigma_{AB}=\frac{-190\cdot10^3}{2000\cdot10^{-6}}=-95\ \mathrm{MPa}\ (\text{compression}),\qquad\sigma_{AD}=\frac{152\cdot10^3}{1520\cdot10^{-6}}=+100\ \mathrm{MPa}\ (\text{traction})$$

> [!example] H. Barre composite et jauge (série 1b6)
> $d=50$ mm, acier 1500 mm puis aluminium 500 mm, traction $F$. Jauge sur l'alu : $\varepsilon_{Al}=873\cdot10^{-6}$. $E_{st}=200$ GPa, $E_{Al}=70$ GPa.
> Même $N=F$ partout, même section donc même $\sigma$, mais **$\varepsilon$ différentes**.
> $$F=E_{Al}\,\varepsilon_{Al}\,A = 70\cdot10^9\cdot873\cdot10^{-6}\cdot1{,}963\cdot10^{-3}=120\ \mathrm{kN}$$
> $$\Delta L=\frac{E_{Al}}{E_{st}}\varepsilon_{Al}L_{st}+\varepsilon_{Al}L_{Al}=0{,}458+0{,}437=0{,}895\ \mathrm{mm}$$
> Longueur finale : $2000{,}895$ mm.

> [!example] I. Barre à deux diamètres (quiz Q1)
> Aluminium $E=70$ GPa, encastrée en C. CB : 0,5 m, Ø 60 mm. BA : 0,4 m, Ø 20 mm. $F_1=4$ kN en A vers la droite, $F_2$ en B vers la gauche. Trouver $F_2$ pour que A ne bouge pas, puis $\sigma_{CB}$.
> Coupes depuis le côté libre : $N_{BA}=F_1$, $N_{CB}=F_1-F_2$.
> $$\delta_A=\frac{F_1L_{BA}}{EA_{BA}}+\frac{(F_1-F_2)L_{CB}}{EA_{CB}}=0\;\Rightarrow\;F_2=F_1\left(1+\frac{L_{BA}A_{CB}}{L_{CB}A_{BA}}\right)=8{,}2\,F_1=32{,}8\ \mathrm{kN}$$
> $$\sigma_{CB}=\frac{F_1-F_2}{\pi d_{CB}^2/4}=\frac{-28{,}8\cdot10^3}{2{,}83\cdot10^{-3}}=-10{,}2\ \mathrm{MPa}\ (\text{compression})$$

> [!example] J. Forces internes par tronçon, type examen (2022 Q1, 2023 Q1d, 2024 Q1d)
> **2022** : encastrée en A ; AB (longueur $L$, $E_1,A_1$), BD (longueur $L$, $E_2,A_2$) ; $2F$ vers la gauche en B, $F$ vers la droite en C (milieu de BD).
> Équilibre global : $R_A-2F+F=0\Rightarrow R_A=F$.
> 
> | Tronçon | $N$ | $\sigma$ | allongement mécanique |
> |---|---|---|---|
> | AB | $-F$ | $-F/A_1$ | $-FL/(E_1A_1)$ |
> | BC | $+F$ | $+F/A_2$ | $+FL/(2E_2A_2)$ |
> | CD | $0$ | $0$ | $0$ |
>
> La partie thermique s'ajoute : voir [[05_Deformation_Axiale_Thermique_Energie]].
> **2024** : deux barres AB **en parallèle** puis une barre BC ; $F_C$ tire en C, $F_B$ pousse vers l'encastrement en B. Chaque barre AB porte la moitié : $\sigma_{AB}=\dfrac{F_C-F_B}{2A_{AB}}$.
> **2023** : cône comprimé de C (rayon $4R$) à E (rayon $R$), $F$ vers le bas en E, $2F$ vers le bas en D. Coupes depuis le haut : $N_{DE}=-F$, $N_{CD}=-3F$. La section variant, $\sigma(y)=N/A(y)$ avec $r(y)=4R-Ry/L$ ($y$ depuis C).

## Réflexes QCM

**Questions posées en cours**

| Question | Réponse | Pourquoi |
|---|---|---|
| p. 29 : contrainte max dans le câble a, b ou c ? | **b** (78 % ont répondu juste) | a porte le plus de force mais est le plus gros ; il faut comparer $N/A$ |
| p. 31 : ordre des boules qui minimise la contrainte max ? (A,C,B / B,A,C / B,C,A / C,B,A / C,A,B) | **B, C, A** (88 %) | la plus lourde en haut charge seulement le gros câble |
| p. 41 : poinçon, $\sigma$ et $\tau$ ? (350/35, 219/110, 350/219, 35/110 MPa) | **C : 350 et 219 MPa** | $\sigma$ sur $\pi d^2/4$, $\tau$ sur $\pi d t$ |
| p. 50 : $\Delta R$ de la jauge ? ($\mp$0,3 ; $\mp$3 ; $\pm$15 Ω) | **A : −0,3 Ω** | compression donc négatif ; $GF\,R_0\,\varepsilon$ |

**Proportionnalités** (barre : $\sigma=F/A$, $\delta=FL/(EA)$)

| Si on change | $\sigma$ | $\varepsilon$ | $\delta$ |
|---|---|---|---|
| $F$ × 2 | ×2 | ×2 | ×2 |
| diamètre × 2 | ÷4 | ÷4 | ÷4 |
| longueur × 2 | = | = | ×2 |
| $E$ × 2 (force imposée) | = | ÷2 | ÷2 |
| $E$ × 2 (allongement imposé) | ×2 | = | = |

- Poinçon : $\tau/\sigma = d/(4t)$. Doubler $t$ divise $\tau$ par 2 sans changer $\sigma$.
- Boulon : passer de simple à double cisaillement divise $\tau$ par 2.
- **Barre conique** tirée (série 1b1), de la grosse section vers la petite : $N$ constante, $\sigma$ augmente, $\varepsilon$ augmente.
- **Matériaux en série** (même section) : même $N$, même $\sigma$, $\varepsilon$ différentes (le plus souple s'allonge le plus par unité de longueur).
- **Barres en parallèle** identiques : la force se partage.
- **Fragile** : la droite $\sigma$-$\varepsilon$ s'arrête net à la rupture ; $E=\sigma_{rupt}/\varepsilon_{rupt}$. Série 1b5 : carré de 1 mm, rupture à 500 MPa et 0,01 → $E=50$ GPa, $F=500$ N.
- **Corde** (série 1b2) : $f=\frac12\sqrt{F/(mL)}$ donc $\sigma=4mLf^2/(\pi r^2)$. $\sigma\propto f^2/r^2$ à masse constante. Avec $m=0{,}5$ g, $L=328$ mm, $r=0{,}76$ mm : 70, 157, 353 MPa pour 440, 659, 988 Hz ; avec $r=0{,}50$ mm : 162, 363, 815 MPa.
- $\sigma$ a l'unité d'une pression (Pa) ; $\varepsilon$ n'a **pas** d'unité.
- Force excentrée : $\sigma=N/A$ n'est plus valable (flexion).

## À mettre sur le formulaire

- $\sigma=N/A_\perp$ ; $\tau=V/A_\parallel$ ; $\varepsilon=\delta/L_0$ ; $\sigma=E\varepsilon$ ; $\tau=G\gamma$ ; $\delta=NL/(EA)$
- $N$ sortant de la coupe : + traction, − compression
- Aires : disque $\pi d^2/4$ ; tube $\pi(d_e^2-d_i^2)/4$ ; poinçon $\pi dt$ ; double cisaillement $V=F/2$
- Jauge : $\Delta R/R=GF\,\varepsilon$ (métal 2, Si 100, MEMS 30)
- Corde : $f=\frac12\sqrt{F/(mL)}$
- $E$ : acier 200 GPa, alu 70 GPa ; 1 MPa = 1 N/mm²
- Hypothèses : élastique linéaire, petites déformations, continu, homogène, isotrope, $E,G$ indépendants de $T$, force au centre de masse

> [!warning] Pièges
> - Dessiner $N$ rentrant : le signe traction/compression devient faux.
> - Confondre rayon et diamètre ; oublier que $A\propto d^2$.
> - mm² → m² : facteur $10^{-6}$ (pas $10^{-3}$).
> - Le câble ou le tronçon le plus chargé en **force** n'est pas forcément le plus **contraint**.
> - Confondre **déplacement** d'un point (somme des allongements) et **allongement** d'un tronçon (p. 58).
> - Cisaillement : prendre la section au lieu de la surface parallèle à la force ; oublier le facteur 2 du double cisaillement.
> - Treillis : couper tout le système autour du nœud, pas une barre isolée.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 1b1 | Barre à section variable | $N$, $\sigma$, $\varepsilon$ qualitatifs (QCM) | normale |
| 1b2 | Accorder une corde | chaîne fréquence → force → contrainte | normale |
| 1b3 | Poutre encastrée ou collée | $\sigma$ et $\tau$, dimensionnement, mode de rupture | normale |
| 1b4 | Treillis | réactions, méthode des sections, signes | ⭐ |
| 1b5 | Module de Young et diagramme $\sigma$-$\varepsilon$ | Hooke, matériau fragile, tracer le graphe | normale |
| 1b6 | Barre composite acier-alu | jauge → force → allongements en série | ⭐ |

## Liens

- [[01_Statique_Diagrammes_Des_Forces]]
- [[03_Deformations_3D_Loi_De_Hooke]]
- [[05_Deformation_Axiale_Thermique_Energie]]
- [[06_Transformation_Mohr_Defaillance]]
- [[07_Torsion]]
- [[_MICRO-200]]
