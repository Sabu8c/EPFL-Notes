---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [10]
source: ["Ressorts_Henein_11.pdf", "SOL_RES.pdf", "SOL_TRA.pdf", "SOL_TE18.pdf", "SOL_TE26_light.pdf"]
tags: [ressorts, raideur, energie-elastique, coefficient-d-utilisation, ressort-helicoidal, combinaison-de-ressorts, oscillateur, frequence-propre, isolation-vibratoire, poutre-egale-resistance, inertie-equivalente]
---
# 16 — Ressorts et oscillateurs à 1 degré de liberté

> [!info] Scope
> Semaine 10 (Prof. Henein), slides `Ressorts_Henein_11` p. 1-40 (numéros = **pages du PDF**).
> Fonctions d'un ressort, oscillateur harmonique, stockage d'énergie, isolation vibratoire, grandeurs admissibles, coefficient d'utilisation, ressorts hélicoïdaux (dimensionnement, flambage, matériaux), poutres d'égale résistance, ressorts de rotation, **combinaison de ressorts par égalité d'énergie**, **oscillateurs à 1 DDL (fréquence propre par $k_{eq}$ et $m_{eq}$ ou $J_{eq}$)**.
> Série 10 (Ex 10.1 à 10.9), Série 12 (Ex 12.6, 12.13, 12.15, partie oscillateurs). Examens : Henein 2018 Ex 2, Henein janvier 2026 Ex 4.
> Prérequis : [[05_Deformation_Axiale_Thermique_Energie]] (énergie $\tfrac12 Kx^2$, série/parallèle), [[07_Torsion]] ($I_p$, $G$), [[11_Fleche_Des_Poutres]] et [[12_Lames_Flexibles_Raideurs]] (flèche d'une poutre, raideur d'une lame), [[15_Flambage]] (longueur efficace).
> Exclusions : aucune remarque « pas à l'examen » dans ces slides. Les p. 3-4, 7-9, 12-13, 15-16, 29, 31, 35-36 sont des photos d'applications (une ligne chacune).
> Aucune question de clicker dans ces slides.

## Intuition

> [!tip] Un ressort est un réservoir d'énergie avec une règle de prix
> Pousser un ressort de $x$ coûte l'énergie $W=\int F\,dx$ (l'aire sous la courbe $F(x)$). Pour un ressort linéaire, $W=\tfrac12Kx^2$. **Toute la section « combinaison de ressorts » n'est que cette phrase** : deux montages sont équivalents s'ils stockent la même énergie pour le même déplacement (p. 39).

> [!tip] Un ressort est une poutre dont on choisit comment la charger
> Barre en traction, lame en flexion, barre ou fil en torsion : on écrit la contrainte maximale, on en tire la force admissible, la loi de Hooke donne la raideur, et $W=\tfrac12 F_{adm}x_{adm}$ donne l'énergie. Le tableau de la p. 40 n'est que ça, six fois. La seule différence entre les montages est **quelle fraction du volume travaille à la contrainte maximale** : c'est le coefficient d'utilisation $\eta_A$.

> [!tip] Pourquoi la traction stocke le plus
> En traction toute la matière est à $\sigma_{max}$ : $\eta_A=1$. En flexion, seules les fibres du bord y sont (le cœur ne travaille presque pas) : $1/3$. Si de plus le moment décroît le long de la poutre (encastrée-libre), seule la racine est chargée au maximum : $1/9$. Une poutre d'égale résistance (p. 33-36) supprime ce deuxième facteur et remonte à $1/3$.

> [!tip] Un ressort mou, c'est une fréquence basse
> $f_0=\dfrac1{2\pi}\sqrt{k/m}$, et $k/m=g/x_0$ où $x_0$ est la flèche statique sous le poids. Un système qui s'affaisse de 25 cm sous son poids oscille à 1 Hz. Isoler des vibrations de fréquence $f$ demande $f_0<f/\sqrt2$, donc un ressort très mou (grande flèche statique).

> [!tip] Réduire un oscillateur compliqué à « une masse sur un ressort »
> On choisit **une** coordonnée de mouvement. Tout ce qui bouge est relié à cette coordonnée par la cinématique. On cherche alors la raideur équivalente (énergie élastique) et la masse ou l'inertie équivalente (énergie cinétique). Ensuite c'est la formule $f=\frac1{2\pi}\sqrt{k/m}$. Les deux examens Henein (2018, 2026) font exactement cela.

## Définitions & formules

### Fonctions typiques des ressorts (S10, p. 2-4)
1. **Exercer une force précise** $F$ sur une pièce.
   - Force « constante » : ressort de rappel (frein de vélo, dérailleur, p. 3), ressort de précharge de roulements à billes (p. 4).
   - Force fonction du déplacement : linéaire (raideur $k$ constante, ressort d'un oscillateur harmonique) ou non linéaire (mécanismes bistables).
2. **Stocker de l'énergie** $W$ sous forme élastique et la restituer (barillet de montre).
3. **Filtrer les vibrations** entre pièces (isolation sismique, suspension de véhicule).

**Pourquoi un ressort donne une force « presque constante ».** Un ressort de raideur $k$ précontraint de $x_p$ exerce $F=kx_p$. Si le jeu de montage varie de $\pm\delta$, la force varie de $\pm k\delta$, soit en relatif $\pm\delta/x_p$. Donc : ressort **mou** (petit $k$) et **grande** précompression $x_p$ (donc long) : la force reste proche de $F_0$ malgré les tolérances.

### Oscillateur harmonique et relation flèche-fréquence (S10, p. 5-7)
Masse $m$ sur ressort $k$, déplacement $x(t)$, sans amortissement :
$$m\ddot x=-kx\ \Rightarrow\ x(t)=X\cos(\omega_0t+\varphi),\qquad \boxed{\omega_0=\sqrt{\frac km}}\ [\mathrm{rad/s}],\quad \boxed{f_0=\frac1{2\pi}\sqrt{\frac km}}\ [\mathrm{Hz}],\quad T=\frac1{f_0}$$
- Si la raideur est constante (ressort parfaitement linéaire) et l'amortissement nul, **$f_0$ ne dépend pas de l'amplitude** $X$. C'est ce qui permet d'en faire une base de temps (montre mécanique). Vitesse : $\dot x=-\omega_0X\sin(\omega_0t+\varphi)$ d'amplitude $\omega_0X$.
- **Balancier spiral** (p. 7, montre Omega) : oscillateur de rotation, $f_0=\frac1{2\pi}\sqrt{K_\alpha/J}$. Spiral en silicium recouvert d'oxyde pour compenser l'effet de la température sur la raideur angulaire.

**Flèche statique sous gravité** (p. 6) : la masse suspendue $m$ allonge le ressort de $x_0=mg/k$, donc $k/m=g/x_0$ et
$$\boxed{f_0=\frac1{2\pi}\sqrt{\frac g{x_0}}\ \approx\ \frac1{2\sqrt{x_0}}}\qquad(g\approx\pi^2\ \mathrm{m/s^2},\ x_0\ \text{en m})$$
Vérification : $g/\pi^2=9.81/9.87=0.994$, donc l'approximation est à 0.3 % sur $f_0$. Inversement $x_0=1/(4f_0^2)$.

| $f_0$ | 1 Hz | 10 Hz | 100 Hz | 1000 Hz |
|---|---|---|---|---|
| $x_0$ | 25 cm | 2.5 mm | 25 µm | 0.25 µm |

(recalculé : $x_0=1/(4f_0^2)$ donne 0.25 m, 2.5 mm, 25 µm, 0.25 µm). Exemple de la slide : plongeoir qui fléchit de 25 cm sous un nageur, $f_0\approx 1/(2\sqrt{0.25})=1$ Hz (exact : 0.997 Hz).

### Stockage d'énergie : arc, barillet (S10, p. 8-11)
- **Arc** (p. 8-10) : 1. l'énergie élastique est stockée dans l'arc en flexion, 2. elle est restituée en énergie cinétique de la flèche. Même principe que la butée élastique et le propulseur de la série (Ex 10.1, 10.2).
- **Barillet de montre** (p. 11) : un ressort-spirale (1) enroulé dans le barillet (3), remonté par l'arbre (2). Le graphe couple-rotation montre l'armage (a) et la décharge (b) : un **plateau de couple presque constant** sur le « domaine utile » (de l'ordre de 2 à 6 tours, lecture du graphe), le couple remonte vite en fin de course. L'écart entre (a) et (b) vient du frottement entre spires.
- La capacité d'un ressort se mesure par l'énergie admissible par unité de volume ou de masse (voir $\eta_A$ ci-dessous).

### Isolation vibratoire (S10, p. 12-16)
Montage : masse $m$ posée sur ressort $k$ et amortisseur $c$, la base bouge de $e(t)=E\cos\omega t$ (route, sol), la masse de $x(t)$.
$$m\ddot x=-k(x-e)-c(\dot x-\dot e)$$
Grandeurs sans dimension : pulsation relative $\beta=\omega/\omega_0$, amortissement relatif $\eta=\dfrac c{2m\omega_0}$ (noté $\zeta$ ailleurs). **Facteur d'amplification dynamique (transmissibilité)** :
$$\boxed{\mu_2=\frac XE=\sqrt{\frac{1+4\eta^2\beta^2}{(1-\beta^2)^2+4\eta^2\beta^2}}},\qquad \mu_{dB}=20\log_{10}\frac XE,\quad \frac XE=10^{\mu_{dB}/20}$$
Propriétés (vérifiées numériquement) :
- $\beta\to0$ : $\mu_2=1$ (la masse suit la base).
- **Résonance** vers $\beta\approx1$ : $\mu_2\approx\dfrac1{2\eta}$ si $\eta$ petit (10 pour $\eta=0.05$, 5 pour $0.1$).
- **Toutes les courbes passent par $\mu_2=1$ en $\beta=\sqrt2$**, quel que soit $\eta$ (le dénominateur et le numérateur sont alors égaux).
- **Isolation** seulement pour $\beta>\sqrt2$, c'est-à-dire $f_0<f_{exc}/\sqrt2$. Au-delà, $\mu_2<1$.
- Sans amortissement, en $\beta=3$ : $\mu_2=1/(\beta^2-1)=1/8$, soit $-18$ dB. Avec amortissement fort, l'isolation **se dégrade** en haute fréquence : en $\beta=3$, $\mu_2=0.13$ ($\eta=0.05$) contre $0.61$ ($\eta=1$). L'amortisseur protège la résonance mais coûte en haute fréquence.
- $-20$ dB = facteur 10, $-40$ dB = facteur 100.

Applications : suspension de véhicule (ressort hélicoïdal 1 + amortisseur 2, p. 12-13). Sol qui vibre sous un appareil de précision (p. 15) : sources 10-200 Hz (machines), 15-100 Hz (trafic), > 20 Hz (acoustique), 5-50 Hz (résonance des planchers), 0.1-5 Hz (balancement des immeubles hauts), table posée sur ressorts et amortisseurs. Poutrelle du synchrotron ESRF, Grenoble (p. 16) : amortisseurs ajoutés à la poutre des aimants, les pics du spectre de déplacement baissent (une ligne suffit).

> [!example] (Complément) Dimensionner un isolateur
> Vibration du sol à $f=5$ Hz. Il faut $f_0<5/\sqrt2=3.5$ Hz, donc $x_0=1/(4f_0^2)>20$ mm de flèche statique. Un ressort plus raide (par exemple $x_0=2.5$ mm, $f_0=10$ Hz) **amplifierait** la vibration à 5 Hz ($\beta=0.5$).

### Hooke, raideur tangente et sécante (S10, p. 17-19)
- Hooke (1676), anagramme « ceiiinosssttuv » = « *ut tensio, sic vis* » : telle l'extension, telle la force. Le tableau noir (p. 18) relie la droite $F=kx$ au **potentiel interatomique** $W(r)$ (minimum en $r_0$) : un ressort, c'est des liaisons atomiques tirées ou compressées ; $k$ est la courbure du potentiel en $r_0$, d'où le comportement linéaire pour de petits déplacements. Les trois dessins (poutre encastrée qui fléchit, empilement d'atomes à $r_1,r_0,r_2$, élément de matière) montrent que flexion, traction, torsion sont le même phénomène à des échelles différentes.
- Caractéristique force-déformation $F(x)$ ; énergie $W=\int_0^{x}F\,dx$.
$$\text{raideur tangente } k=\frac{dF}{dx},\qquad \text{raideur sécante } k_s=\frac Fx$$
Pour un ressort linéaire $k=k_s=K$. Pour un ressort non linéaire (bistable, ressort à raideur variable) les deux diffèrent. **La fréquence propre pour de petites oscillations autour d'un point d'équilibre utilise la raideur tangente en ce point.**
- Grandeurs **admissibles** (limites avant plastification) : contrainte $\sigma_{adm}$ (ou $\tau_{adm}$), force $F_{adm}$ (ou moment $M_{adm}$), course $x_{adm}$ (ou angle $\alpha_{adm}$), énergie $W_{adm}$, et le **coefficient d'utilisation** $\eta_A$.
- Courbe $\sigma(\varepsilon)$ de la p. 21 : limite d'élasticité conventionnelle $R_{p0.01}$, limite $R_e$, résistance $R_m$. On prend $\sigma_{adm}$ sous la limite élastique du matériau.

### Tige en traction (S10, p. 21)
Barre de longueur $l$, section $S$, module $E$ :
$$F_{adm}=\sigma_{adm}S,\quad x_{adm}=\frac{l\,\sigma_{adm}}E=l\,\varepsilon_{adm},\quad k=\frac{SE}l,\quad W_{adm}=\frac{\sigma_{adm}^2Sl}{2E}=\frac{\sigma_{adm}^2V}{2E}$$
Ce $W_{adm}=\sigma^2V/(2E)$ est la **référence** : l'énergie maximale que le matériau peut stocker par unité de volume est $\sigma_{adm}^2/(2E)$.

### Coefficient d'utilisation (S10, p. 23)
Pour tout autre ressort on définit $\eta_A$ par rapport à la tige en traction **de même volume et de même $\sigma_{max}$** :
$$\boxed{W_{adm}=\eta_A\,\frac{\sigma_{max}^2\,V}{2E}}$$
Valeurs de la slide : plaque sur deux appuis chargée au milieu $\approx0.09$ (**le calcul donne $1/9=0.111$**, voir Pièges), ressort conique ou à ruban $\approx0.2$, ressort à lames d'égale résistance $1/3$, barre de torsion $\approx1/3$, ressort hélicoïdal $\approx1/3$, tige en traction $1$, empilement de la dernière colonne $1.62$ (valeur $>1$ : la slide ne dit pas pourquoi ; (Complément) probablement un ressort à anneaux dont une part de l'énergie est dissipée par frottement, ce n'est plus de l'énergie élastique restituée).

**Pourquoi ces valeurs** (calculé) : $\eta_A$ = (moyenne dans le volume de $(\sigma/\sigma_{max})^2$) × (facteur de conversion si on mesure en $\tau$ au lieu de $\sigma$).

| Sollicitation | Moyenne de $(\sigma/\sigma_{max})^2$ | $\eta_A$ |
|---|---|---|
| Traction | 1 (tout le volume à $\sigma_{max}$) | 1 |
| Flexion pure | $\sigma\propto y$ : moyenne de $(2y/h)^2$ sur l'épaisseur $=1/3$ | 1/3 |
| Flexion simple, encastrée-libre ($b,h$ constants) | $\sigma\propto y\cdot x$ : $\tfrac13\times\tfrac13$ | 1/9 |
| Poutre d'égale résistance | $\sigma$ de surface constant le long de la poutre : seul reste le facteur d'épaisseur | 1/3 |
| Torsion (barre ou fil rond) | $\tau\propto r$ : moyenne de $(r/c)^2$ sur le disque $=1/2$ ; puis conversion $\tau=\sigma/2$, $G=E/2.6$ : facteur $2.6/4=0.65$ | $0.5\times0.65=0.325\approx1/3$ |

### Tableau synthétique, vérifié cellule par cellule (S10, p. 40)
Méthode unique pour remplir chaque ligne : (1) $\sigma_{max}$ (ou $\tau_{max}$) en fonction de la charge $\Rightarrow F_{adm}$ ou $M_{adm}$ ; (2) Hooke $\Rightarrow K$ ; (3) $x_{adm}=F_{adm}/K$ ; (4) $W_{adm}=\tfrac12F_{adm}x_{adm}$ (ou $\tfrac12M\alpha$) ; (5) $\eta_A=W_{adm}/(\sigma^2V/2E)$.
Conventions de la slide : $E$ module de Young, $G=E/2.6$ module de glissement, $\sigma$ contrainte admissible, $\tau=\sigma/2$ cisaillement admissible (Tresca), $I=bh^3/12$ (rectangle), $I_p=\pi d^4/32$ (rond), $n$ nombre de spires. $K$ [N/m], $K_\alpha$ [N m/rad], $x$ [m], $\alpha$ [rad], $F$ [N], $M$ [N m], $W$ [J].

| Cas | $K$ ou $K_\alpha$ | $x_{adm}$ ou $\alpha_{adm}$ | $F_{adm}$ ou $M_{adm}$ | $W_{adm}$ | $\eta_A$ |
|---|---|---|---|---|---|
| Traction, plaque $b\times h$, long. $l$ | $\dfrac{Ebh}l$ | $\dfrac{\sigma l}E$ | $\sigma bh$ | $\dfrac{\sigma^2bhl}{2E}$ | 1 |
| Traction, barre ronde $d$ | $\dfrac{E\pi d^2}{4l}$ | $\dfrac{\sigma l}E$ | $\dfrac{\sigma\pi d^2}4$ | $\dfrac{\sigma^2\pi d^2l}{8E}$ | 1 |
| Flexion pure (moment $M$ en bout) | $K_\alpha=\dfrac{Ebh^3}{12\,l}$ | $\alpha=\dfrac{2\sigma l}{Eh}$ | $M=\dfrac{\sigma bh^2}6$ | $\dfrac{\sigma^2bhl}{6E}$ | 1/3 |
| Flexion simple (force $F$ en bout) | $\dfrac{Ebh^3}{4\,l^3}$ | $x=\dfrac{2\sigma l^2}{3Eh}$ | $F=\dfrac{\sigma bh^2}{6l}$ | $\dfrac{\sigma^2bhl}{18E}$ | 1/9 |
| Torsion, barre ronde | $K_\alpha=\dfrac{G\pi d^4}{32\,l}$ | $\alpha=\dfrac{2\tau l}{Gd}$ | $M=\dfrac{\tau\pi d^3}{16}$ | $\dfrac{\tau^2\pi d^2l}{16G}$ | $\approx1/3$ |
| Torsion, ressort hélicoïdal ($n$ spires, $D$, $d$) | $\dfrac{Gd^4}{8nD^3}$ | $x=\dfrac{n\tau\pi D^2}{Gd}$ | $F=\dfrac{\tau\pi d^3}{8D}$ | $\dfrac{n\tau^2\pi^2d^2D}{16G}$ | $\approx1/3$ |

**Vérification** (sympy, chaque cellule recalculée : toutes les cellules de la slide sont justes). Pour mémoire, les trois étapes sur deux lignes :
- Flexion simple : $\sigma=\dfrac{M}{I}\dfrac h2=\dfrac{6Fl}{bh^2}\Rightarrow F_{adm}$ ; flèche d'un porte-à-faux $x=\dfrac{Fl^3}{3EI}=\dfrac{4Fl^3}{Ebh^3}\Rightarrow K=\dfrac{Ebh^3}{4l^3}$ ; $x_{adm}=F_{adm}/K=\dfrac{2\sigma l^2}{3Eh}$ ; $W=\tfrac12F_{adm}x_{adm}=\dfrac{\sigma^2bhl}{18E}$.
- Torsion barre : $\tau=\dfrac{Tc}{I_p}=\dfrac{16T}{\pi d^3}\Rightarrow M_{adm}$ ; $\alpha=\dfrac{Tl}{GI_p}=\dfrac{32\,Tl}{G\pi d^4}\Rightarrow K_\alpha$ et $\alpha_{adm}=\dfrac{2\tau l}{Gd}$ ; $W=\tfrac12M\alpha=\dfrac{\tau^2\pi d^2l}{16G}$ (voir [[07_Torsion]]).

> [!note] Le « 1/3 » de la torsion, que dit vraiment la définition ?
> La définition est $W=\eta_A\,\sigma_{max}^2V/(2E)$ : **$\sigma$ et $E$**, pas $\tau$ et $G$. Avec $V=\pi d^2l/4$ et $W=\tau^2\pi d^2l/(16G)$ :
> - $\eta_A=\dfrac{E}{8G}\cdot\dfrac{\tau^2}{\sigma^2}\cdot 4=\dfrac{E}{8G}$ en posant $\tau=\sigma/2$ (Tresca). Avec $G=E/2.6$ : $\eta_A=2.6/8=\mathbf{0.325}$, soit $13/40\approx1/3$. Avec $G=\dfrac E{2(1+\nu)}$, $\nu=0.3$ : $\eta_A=(1+\nu)/4=0.325$ aussi.
> - Si on avait mesuré en cisaillement ($W=\eta\,\tau^2V/2G$), on trouverait exactement $\mathbf{1/2}$ : c'est la moyenne de $(r/c)^2$ sur le disque, parce que $\tau\propto r$ et que le centre travaille peu.
> - Le « $\approx1/3$ » de la slide est donc un arrondi de $0.325$, valable seulement dans la convention $\tau=\sigma/2$ et $G=E/2.6$. Pareil pour le ressort hélicoïdal (même fil en torsion). Le signe « $\approx$ » est justifié.

### Ressort hélicoïdal de traction-compression (S10, p. 22)
**Hypothèse** : le fil de diamètre $d$, enroulé en $n$ spires de diamètre moyen $D$, travaille en **torsion pure** (on néglige le cisaillement direct dû à $F$ et la courbure du fil ; (Complément) la correction de Wahl les ajoute, non au programme).
1. La force $F$ au bras de levier $D/2$ crée dans le fil le couple de torsion $M_t=FD/2$.
2. $\tau_{max}=\dfrac{16M_t}{\pi d^3}=\dfrac{8FD}{\pi d^3}\ \Rightarrow\ F_{adm}=\dfrac{\tau_{adm}\pi d^3}{8D}$.
3. Longueur du fil $\ell=n\pi D$. Angle de torsion du fil $\varphi=\dfrac{M_t\ell}{GI_p}=\dfrac{16\,FnD^2}{Gd^4}$. La flèche vaut $x=\varphi\,D/2=\dfrac{8FnD^3}{Gd^4}$.
$$\boxed{K=\frac Fx=\frac{Gd^4}{8nD^3}},\quad F_{adm}=\frac{\tau_{adm}\pi d^3}{8D},\quad x_{adm}=\frac{n\tau_{adm}\pi D^2}{Gd},\quad W_{adm}=\frac{n\tau_{adm}^2\pi^2d^2D}{16G}$$
Proportionalités : $K\propto d^4/(nD^3)$, $F_{adm}\propto d^3/D$, $x_{adm}\propto nD^2/d$, $W_{adm}\propto nd^2D$.
Symboles : $F$ force axiale, $x$ flèche, $d$ diamètre du fil, $D$ diamètre **moyen**, $n$ nombre de spires (actives), $G$ module de glissement, $\tau_{adm}$ cisaillement admissible.

### Table de ressorts de Clavel (S10, p. 24-25)
La p. 24 est un abaque du polycopié EPFL « Composants de la microtechnique » (Clavel, 2003) pour ressorts de traction-compression. **Lecture** : ligne = diamètre du fil $d$ (mm), colonne = diamètre **extérieur** $D_a=D+d$ (mm) ; chaque case contient $P$ (force admissible, en **cN**, 100 cN = 1 N) et $f./sp.$ (flèche **par spire** à $P$, en mm). Valable pour une spire : pour $n$ spires, flèche $=n\times f./sp.$ et raideur $k=P/(n\cdot f./sp.)$. Les valeurs entre parenthèses (diamètres non normalisés) et en dehors des limites de la table sont à éviter. Pied de table : $\tau'_2=700\ \mathrm{MN/m^2}$.

### Dimensionnement d'un ressort hélicoïdal, exemple (S10, p. 25)
Cahier des charges : compression, force à transmettre 5 N, cylindre disponible Ø 6 mm, raideur **la plus faible possible**.
1. Encombrement : $D_a<6$ mm.
2. Raideur faible $\Rightarrow$ $K\propto d^4/D^3$ : **maximiser $D_a$** : on préselectionne $D_a=5$ mm (colonne 5, car 6 est exclu).
3. Force : $F_{adm}>5$ N $\Rightarrow$ $d\ge0.5$ mm dans la colonne 5 : la case $d=0.45$ donne $P=500$ cN $=5.00$ N, pas strictement supérieur, donc on passe à $d=0.5$ (case verte de la table : $P=695$ cN, $f./sp.=1.01$ mm).
4. Raideur faible $\Rightarrow$ **minimiser $d$** : $d=0.5$ mm.
5. Conclusion : $\tau_{adm}=700$ MPa, $d=0.5$ mm, $D=D_a-d=4.5$ mm.
Recalcul : $F_{adm}=\dfrac{\tau\pi d^3}{8D}$ avec $\tau=640$ MPa donne $6.98$ N, cohérent avec $6.95$ N de la table (avec 700 MPa on trouverait 7.64 N, voir Pièges). Raideur par spire $=6.95/1.01=6.9$ N/mm, donc $k=6.9/n$ N/mm pour $n$ spires.

### Ressort hélicoïdal de compression : limites (S10, p. 26-29)
- Cas de charge : poutre en torsion pure. Caractéristique force-déformation **linéaire**.
- Rigidité $k=\dfrac Fx\cong\dfrac{Gd^4}{8nD^3}$, force admissible $F_{adm}\cong\dfrac{\tau_{adm}\pi d^3}{8D}$.
- **Limite de course** : la longueur comprimée limite $L_c$ est atteinte quand les spires sont **jointives**. Notations du dessin : $L_0$ longueur à vide, $L_n$ longueur sous charge maximale $F_n$, $L_c$ longueur bloquée, $s_c$ course jusqu'au blocage.
- **Limite d'intégration** : si $L_0\ge5D_m$ il y a risque de **flambage**.
- **Limite de fabrication** : le pas $S_W\le\frac25D_m$ (pour faciliter la fabrication).
- **Extrémités** (p. 29) : a) et b) spires d'extrémité rapprochées (fermées, appuyées ou meulées), c) spires coniques ou spirales ; photos de longueurs libres $260\to50$ mm et $325\to115$ mm : la longueur bloquée est bien plus petite que la longueur libre.

### Flambage des ressorts de compression (S10, p. 27-28)
Un ressort long se comporte comme une colonne : il peut partir de côté (voir [[15_Flambage]]). Grandeurs : flèche critique $s_k$, **indice de mode de flambage** $\nu$ (c'est le coefficient de longueur efficace d'Euler : $L_{eff}=\nu L_0$), longueur à vide $L_0$, diamètre moyen $D_m$.
- Conditions d'appui dessinées : $\nu=2$ (un bout encastré, l'autre libre), $\nu=1$ (deux articulations, ou guidé aux deux bouts), $\nu=0.7$ (encastré-articulé), $\nu=0.5$ (encastré aux deux bouts).
- **Abaque** : en abscisse $\nu L_0/D_m$, en ordonnée $s_k/L_0$ (compression relative critique). Lecture : pour $\nu L_0/D_m\le2.633$ il n'y a **pas de risque** tant que $s_k/L_0\le0.808$ ; au-delà, la compression relative admissible sans flambage décroît fortement quand l'élancement $\nu L_0/D_m$ augmente (zone « sécurité au flambage » sous la courbe, « risque de flambage » au-dessus).
- **Remèdes** (p. 28) : guider le ressort sur une tige intérieure, dans un alésage extérieur, ou les deux. Garder de la place pour la course.

### Ressort hélicoïdal de traction (S10, p. 30-31)
- Cas de charge : poutre en torsion pure. Même $k\cong\dfrac{Gd^4}{8nD^3}$ et $F_{adm}\cong\dfrac{\tau_{adm}\pi d^3}{8D}$.
- **Limite de course** : la contrainte admissible en torsion du matériau.
- **Limite d'intégration** : il faut des butées pour éviter la surcharge.
- **Limite de fabrication** : **précontrainte** $F_0$ (spires enroulées jointives et serrées : le ressort ne s'allonge qu'au-delà de $F_0$), longueur du corps $L_K\ge D_m+d$ (lecture de la slide), rapport $D_m/d$ entre 5 et 20.
- Boucles d'extrémité (p. 31) : les types **b) et h)** sont les plus standards. Une boucle est un point faible (flexion locale du fil) : on en tient compte à part, non traité.
- Ligne force-course : $F(s)=F_0+ks$ pour $F>F_0$, courbe d'une droite décalée par la précontrainte.

### Matériaux usuels (S10, p. 32)
Source : Clavel 2003. Unités de la slide « MN/m² » = MPa.

| Matériau | $E$ [MPa] | $G$ [MPa] | $R_m$ [MPa] | $\sigma_{max}$ flexion | $\tau_{max}$ torsion |
|---|---|---|---|---|---|
| C75S+C+QT(+LC), fil | 210 000 | ≈ 83 000 | voir graphe DIN 17223 II | ≈ 1200 | 1000 |
| X12CrNi17-7, fil | 194 000 | ≈ 71 000 | 2200 ($d=0.3$), 2000 (0.5), 1900 (1.0), 1700 (2.0) | ≈ 850 à ≈ 750 | 700 |
| CuSn8-H, fil | ≈ 112 000 | ≈ 42 000 | 950 | 400 | 300 |
| CuNi18Zn20-H, fil | ≈ 135 000 | ≈ 45 000 | 800 | 350 | 250 |
| CuBe2 traité 3 h à 320 °C, fil ou bande | ≈ 134 000 | ≈ 45 000 | 1200 | 700 | 450 |
| C75S+C+QT, bande | 210 000 | ≈ 83 000 | 1800 ($s<0.25$), 1600 ($<0.5$), 1500 ($<1$) | 850 à 700 | |
| X12CrNi18-8 traité 4 h à 425 °C, bande | 194 000 | ≈ 71 000 | 2600 ($s<0.1$, valeur exceptionnelle) | ≈ 2000 | |
| NIVAROX, bande $s=0.1$ | 190 000 | ≈ 70 000 | 2000 | ≈ 1500 | |

Graphe : $R_m$ du fil d'acier à ressort (DIN 17223 qualité II) décroît par paliers de ≈ 2800 MPa ($d<0.2$ mm) à ≈ 2300 MPa ($d\approx1.6$ mm) : un fil fin est plus résistant (écrouissage du tréfilage). Rapport $E/G$ : 2.5 à 3.0 selon le matériau, donc $G\approx E/2.6$ est une moyenne ; les séries utilisent $G=E/(2(1+\nu))=80.8$ GPa pour l'acier ($E=210$ GPa, $\nu=0.3$) ou 81 GPa.

### Poutres d'égale résistance à la flexion (S10, p. 33-36)
Poutre encastrée de longueur $l$, force $F$ à l'extrémité, $x$ mesuré **depuis la force**. Section constante : $\sigma_{max}(x)=\dfrac{6Fx}{bh^2}$ croît linéairement vers l'encastrement : la matière près de l'extrémité est **sous-utilisée**.
**Idée** : adapter la section pour que $\sigma_{max}$ soit **constant** le long de $x$ : $\dfrac{6Fx}{b(x)h(x)^2}=\text{cste}$. Trois solutions (calculées) :

| Profil | Loi | Remarque |
|---|---|---|
| Hauteur parabolique ($b$ constant) | $h(x)=h\sqrt{x/l}$ | $\delta=\dfrac{8Fl^3}{Ebh^3}$, $V=\tfrac23bhl$ |
| Largeur triangulaire ($h$ constant) | $b(x)=b_{max}\dfrac xl$ | $\delta=\dfrac{6Fl^3}{Ebh^3}$, $K=\dfrac{Ebh^3}{6l^3}$, $V=\tfrac12bhl$ |
| Largeur trapézoïdale | $b(x)=(b_{max}-b_{min})\dfrac xl+b_{min}$ | pointe tronquée pour pouvoir appliquer la force |

Pour les trois, $\sigma_{max}=\dfrac{6Fl}{bh^2}$ (à la racine) en tout point et $\eta_A=\mathbf{1/3}$ (calculé) : on stocke 3 fois plus d'énergie par rapport à $\sigma^2V/2E$ que le porte-à-faux uniforme ($1/9$).
**Ressort à lames** (p. 34) : un triangle de largeur $b$ à la racine est découpé en tranches parallèles, qu'on empile : on obtient un empilement de lames de même hauteur, de longueurs étagées (en pratique des lames de largeur égale $b_B$, la plus longue au centre où est appliquée la force $2F$ et deux extrémités chargées par $F$, appui central de largeur $b_B=b_{min}$). C'est la forme du ressort à lames des camions : on a la raideur et l'égale résistance du triangle sous forme compacte.
**Application** (p. 35-36) : capteur de couple pour vélo (pédalier EPFL, brevet Henein 2000) : les bras de la roue sont des poutres à **profil parabolique** dont les contraintes sont quasi constantes (calcul par éléments finis).

### Ressorts en rotation : poutres en flexion (S10, p. 37-38)
- **Ressort spiral** (p. 37) : lame de largeur $b$, épaisseur $h$ (t sur le dessin), longueur développée $\ell$, enroulée en spirale entre un rayon intérieur $r_i$ et extérieur $r_a$. Chaque point de la lame est en **flexion pure** : on applique la ligne « flexion pure » du tableau : $K_\alpha=\dfrac{Ebh^3}{12\ell}$, $\alpha_{adm}=\dfrac{2\sigma\ell}{Eh}$, $M_{adm}=\dfrac{\sigma bh^2}6$, $\eta_A=1/3$. Deux modes : ressort encastré au centre et libre à l'extérieur, ou ressort de **barillet** à deux tambours (dessin de droite, p. 37).
- **Ressort hélicoïdal de rotation** (ressort de torsion, p. 38, frein de vélo) : spires enroulées sur un diamètre $D_m$, jambes qui reçoivent des forces $F_1\dots F_n$ à un rayon $R$ pour des angles $\theta_1\dots\theta_n$. Le fil est en **flexion** (et non en torsion). (Complément) fil rond : $K_\alpha=\dfrac{Ed^4}{64\,n\,D_m}$ (moment $M$ sur la longueur de fil $\ell=n\pi D_m$, $\alpha=M\ell/EI$), $\sigma=\dfrac{32M}{\pi d^3}$.

### Combinaison de ressorts : une seule idée, l'égalité des énergies (S10, p. 39)
**Principe.** Deux montages sont équivalents si, pour le même déplacement $x$ (ou le même angle $\alpha$), ils stockent la même énergie élastique :
$$\boxed{\tfrac12K_{eq}x^2=\sum_i\tfrac12K_ix_i^2}\qquad\left(\tfrac12K_{\alpha,eq}\alpha^2=\sum_i\tfrac12K_ix_i^2\right)$$
On exprime chaque $x_i$ en fonction de $x$ (cinématique), on remplace, on simplifie $\tfrac12x^2$. C'est tout. La cinématique est la seule chose à comprendre dans chaque cas.

| Montage | Cinématique | Résultat (de l'énergie) |
|---|---|---|
| Parallèle (même $x$) | $x_1=x_2=x$ | $K_{eq}=K_1+K_2$ |
| Série (même force) | $F=K_1x_1=K_2x_2$, $x=x_1+x_2$, donc $x_1=\dfrac{K_2}{K_1+K_2}x$ | $K_{eq}=\dfrac{1}{\frac1{K_1}+\frac1{K_2}}=\dfrac{K_1K_2}{K_1+K_2}$ |
| Ressort $K$ à distance $r$ d'un pivot (rotation) | $x=r\alpha$ | $K_{\alpha,eq}=\dfrac M\alpha=K\,r^2$ |
| Deux ressorts à $r$ du pivot, de part et d'autre | chacun $x=r\alpha$ | $K_{\alpha,eq}=2Kr^2$ |
| Levier : ressort $k$ à distance $b$ du pivot, force $F$ à distance $a$ | $x_{ressort}=x\,\dfrac ba$ | $K_{eq}=\dfrac Fx=k\left(\dfrac ba\right)^2$ |
| Courroie sur poulie de rayon $r$ avec deux ressorts $K$ | chaque ressort s'allonge de $r\alpha$ | $K_{\alpha,eq}=2Kr^2$ |
| Poulie à deux rayons ($r$ petit, $R$ grand) : $K$ relié au déplacement $x$, $k$ relié via le rayon $r$ | $x_K=x$, $x_k=x\,\dfrac rR$ | $K_{eq}=K+k\left(\dfrac rR\right)^2$ |

**Règle mnémotechnique** : un ressort vu **à travers un levier** (ou un rapport de rayons) compte avec le **carré** du rapport des déplacements : le déplacement ne passe qu'une fois, l'effort aussi (d'où deux facteurs).
Remarque de la slide : en parallèle les deux ressorts doivent rester **tous deux tendus** (si un ressort se détend jusqu'à perdre le contact, la formule ne s'applique plus).

### Oscillateur à 1 DDL : $k_{eq}$, $m_{eq}$, $J_{eq}$ (S10, p. 5, 39 ; Séries 10 et 12, exams 2018 et 2026)
Un système à **un seul degré de liberté** se décrit par une coordonnée $q$ (déplacement $x$ ou angle $\theta$). Il est équivalent à une masse $m_{eq}$ sur un ressort $k_{eq}$ :
$$E_{el}=\tfrac12k_{eq}q^2,\qquad E_{cin}=\tfrac12m_{eq}\dot q^2\ \ (\text{ou }\tfrac12J_{eq}\dot\theta^2)$$
$$\boxed{f=\frac1{2\pi}\sqrt{\frac{k_{eq}}{m_{eq}}}=\frac1{2\pi}\sqrt{\frac{K_{\alpha,eq}}{J_{eq}}}}$$
- **Raideur** : égalité des énergies **élastiques** (section précédente).
- **Masse ou inertie** : égalité des énergies **cinétiques**. Pour un point de masse $m$ qui va à la vitesse $v=\lambda\dot q$ : contribution $m\lambda^2$ à $m_{eq}$. Pour un solide en rotation à $\omega=\dot\theta$ : $\tfrac12J\omega^2$.
- Les deux doivent se faire **sur la même coordonnée** $q$.
- Même idée que l'inertie réduite d'une transmission : $J_r=\dfrac J{\eta\,i^2}$ ([[20_Transmissions_Rendement_Inertie_Reduite]]).

**Moments d'inertie usuels** (axe de rotation précisé), calculés par intégration :

| Corps (masse $m$) | Axe | $J$ |
|---|---|---|
| Masse ponctuelle à distance $r$ | l'axe | $mr^2$ |
| Barre fine de longueur $l$ | par **une extrémité** | $\dfrac{ml^2}3$ |
| Barre fine de longueur $l$ | par son centre | $\dfrac{ml^2}{12}$ |
| Disque plein de rayon $R$ | axe central | $\dfrac{mR^2}2$ |
| Anneau fin (tout à la distance $R$) | axe central | $mR^2$ |
| (Complément) Anneau épais $R_i,R_o$ | axe central | $\dfrac{m(R_i^2+R_o^2)}2$ |

**Théorème de Huygens-Steiner** (Complément, utile pour décaler un axe) : $J=J_G+md^2$. Exemple : barre fine par une extrémité $=\dfrac{ml^2}{12}+m\left(\dfrac l2\right)^2=\dfrac{ml^2}3$. Remarque d'échelle : une barre de masse $m$ et longueur $l$ a le même $J$ qu'une masse $m/3$ placée à son extrémité.

## Méthodes

> [!abstract] 1. Compléter ou vérifier une ligne du tableau p. 40 (Ex 10.3, formulaire)
> 1. Écrire la contrainte maximale de la sollicitation ($\sigma=\dfrac{N}{S}$, $\dfrac{M}{I}\dfrac h2$, $\dfrac{T}{I_p}\dfrac d2$) et en tirer $F_{adm}$ ou $M_{adm}$.
> 2. Raideur par Hooke de la sollicitation (traction $EA/l$, porte-à-faux $3EI/l^3$, flexion pure $EI/l$, torsion $GI_p/l$, hélicoïdal $Gd^4/8nD^3$).
> 3. $x_{adm}=F_{adm}/K$ ou $\alpha_{adm}=M_{adm}/K_\alpha$.
> 4. $W_{adm}=\tfrac12F_{adm}x_{adm}$ ; $\eta_A=W_{adm}\big/\dfrac{\sigma^2V}{2E}$.
> 5. En torsion, remplacer $\tau=\sigma/2$, $G=E/2.6$ **avant** de comparer à $\eta_A$.

> [!abstract] 2. Raideur équivalente par l'énergie (Ex 10.5 à 10.9, tous les « combinaisons »)
> 1. Choisir **une** coordonnée $x$ (ou $\alpha$) pour le système équivalent.
> 2. Écrire le déplacement de chaque ressort : $x_i=\lambda_ix$ (levier, rayon, poulie) ou $x_i=r_i\alpha$.
> 3. Vérifier le signe : un ressort étiré ou comprimé stocke la même énergie $\tfrac12Kx_i^2$ (le carré tue le signe).
> 4. $\tfrac12K_{eq}x^2=\sum\tfrac12K_i\lambda_i^2x^2\Rightarrow K_{eq}=\sum K_i\lambda_i^2$.
> 5. Si deux ressorts sont en **série**, trouver d'abord leur $K$ équivalent, puis appliquer l'étape 4. Contrôle : $K_{eq}$ en N/m (ou N m/rad) et dimensionnellement cohérent.
> 6. (Contrôle) $K_{\alpha,eq}$ en N m/rad ; $K_{eq}$ en N/m.

> [!abstract] 3. Choisir un ressort hélicoïdal dans la table (Ex 10.3, exemple p. 25)
> 1. Lister les contraintes : $D_a$ maxi (encombrement), $F$ à transmettre, raideur demandée.
> 2. Raideur la plus faible : $D_a$ le plus **grand** possible, $d$ le plus **petit** compatible avec la force (rappel $K\propto d^4/D^3$).
> 3. Lire dans la colonne $D_a$ la plus grande ligne $d$ telle que $P>F$ : la première case qui passe.
> 4. $D=D_a-d$, $k=P/(n\cdot f./sp.)$ avec $n$ spires, $W_{adm}=\tfrac12P\,(n\cdot f./sp.)$.
> 5. Contrôler avec les formules ($F_{adm}=\tau\pi d^3/8D$, $k=Gd^4/8nD^3$) : écart de l'ordre de 1 %.
> 6. Vérifier $L_0<5D_m$ (flambage), ou guider.

> [!abstract] 4. Énergie cinétique contre énergie admissible : butée, propulseur (Ex 10.1, 10.2)
> 1. $E_{cin}$ de la masse à la vitesse $v$ (translation $\tfrac12mv^2$, rotation $\tfrac12J_{eq}\omega^2$ avec **toutes** les masses, levier compris).
> 2. $W_{adm}$ du ressort (tableau p. 40).
> 3. Conclure : si $E_{cin}<W_{adm}$ le ressort reste élastique ; sinon il plastifie.
> 4. Course maximale : $\tfrac12kx_{max}^2=E_{cin}\Rightarrow x_{max}=\sqrt{2E_{cin}/k}$. Force $F_{max}=kx_{max}$. Accélération $a_{max}=F_{max}/m$.
> 5. **Propulseur** : on fait l'inverse : $W_{adm}=\tfrac12J_{eq}\omega^2\Rightarrow\omega=\sqrt{2W_{adm}/J_{eq}}$, $v=\omega\,l$.

> [!abstract] 5. Fréquence propre d'un oscillateur à 1 DDL (recette d'examen : Henein 2018 Ex 2, 2026 Ex 4 ; Ex 12.6, 12.13, 12.15)
> 1. **Choisir une coordonnée** unique : $x$ (translation) ou $\theta$ (rotation), souvent celle de la masse principale ou de l'extrémité d'un levier. Dessiner le déplacement de chaque pièce en fonction d'elle (rapport de bras, $x=l\theta$).
> 2. **$k_{eq}$ par l'énergie élastique** : $\tfrac12k_{eq}q^2=\sum\tfrac12k_ix_i^2$. En rotation : un ressort $k$ à la distance $r$ du pivot donne $kr^2$ ; deux ressorts en parallèle s'additionnent ; en série, $1/k$ s'additionnent.
> 3. **$m_{eq}$ ou $J_{eq}$ par l'énergie cinétique** : $\tfrac12m_{eq}\dot q^2=\sum\tfrac12m_iv_i^2+\sum\tfrac12J_i\omega_i^2$. Barre : $J=ml^2/3$ par un bout. Masse à la distance $r$ : $mr^2$.
> 4. $f=\dfrac1{2\pi}\sqrt{\dfrac{k_{eq}}{m_{eq}}}$ (ou $K_{\alpha,eq}/J_{eq}$).
> 5. **Comparer avec le cas de référence** : l'examen donne $f_a$ du cas (a) (3 Hz). Calculer les rapports $J/J_a$ et $k/k_a$ : $\dfrac{f}{f_a}=\sqrt{\dfrac{k/k_a}{J/J_a}}$, puis $f=f_a\times$ rapport. Les constantes $k$, $m$, $l$ disparaissent : pas besoin de les connaître.
> 6. Réponse = nombre de Hz. Contrôle : mettre $J$ et $k$ en unité de ceux du cas de référence ; si on double $k$, $f\times\sqrt2$ ; si on double $m$, $f/\sqrt2$.

> [!abstract] 6. Concevoir une isolation vibratoire (p. 12-16)
> 1. Fréquence d'excitation $f_{exc}$ à rejeter. 2. Choisir $f_0=\dfrac1{2\pi}\sqrt{k/m}<f_{exc}/\sqrt2$ (marge : $\beta=3$ donne $-18$ dB sans amortissement). 3. $k=m(2\pi f_0)^2$ ; flèche statique $x_0=1/(4f_0^2)$. 4. Amortissement : $\eta\approx0.1$-0.3 pour limiter la résonance au démarrage, mais l'isolation à haute fréquence baisse avec $\eta$ ($\mu_2\to2\eta/\beta$).

> [!abstract] 7. Équilibre de deux ressorts, ressort + poids (Ex 10.4)
> 1. Prendre pour origine la position qui absorbe le poids (le poids n'est alors qu'un décalage d'origine, on l'oublie).
> 2. Écrire chaque ressort comme une droite $F(x)$ et égaler les forces. Graphiquement : intersection des deux droites.
> 3. Contrôle « force brute » : écrire l'équilibre en repère absolu avec le poids.

> [!abstract] 8. Poutre d'égale résistance
> 1. $\sigma_{max}(x)=\dfrac{6Fx}{b(x)h(x)^2}=\text{cste}$. 2. Fixer $b$ ($h\propto\sqrt x$) ou $h$ ($b\propto x$). 3. Flèche : $\delta=\int\dfrac{Fx\cdot x}{EI(x)}dx$. 4. $\eta_A=1/3$.

## Exemples

> [!example] Plongeoir et $f_0\approx 1/(2\sqrt{x_0})$ (p. 6)
> Un nageur fait fléchir un plongeoir de $x_0=25$ cm. Analytique : $f_0=\dfrac1{2\pi}\sqrt{g/x_0}\approx\dfrac1{2\sqrt{x_0}}$. Numérique : $f_0=1/(2\sqrt{0.25})=1$ Hz (exact 0.997 Hz).

> [!example] Dimensionnement d'un ressort de compression (p. 25 = Ex 10.3 en version table)
> 5 N, $D_a<6$ mm, raideur minimale. Résultat : $d=0.5$ mm, $D_a=5$ mm, $D=4.5$ mm, $P=695$ cN. Détail dans la section « Dimensionnement » ci-dessus.

> [!example] Ex 10.1 : butée élastique (donnée reconstituée)
> Bille de masse $m=0.1$ kg à $v=4$ m/s (déduit de $E_{cin}=0.80$ J et $a_{max}=142.1\ \mathrm{m/s^2}$), arrêtée par un ressort hélicoïdal de rigidité $k=126.2$ N/m (les valeurs de $d,D,n$ ne sont pas dans la solution).
> 1. $E_{cin}=\tfrac12mv^2=0.80$ J. $E_{adm}=\dfrac{n\tau_{adm}^2\pi^2d^2D}{16G}=1.53$ J, avec $G=\dfrac E{2(1+\nu)}=80.8$ GPa. $E_{cin}<E_{adm}$ : le ressort reste élastique.
> 2. $x_{max}=\sqrt{\dfrac{2E_{cin}}k}=\sqrt{\dfrac{1.6}{126.2}}=0.1126$ m $\approx0.11$ m.
> 3. $F_{max}=kx_{max}=14.2$ N, $a_{max}=F_{max}/m=142.1\ \mathrm{m/s^2}$ ($\approx14.5\,g$).
> Contrôle : course admissible $x_{adm}=\sqrt{2E_{adm}/k}=0.156$ m $>0.113$ m. Cohérent.

> [!example] Ex 10.2 : propulseur (navette lancée par un levier-barre de torsion)
> Un levier de longueur $l$ (acier, masse $m_{lev}=\rho bhl=156$ g) propulse une navette de masse $m$ ; l'énergie est stockée dans une **barre de torsion** de longueur $L$, diamètre $d$, $\tau_{adm}$ (dimensions $L,d$ non données dans la solution).
> 1. Angle maximal : $\alpha_{adm}=\dfrac{2\tau_{adm}L}{Gd}=0.74$ rad (voir Pièges pour l'écart $42.56^\circ$).
> 2. Énergie disponible : $E_{adm}=\dfrac{\tau_{adm}^2\pi d^2L}{16G}=583.4$ J (ligne « torsion barre » du tableau).
> 3. Inertie à l'axe de rotation : levier **barre uniforme par un bout** $+$ navette ponctuelle en bout : $I_{eq}=ml^2+\tfrac13m_{lev}l^2=3.28\ \mathrm{g\,m^2}$ ($3.28\cdot10^{-3}\ \mathrm{kg\,m^2}$).
> 4. $\tfrac12I_{eq}\omega^2=E_{adm}\Rightarrow\omega=\sqrt{\dfrac{2E_{adm}}{I_{eq}}}=596.4\ \mathrm{rad/s}$.
> 5. $v=\omega l=119.29$ m/s $=429.4$ km/h. De $v/\omega=l$ on déduit $l=0.20$ m, puis $m\approx30$ g (données reconstituées).

> [!example] Ex 10.3 : ressort hélicoïdal de compression ou traction ($D=5.5$ mm, $d=0.5$ mm, $n=4$, $D_a=6$ mm)
> 1. **Table de Clavel** (colonne 6, ligne 0.5) : $F_{adm}=570$ cN $=5.7$ N, flèche par spire 1.51 mm, 4 spires : $x_{max}=6.04$ mm. $k=F_{adm}/x_{max}=943.7$ N/m. $W_{adm}=\tfrac12F_{adm}x_{max}=17.21$ mJ.
> 2. **Formulaire de Henein** ($\tau_{adm}=640$ MPa, $G=81$ GPa) :
> $F_{adm}=\dfrac{\tau\pi d^3}{8D}=5.71$ N ; $k=\dfrac{Gd^4}{8nD^3}=950.9$ N/m ; $W_{adm}=\dfrac{n\tau^2\pi^2d^2D}{16G}=17.16$ mJ (la slide écrit $950$ N/m et $17.15$ mJ). Les deux méthodes concordent à 1 %.
> Contrôle : $\tfrac12F_{adm}^2/k=17.16$ mJ. Course admissible $x_{adm}=n\tau\pi D^2/(Gd)=6.0$ mm.

> [!example] Ex 10.4 : équilibre de ressorts (guidage flexible sous gravité)
> Un guidage à deux lames parallèles porte une masse $m$ : sous son poids il s'affaisse de $x_0$, donc raideur $k_p=mg/x_0$. Un ressort de raideur $k$, comprimé de $x_p$ (par rapport à la position de repos sans gravité), pousse vers le haut. Chercher la position d'équilibre $x_1$ (mesurée depuis la position libre sous poids).
> 1. Origine en $x_1$ : le poids n'est qu'un décalage. À l'équilibre $F_p=F_r$ : $k_p\,x_{eq}+k\,x_{eq}=k\,x_p$, donc $x_{eq}=\dfrac{kx_p}{k+k_p}$.
> 2. $x_{eq}=x_0-x_1\Rightarrow\boxed{x_1=x_0-\dfrac{kx_p}{k+k_p}}$. Résultat numérique de la solution : $x_1=3.5$ mm (données non données).
> 3. Vérification « force brute » : $mg\dfrac{x_1}{x_0}+k(x_p-x_0+x_1)=mg$ avec $mg=k_px_0$ conduit à la même formule (vérifié par sympy). Les deux ressorts sont **en parallèle** sur la masse : raideur totale $k+k_p$.

> [!example] Ex 10.5 : deux ressorts de part et d'autre d'un pivot
> Un levier tourne autour de $O$ ; deux ressorts $k$ à la distance $d/2$ de $O$ de part et d'autre (l'un comprimé, l'autre étiré), angle $\alpha$ petit.
> Méthode 1 : $M=F\cdot d$ avec $F=kx$ pour un couple de deux forces, $x=\dfrac d2\sin\alpha\approx\dfrac d2\alpha$, donc $M=k\dfrac d2\alpha\,d\Rightarrow K_{\alpha,eq}=\dfrac M\alpha=\dfrac{kd^2}2$.
> Méthode 2 (énergie) : $\tfrac12K_{\alpha,eq}\alpha^2=2\cdot\tfrac12k\left(\dfrac{d}{2}\alpha\right)^2\Rightarrow K_{\alpha,eq}=\dfrac{kd^2}2=2kr^2$ avec $r=d/2$. Cohérent avec la table p. 39 (deux ressorts : $2Kr^2$).

> [!example] Ex 10.6 : levier et ressort
> Ressort $k$ à la distance $l$ du pivot, force $F$ appliquée à la distance $L$. $x'=l\sin\alpha$, $x=L\sin\alpha$, donc $x'=x\,l/L$.
> Énergie : $\tfrac12K_{eq}x^2=\tfrac12kx'^2=\tfrac12k\,x^2(l/L)^2\Rightarrow\boxed{K_{eq}=k\left(\dfrac lL\right)^2}$ (même résultat que $k(b/a)^2$ de la table avec $b=l$, $a=L$).
> Méthode force : $F'l=FL\Rightarrow F=F'l/L$ ; $K_{eq}=\dfrac F x=\dfrac{F'l/L}{x'L/l}=k(l/L)^2$.

> [!example] Ex 10.7 : plongeoir (raideur angulaire)
> Ressort $k$ au bout d'un levier de longueur $l$ : $x=l\sin\alpha\approx l\alpha$. Énergie à angle égal : $\tfrac12K_{\alpha,eq}\alpha^2=\tfrac12k(l\alpha)^2\Rightarrow\boxed{K_{\alpha,eq}=kl^2}$.

> [!example] Ex 10.8 : mécanisme flexible à quatre barres
> Quatre pivots flexibles identiques de raideur angulaire $K_\alpha$. Le déplacement $x$ du tablier est une rotation $\alpha$ identique des quatre pivots : $x\approx l\alpha$.
> $\tfrac12K_{eq}x^2=4\cdot\tfrac12K_\alpha\alpha^2=4\cdot\tfrac12K_\alpha\dfrac{x^2}{l^2}\Rightarrow\boxed{K_{eq}=\dfrac{4K_\alpha}{l^2}}$.

> [!example] Ex 10.9 : poulie à deux rayons
> $x_K=x$, $x_k=x\,r/R$. $\tfrac12K_{eq}x^2=\tfrac12Kx^2+\tfrac12k\left(x\dfrac rR\right)^2\Rightarrow\boxed{K_{eq}=K+k\left(\dfrac rR\right)^2}$. Les ressorts sont en parallèle (même déplacement imposé) avec un rapport de transmission $r/R$ sur le second.

> [!example] Ex 12.6 : oscillateur élémentaire, portique à lames et 4 pivots flexibles
> Un tablier de masse $m_2$ est guidé en translation par deux barres de masse $m_1$ et de longueur $l$, articulées en bas et en haut par quatre pivots flexibles identiques de raideur $K_\alpha$ (barre = $J=m_1l^2/3$ par une extrémité). Fréquence propre ? Coordonnée : $x$ du tablier ($v=\dot x$), $\omega=v/l$ pour les barres.
> 1. **Masse équivalente** (énergie cinétique) : $\tfrac12m_{eq}v^2=\tfrac12m_2v^2+2\cdot\tfrac12\dfrac{m_1l^2}3\dfrac{v^2}{l^2}\Rightarrow\boxed{m_{eq}=m_2+\dfrac{2m_1}3}$.
> 2. **Raideur équivalente** (énergie élastique) : $\tfrac12k_{eq}x^2=4\cdot\tfrac12K_\alpha\alpha^2$ avec $\alpha=x/l\Rightarrow\boxed{k_{eq}=\dfrac{4K_\alpha}{l^2}}$.
> 3. $\boxed{f=\dfrac1{2\pi}\sqrt{\dfrac{k_{eq}}{m_{eq}}}=\dfrac1{2\pi}\sqrt{\dfrac{4K_\alpha}{l^2\left(m_2+\tfrac23m_1\right)}}}$ (vérifié par sympy).
> Contrôle limite : barres sans masse ($m_1=0$) : $f=\frac1{2\pi}\sqrt{k_{eq}/m_2}$. Dimension : N m/rad / (m² kg) = s⁻² ✓.

> [!example] Ex 12.13 : poutres oscillantes, six cas (a)-(f), poutre sans masse, pivot à droite
> Données reconstituées d'après la figure de la solution : poutre de longueur $l$, ressorts $k$ et masse $m$ ponctuelle. Cas de référence (a) : masse $m$ au milieu, ressort $k$ à l'extrémité gauche, pivot à droite. $J_0=m(l/2)^2=\dfrac{ml^2}4$, $K_{\alpha0}=kl^2$,
> $f_0=\dfrac1{2\pi}\sqrt{\dfrac{K_{\alpha0}}{J_0}}=\dfrac1{2\pi}\sqrt{\dfrac{4k}m}=\dfrac1\pi\sqrt{\dfrac km}=2$ Hz.
> Pour les autres cas on **compare à (a)** : $f/f_0=\sqrt{(K_\alpha/K_{\alpha0})\big/(J/J_0)}$ :
>
> | Cas | Montage | $J$ | $K_\alpha$ | $f/f_0$ | $f$ |
> |---|---|---|---|---|---|
> | a | masse au milieu, ressort au bout | $J_0$ | $K_{\alpha0}$ | 1 | 2 Hz |
> | b | masse au bout (à $l$ du pivot), ressort au bout | $ml^2=4J_0$ | $K_{\alpha0}$ | $\sqrt{1/4}=\tfrac12$ | 1 Hz |
> | c | masse au bout, ressort au milieu ($l/2$) | $4J_0$ | $k\dfrac{l^2}{4}=\dfrac{K_{\alpha0}}4$ | $\sqrt{\tfrac{1/4}{4}}=\tfrac14$ | 0.5 Hz |
> | d | masse au milieu, ressorts au bout et au milieu (parallèle) | $J_0$ | $K_{\alpha0}+\dfrac{K_{\alpha0}}4=\dfrac{5K_{\alpha0}}4$ | $\dfrac{\sqrt5}2$ | 2.24 Hz |
> | e | masse au milieu, **deux ressorts $k$ en série** au bout ($k/2$) | $J_0$ | $\dfrac{K_{\alpha0}}2$ | $\dfrac1{\sqrt2}$ | 1.41 Hz |
> | f | pivot au milieu, masse à $l/2$ d'un côté, ressort à $l/2$ de l'autre | $m(l/2)^2=J_0$ | $k(l/2)^2=\dfrac{K_{\alpha0}}4$ | $\tfrac12$ | 1 Hz |
>
> Attention en (d) : le ressort du milieu est à $l/2$ du pivot, donc il compte $k(l/2)^2=K_{\alpha0}/4$ (levier au carré).

> [!example] Ex 12.15 : systèmes oscillants a) à h) (comparaison deux à deux)
> La solution ne donne que les calculs (les figures manquent) ; la fréquence de base est $f_1=2$ Hz, déduite des résultats ($f_2=f_1/\sqrt2=1.41$ Hz, etc., donnée reconstituée).
> - a), b) : $J_{eq,a}=3mr^2$ ; b) $J_{eq,b}=2mr^2+m(2r)^2=6mr^2$. Même ressort $K_\alpha$. $\dfrac{f_2}{f_1}=\sqrt{\dfrac{3mr^2}{6mr^2}}=\dfrac1{\sqrt2}\Rightarrow f_2=1.41$ Hz.
> - c), d) : $K_{\alpha,c}=2kr^2$ ; d) $K_{\alpha,d}=kr^2+k(2r)^2=5kr^2$, même $J$. $\dfrac{f_2}{f_1}=\sqrt{\dfrac52}\Rightarrow f_2=3.16$ Hz.
> - e), f) : e) $J_{eq}=3J+4J=7J$, $K_\alpha=kr^2$. f) $J_{eq}=J+\tfrac143J=\tfrac74J$ (une masse $3J$ avec rapport de levier $1/2$ : $3J\cdot(1/2)^2$), même $K_\alpha$. $\dfrac{f_2}{f_1}=\sqrt{\dfrac{7J}{\tfrac74J}}=2\Rightarrow f_2=4$ Hz.
> - g), h) : $m_{eq}=4m$ ; g) $k$ ; h) $k_{eq}=\dfrac{1}{\frac1k+\frac1{4k}}=\dfrac45k$ (deux ressorts en **série**). $\dfrac{f_2}{f_1}=\sqrt{\dfrac45}\Rightarrow f_2=1.79$ Hz.
> Rappel du réflexe : $f\propto\sqrt{k_{eq}/m_{eq}}$ : on ne calcule que les **rapports**.

> [!example] Examen Henein 2018, Exercice 2 : fréquences propres d'oscillateurs à 1 DDL
> L'énoncé n'est pas dans le PDF (solution seule). Données déduites : un « mobile de base » (a) dont $f_a=\dfrac1{2\pi}\sqrt{k/m}=3$ Hz ; trois autres montages avec des ressorts et des masses reliés par des leviers (donnée reconstituée : les valeurs $k/9$, $7k$, $4k$, $2k$ ne se lisent que dans la solution).
> **b)** Tout ramené à une masse en translation $m_{eq}$ **sur le ressort de droite** : $x_{gauche}=x_{droite}/4$, donc une masse $4m$ à gauche donne $m_{eq}=4m\cdot\dfrac1{16}=\dfrac m4$ (l'énergie cinétique compte le **carré** du rapport). Ressort équivalent $k/9$ (pris tel quel dans la solution).
> $f_b=\dfrac1{2\pi}\sqrt{\dfrac{k/9}{m/4}}=\dfrac1{2\pi}\sqrt{\dfrac{4k}{9m}}=\dfrac23f_a=\mathbf{2\ Hz}$.
> **c)** Ressorts ramenés en rotation autour d'un pivot : $\tfrac12K_{\alpha,eq}\theta^2=\tfrac12\,7k\left(\dfrac L2\theta\right)^2+\tfrac12\,4k\left(\dfrac{3L}4\theta\right)^2=\tfrac12kL^2\theta^2\left(\dfrac74+\dfrac94\right)\Rightarrow K_{\alpha,eq}=4kL^2$. Masse $m$ à la distance $L$ : $J=mL^2$ (donnée reconstituée, cohérente avec $f_c=2f_a$).
> $f_c=\dfrac1{2\pi}\sqrt{\dfrac{4kL^2}{mL^2}}=2f_a=\mathbf{6\ Hz}$.
> **d)** Ressort de droite ($2k$ à $L/2$) en parallèle avec un ressort rotatif $4kL^2$. Par l'énergie : $\tfrac12K_{\alpha,eq}\theta^2=\tfrac12\,2k\left(\dfrac L2\theta\right)^2+\tfrac12\,4kL^2\theta^2\Rightarrow K_{\alpha,eq}=\dfrac12kL^2+4kL^2=\dfrac92kL^2$.
> Inertie : le levier de gauche **double** le mouvement de la masse $\dfrac m2$ : sa vitesse est $2L\omega$ : $\tfrac12J_{eq}\omega^2=\tfrac12\dfrac m2(2L\omega)^2\Rightarrow J_{eq}=2mL^2$.
> $f_d=\dfrac1{2\pi}\sqrt{\dfrac{\frac92kL^2}{2mL^2}}=\dfrac1{2\pi}\sqrt{\dfrac{9k}{4m}}=\dfrac32f_a=\mathbf{4.5\ Hz}$.
> Contrôle global : chaque réponse est $f_a\times\sqrt{\text{(rapport de raideurs)}/\text{(rapport d'inerties)}}$ : $\dfrac23=\sqrt{\dfrac{4}{9}}$, $2=\sqrt4$, $\dfrac32=\sqrt{\dfrac94}$ (vérifié).

> [!example] Examen Henein 19 janvier 2026, Exercice 4 : systèmes oscillants [6 points]
> Énoncé reconstitué : le cas (a) est une barre de longueur $l$ et de masse $m$, pivot à une extrémité, ressort $k$ à l'autre extrémité ; $f_a=3$ Hz. On demande $f_b,f_c,f_d$ (données de géométrie reconstituées d'après les calculs de la solution).
> **Cas (a)** : $J_a=\dfrac{ml^2}3$ (barre par un bout), $k_a=kl^2$ ; $f_a=\dfrac1{2\pi}\sqrt{\dfrac{k_a}{J_a}}=3$ Hz.
> **Cas (b)** : même barre, $J_b=J_a$, $k_b=2k_a$ (deux ressorts $k$ à l'extrémité). $f_b=\dfrac1{2\pi}\sqrt{\dfrac{2k_a}{J_a}}=\sqrt2f_a=\mathbf{4.2426\ Hz}$.
> **Cas (c)** : même barre, ressorts $k$ à $l$ et $k$ à $l/2$ : $k_c=kl^2+k\left(\dfrac l2\right)^2=\dfrac54kl^2=\dfrac54k_a$, $J_c=J_a$. $f_c=\sqrt{\dfrac54}f_a=\dfrac{\sqrt5}2f_a=\mathbf{3.3541\ Hz}$.
> **Cas (d)** : deux barres de longueur $l/2$ et de masse $m$ chacune (données reconstituées), $J_d=2\cdot\dfrac13m\left(\dfrac l2\right)^2=\dfrac{ml^2}6=\dfrac{J_a}2$ ; deux ressorts $k$ à $l/2$ : $k_d=2k\left(\dfrac l2\right)^2=\dfrac{kl^2}2=\dfrac{k_a}2$. $f_d=\dfrac1{2\pi}\sqrt{\dfrac{k_a/2}{J_a/2}}=f_a=\mathbf{3\ Hz}$ : les deux facteurs 1/2 se compensent.
> Le piège du sujet : dans le cas (d), $k$ et $J$ changent mais **dans le même rapport**, donc la fréquence ne bouge pas. Aucun calcul de $k,l,m$ n'est nécessaire.

## Réflexes QCM

**Proportionnalités** (« si ... alors ... », tous les autres paramètres fixés ; recalculées) :

| Si | $K$ | $F_{adm}$ | $x_{adm}$ | $W_{adm}$ |
|---|---|---|---|---|
| Hélicoïdal : $d\times2$ | $\times16$ | $\times8$ | $/2$ | $\times4$ |
| Hélicoïdal : $D\times2$ | $/8$ | $/2$ | $\times4$ | $\times2$ |
| Hélicoïdal : $n\times2$ | $/2$ | inchangée | $\times2$ | $\times2$ |
| Porte-à-faux : $l\times2$ | $/8$ | $/2$ | $\times4$ | $\times2$ |
| Porte-à-faux : $h\times2$ | $\times8$ | $\times4$ | $/2$ | $\times2$ |
| Tige en traction : $l\times2$ | $/2$ | inchangée | $\times2$ | $\times2$ |
| Tige en traction : section $\times2$ | $\times2$ | $\times2$ | inchangée | $\times2$ |

| Si | alors |
|---|---|
| $m\times4$ | $f_0/2$ |
| $k\times2$ | $f_0\times\sqrt2$ |
| $l\times2$ (barre qui pivote, masse en bout) | $J\times4$, $f/2$ si $k_\alpha$ constant |
| $x_0\times4$ (flèche statique) | $f_0/2$ |
| $f_0$ de 1 Hz à 10 Hz | $x_0$ divisé par 100 |
| ressort $k$ vu à travers un levier de rapport $\lambda$ | raideur $\times\lambda^2$ |
| masse vue à travers un levier de rapport $\lambda$ | masse équivalente $\times\lambda^2$ |
| deux ressorts $k$ en parallèle | $2k$, $f\times\sqrt2$ |
| deux ressorts $k$ en série | $k/2$, $f/\sqrt2$ |
| rapport de $f$ pour 2 ressorts de même $d$ mais $D\times2$ | $f/(2\sqrt2)$ (raideur $/8$) |

**Vrai / faux**
- La fréquence propre d'un ressort linéaire dépend de l'amplitude. **Faux** (elle n'en dépend pas, p. 5).
- Deux ressorts en parallèle ont une raideur plus grande que chacun. **Vrai** ($K_1+K_2$).
- Deux ressorts en série ont une raideur plus faible que le plus mou. **Vrai**.
- Un ressort en torsion (barre ronde) a le même coefficient d'utilisation que la traction. **Faux** (≈ 1/3).
- $\eta_A=1/9$ pour le porte-à-faux uniforme et $1/3$ pour la poutre d'égale résistance. **Vrai**.
- Pour isoler d'une vibration, il faut $\beta<\sqrt2$. **Faux** : $\beta>\sqrt2$.
- Plus l'amortissement est grand, meilleure est l'isolation à haute fréquence. **Faux** : la transmissibilité à haute fréquence augmente avec $\eta$.
- Le ressort hélicoïdal est sollicité en flexion. **Faux** : le fil est en **torsion** (le ressort de rotation, lui, est en flexion).
- Le poids de la masse décale la position d'équilibre mais pas la fréquence propre. **Vrai** (raideur constante).
- La flèche statique de 25 cm donne $f_0\approx1$ Hz. **Vrai**.

**Contrôles rapides** : unités de $K_\alpha$ (N m/rad) et de $J$ (kg m²) ; une barre de masse $m$ par un bout $=ml^2/3$ (pas $ml^2/12$) ; l'angle en **radians** ; la raideur d'un montage en rotation se calcule **à partir du bras au carré** ; ne pas oublier que la masse d'un levier compte aussi.

## À mettre sur le formulaire
- $f_0=\dfrac1{2\pi}\sqrt{k/m}=\dfrac1{2\pi}\sqrt{K_\alpha/J}$ ; $f_0\approx\dfrac1{2\sqrt{x_0}}$ ($x_0$ en m, $g\approx\pi^2$) ; $x_0=mg/k$.
- Énergie : $W=\tfrac12Kx^2=\tfrac12Fx$ ; $W=\eta_A\dfrac{\sigma^2V}{2E}$ ; $\tau=\sigma/2$, $G=E/2.6$.
- Table p. 40 (6 lignes : $K$, $x_{adm}$, $F_{adm}$, $W_{adm}$, $\eta_A$) ; $\eta_A$ : 1, 1/3 (flexion pure), 1/9 (porte-à-faux), ≈ 1/3 (torsion), égale résistance 1/3.
- Hélicoïdal : $K=\dfrac{Gd^4}{8nD^3}$, $F_{adm}=\dfrac{\tau\pi d^3}{8D}$, $x_{adm}=\dfrac{n\tau\pi D^2}{Gd}$, $W_{adm}=\dfrac{n\tau^2\pi^2d^2D}{16G}$ ; $L_0<5D_m$ sinon flambage ; $D_m/d\in[5,20]$.
- Combinaison par énergie : $K_{eq}=\sum K_i\lambda_i^2$ ; série $\dfrac1{K_{eq}}=\sum\dfrac1{K_i}$ ; parallèle $\sum K_i$ ; rotation $K_\alpha=Kr^2$ ; levier $k(b/a)^2$ ; poulie $K+k(r/R)^2$ ; 4 pivots $4K_\alpha/l^2$.
- Inerties : ponctuelle $mr^2$ ; barre par un bout $ml^2/3$ ; centre $ml^2/12$ ; disque $mR^2/2$ ; anneau $mR^2$ ; Steiner $J=J_G+md^2$.
- Isolation : $\beta=\omega/\omega_0$, $\mu_2=\sqrt{\dfrac{1+4\eta^2\beta^2}{(1-\beta^2)^2+4\eta^2\beta^2}}$ ; isolation si $\beta>\sqrt2$ ; $\mu_{dB}=20\log_{10}(X/E)$.
- Égale résistance : $h=h_0\sqrt{x/l}$ ; $b=b_{max}\,x/l$ ; $\sigma=6Fx/(bh^2)=$ cste ; $\eta_A=1/3$.

> [!warning] Pièges
> - **Le carré du rapport.** Un ressort ou une masse vu à travers un levier compte avec $\lambda^2$. Oublier le carré est l'erreur n° 1 aux examens 2018 et 2026.
> - **Ne pas mélanger les coordonnées.** Le $k_{eq}$ et le $m_{eq}$ doivent se rapporter à la **même** coordonnée ($x$ ou $\theta$) ; sinon $f$ est faux.
> - **Le fil d'un ressort hélicoïdal est en torsion**, pas en flexion. $K\propto d^4/(nD^3)$.
> - **$D$ est le diamètre moyen**, $D_a=D+d$ le diamètre extérieur : la table de Clavel est indexée par $D_a$. Exemple p. 25 : $D=D_a-d=4.5$ mm.
> - **La barre par un bout vaut $ml^2/3$.** Pour la masse d'une barre en rotation autour de son centre, $ml^2/12$.
> - **Parallèle** : ne vaut que si les deux ressorts restent tendus ; **série** : même force, déplacements qui s'ajoutent.
> - **Source p. 25** : l'étape 3 de la slide écrit « $F_{adm}>5$ N $\Rightarrow D_a\ge0.5$ mm ». C'est une coquille : la condition porte sur le **fil** : $d\ge0.5$ mm (colonne $D_a=5$). Correct : $d=0.5$ mm.
> - **Source p. 23** : la slide indique $\eta_A\approx0.09$ pour la plaque sur deux appuis chargée au milieu. Calcul : $\eta_A=1/9=0.111$ (comme le porte-à-faux, même énergie par volume utile). La valeur de la slide est lue sur le graphe (approximative).
> - **Source p. 40 et p. 23 (torsion)** : « ≈ 1/3 » est en réalité $13/40=0.325$ avec $\tau=\sigma/2$, $G=E/2.6$ ; avec $\tau$ et $G$ dans la définition on trouverait $1/2$. Voir la note dédiée.
> - **Source p. 24-25 (table de Clavel)** : le pied de table indique $\tau'_2=700\ \mathrm{MN/m^2}$ et la slide p. 25 reprend $\tau_{adm}=700$ MPa, mais les forces lues correspondent à $\tau\approx640$ MPa (formule : 6.98 N pour $d=0.5$, $D=4.5$ mm ; table 6.95 N ; avec 700 MPa on aurait 7.64 N). La série (Ex 10.3) utilise bien 640 MPa et note « la bonne concordance ».
> - **Source SOL_RES Ex 10.2 (p. 2)** : « $\alpha_{adm}=0.74$ rad i.e. $42.56^\circ$ » : $0.74$ rad $=42.4^\circ$ ; $42.56^\circ=0.743$ rad (arrondi dans la solution). Ex 10.3 : $E_{adm}=17.21$ mJ (table) contre $17.15$ mJ (formule, recalcul $17.16$ mJ) ; $k=950$ N/m (recalcul 950.9).
> - **Source SOL_TRA Ex 12.13 (d)** : « 2,23 Hz » est tronqué ; $\frac{\sqrt5}2\cdot2=2.236=2.24$ Hz.
> - **Source SOL_TE18** (p. 2) : la solution ne donne pas l'énoncé ; certaines raideurs (par exemple $k/9$) viennent de la figure ; ne pas les rechercher dans le texte.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 10.1 | Butée élastique (bille contre ressort hélicoïdal) | $E_{cin}$ vs $W_{adm}$, course, force, accélération : $E_{cin}=0.80$ J, $x_{max}=0.11$ m, $a_{max}=142$ m/s² | normale |
| 10.2 | Propulseur (barre de torsion + levier + navette) | $W_{adm}$ torsion, $J_{eq}$ barre+masse : $\alpha_{adm}=0.74$ rad, $v=119.3$ m/s | normale |
| 10.3 | Ressort hélicoïdal, table de Clavel et formulaire | $F_{adm}=5.7$ N, $k\approx950$ N/m, $W_{adm}\approx17$ mJ | normale |
| 10.4 | Équilibre de ressorts (guidage flexible sous gravité) | $x_1=x_0-\dfrac{kx_p}{k+k_p}=3.5$ mm | normale |
| 10.5 | Combinaison : deux ressorts de part et d'autre d'un pivot | $K_{\alpha,eq}=kd^2/2=2kr^2$ | normale |
| 10.6 | Levier et ressort | $K_{eq}=k(l/L)^2$ | normale |
| 10.7 | Plongeoir | $K_{\alpha,eq}=kl^2$ | normale |
| 10.8 | Mécanisme flexible à quatre barres | $K_{eq}=4K_\alpha/l^2$ | normale |
| 10.9 | Poulie | $K_{eq}=K+k(r/R)^2$ : à refaire, c'est le modèle de la combinaison | normale |
| 12.6 | Oscillateur élémentaire (portique, pivots flexibles) | $m_{eq}=m_2+2m_1/3$, $k_{eq}=4K_\alpha/l^2$, $f$ : le modèle des examens | ⭐ |
| 12.13 | Poutres oscillantes (6 cas a-f) | comparaison à un cas de référence : 2 ; 1 ; 0.5 ; 2.24 ; 1.41 ; 1 Hz | ⭐ |
| 12.15 | Systèmes oscillants a-h | rapports $\sqrt{k/m}$ : 1.41 ; 3.16 ; 4 ; 1.79 Hz | ⭐ |

## Liens
[[05_Deformation_Axiale_Thermique_Energie]] · [[07_Torsion]] · [[11_Fleche_Des_Poutres]] · [[12_Lames_Flexibles_Raideurs]] · [[15_Flambage]] · [[18_Guidages_Flexibles_Cinematique]] · [[19_Guidages_Flexibles_Dimensionnement]] · [[20_Transmissions_Rendement_Inertie_Reduite]] · [[_MICRO-200]]
