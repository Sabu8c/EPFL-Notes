---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [11, 12]
source: ["Flex_4_SIZING_2021.pdf", "SOL_GUIF.pdf (Série 11, solutions 5 et 6)", "Conception_des_guidages_flexibles__ed1_v1.pdf (livre, vérifications ponctuelles)"]
tags: [guidages-flexibles, table-a-lames-paralleles, cols-prismatiques, cols-circulaires, pivots-a-lames-croisees, pivot-rcc, course-admissible, translation-parasite, charge-critique, dimensionnement]
---
# 19 — Guidages flexibles : dimensionnement

> [!info] Scope
> Semaines 11-12 (Prof. Henein, Dr Thalmann), deck `Flex_4_SIZING_2021` p. 1-33 (numéros = **pages du PDF** ; le numéro imprimé est décalé de 1). Slides en anglais, note en français.
> Contenu : critères de dimensionnement, table à lames parallèles (raideur, course, translation parasite, point d'entraînement, charge critique), table à cols prismatiques puis circulaires, pivots à lames croisées (symétrique, non séparé, asymétrique, RCC, formules généralisées), pivots à cols, comparaisons.
> Série 11 (GUIF) : Ex 11.5 (table à lames entraînée par un « pusher ») et Ex 11.6 (convertisseur micrométrique). Ex 11.1 dans [[17_Cinematique_Grubler_Hyperstatisme]], 11.2-11.4 dans [[18_Guidages_Flexibles_Cinematique]]. Pas d'examen en main sur ce chapitre (TE18 et TE26 : cinématique et ressorts), mais les formules de table et de pivot sont des cibles naturelles pour un problème ouvert.
> Prérequis : [[12_Lames_Flexibles_Raideurs]] (lame guidée $12EI/L^3$), [[11_Fleche_Des_Poutres]], [[15_Flambage]] (Euler), [[02_Contraintes_Deformations_1D]] ($\sigma=My/I$).
> **Exclu** : technologie et fabrication des flexures (usinage, électroérosion : semestre de printemps). On retient seulement la conséquence « l'épaisseur minimale usinable est une contrainte de conception ». Les barres de torsion (p. 33) sont seulement citées dans le résumé : aucune formule.
> Toutes les formules ci-dessous sont revérifiées (sympy ou calcul numérique, `S/reports/19_calc.txt`). Les écarts avec la source sont dans les `> [!warning]`.

## Intuition

> [!tip] Une table à lames parallèles = un parallélogramme déformable (p. 3-4)
> Deux lames verticales encastrées en bas, un bloc mobile en haut. Le bloc reste horizontal (les lames « guidées » ne tournent pas à leur extrémité) mais il se déplace sur un **arc aplati** : les lames ne s'allongent pas, donc quand elles se courbent, le haut doit **descendre**. C'est le mouvement parasite $\lambda$ (parabolique en $x$). Plus la course est petite devant $l$, plus c'est négligeable ($\lambda\propto x^2$).

> [!tip] Pousser à mi-hauteur : la bascule (p. 5)
> Chaque lame guidée est en S (moment nul au milieu). Si la force d'entraînement passe **exactement à mi-hauteur** des lames, le bloc ne reçoit aucun couple. Sinon, le couple $P\,d$ est repris par un couple de forces axiales dans les lames (une en traction, l'autre en compression), écartées de $e$ : $T=Pd/e$. On veut donc $d$ petit et $e$ grand.

> [!tip] Concentrer la flexion là où elle est bon marché : les cols (p. 9-16)
> Une lame uniforme fléchit partout, mais la contrainte est maximale seulement aux extrémités (moment $Fl/2$, nul au milieu). Le milieu travaille pour rien. On le **rigidifie** (bras épais) et on ne garde que deux **cols** minces aux extrémités. À course égale, on gagne en rigidité de compression (bras court et épais, col court) et on perd en épaisseur de col (limite d'usinage).

> [!tip] Flexion pure = course maximale (p. 24)
> Dans un pivot, la lame a la course angulaire la plus grande quand son moment est **constant** (flexion pure : contrainte égale partout, aucune zone sous-utilisée). Dès que le moment varie le long de la lame (axe de rotation qui s'écarte de la lame), la contrainte maximale monte à angle égal : la course baisse, la raideur monte.

> [!tip] Un seul paramètre $\delta$ pour tous les pivots à lames (p. 28-29)
> $\delta=p/L$ = position de l'axe de rotation par rapport à l'extrémité de la lame. $\delta=-0.5$ : axe au milieu (pivot croisé symétrique). $\delta=0$ : axe au bout (pivot non séparé). $\delta>0$ : axe hors de la structure (RCC). $\delta=-0.127$ : translation parasite annulée (pivot asymétrique). Une formule, tous les cas.

> [!tip] Un pivot non séparé = quatre demi-lames (p. 25)
> Les deux lames fusionnées au croisement donnent quatre demi-lames de longueur $L/2$. Chacune est encastrée d'un côté, et de l'autre côté elle ne **se déplace pas** (le croisement est l'axe) mais **tourne** de $\theta/2$. Une lame qui ne peut pas se déplacer latéralement est bien plus raide et plus contrainte (voir la méthode de calcul plus bas).

## Définitions & formules

### Critères de dimensionnement (S11, p. 1-2)
Un guidage flexible se juge sur cinq points : translation ou déplacement **parasite** (*parasitic shift*), **raideur** (*stiffness*), **course admissible** (*admissible stroke*), fabricabilité (*manufacturability*, hors examen), **charge critique** (flambage, *critical load*). La p. 1 montre deux tables à lames parallèles (lames de laiton, blocs d'aluminium).

Hypothèses de tout le chapitre : lames minces ($h\ll l$), petites déformations (théorie de la poutre d'Euler-Bernoulli), élasticité linéaire, contrainte admissible $\sigma_{adm}=\sigma_D/S$ ($\sigma_D$ limite de fatigue ou d'élasticité, $S$ coefficient de sécurité).

### Table à lames parallèles : géométrie et translation parasite (S11, p. 3-4)
Deux lames de longueur $l$ (notée $L$ sur le dessin et dans la série), largeur $b$, épaisseur $h$, écartées de $e$. Bloc mobile guidé en translation, base fixe.

La translation principale est $x$ (horizontale). Le **raccourcissement** de la lame, donc la descente du bloc, est la différence entre la longueur de la lame et la projection de sa forme déformée. Lame guidée (pente nulle aux deux extrémités) :
$$w(s)=\frac{x\,s^2(3l-2s)}{l^3},\qquad \lambda=\frac12\int_0^l w'(s)^2\,ds=\frac12\int_0^l\left(\frac{6x\,s(l-s)}{l^3}\right)^2ds=\frac{18x^2}{l^6}\cdot\frac{l^5}{30}$$
$$\boxed{\lambda=\frac{3x^2}{5l}\approx 0.6\,\frac{x^2}{l}}$$
- $\lambda$ [m] : descente du bloc (translation parasite), perpendiculaire à $x$. Parabolique en $x$. La slide écrit « $\lambda\approx 0.6\,x^2/L$ » : c'est le même résultat ($3/5=0.6$).
- Dimension : $[\mathrm{m}^2/\mathrm{m}]=\mathrm{m}$ ✓. Cas limite $x\to 0$ : $\lambda\to0$ ✓ (au second ordre).

### Point d'entraînement optimal (S11, p. 5)
Forces sur le bloc : $P$ appliquée à la hauteur $a$ au-dessus de la base, plus les efforts des deux lames. Chaque lame guidée porte $P/2$ de cisaillement et un moment d'extrémité $M=\frac{P}{2}\frac{l}{2}=\frac{Pl}{4}$ ; son moment s'annule à $l/2$. **Autour de la ligne de mi-hauteur** les lames n'exercent donc aucun couple. Équilibre du bloc :
- $a=l/2$ : aucun couple, aucune force axiale. Le bloc reste horizontal.
- $a=l/2+d$ : couple $Pd$, repris par deux forces axiales opposées $\pm T$ dans les lames : $\boxed{T=\dfrac{P\,d}{e}}$. Les lames s'allongent et se raccourcissent de $Tl/(EA)$ ($A=bh$) et le bloc **tourne** :
$$\varphi\approx\frac{2\,T\,l}{E\,A\,e}=\frac{2\,P\,d\,l}{E\,b\,h\,e^2}\quad(\text{plus exactement }\varphi=\frac{2Pl\,d}{E(Ae^2+4I)}\text{, vérifié par résolution complète})$$
Règle de la slide : **minimiser $d$** (point d'attaque à mi-hauteur, le point $B$ du dessin) et **maximiser $e$** (écarter les lames). Sur la slide, la table dessinée a la déformée en « traction » côté gauche et « compression » côté droit.

### Raideur d'une table à lames (S11, p. 6)
Une lame encastrée de longueur $l$ chargée en bout : $x_1=\dfrac{Fl^3}{3EI}$, $\alpha_1=\dfrac{Fl^2}{2EI}$. On impose une pente nulle en bout avec un moment $M$ : $x_2=-\dfrac{Ml^2}{2EI}$, $\alpha_2=-\dfrac{Ml}{EI}$.
- Pente nulle : $\alpha_1+\alpha_2=0\Rightarrow M=\dfrac{Fl}{2}$.
- Flèche : $x=\dfrac{Fl^3}{3EI}-\dfrac{Fl^3}{4EI}=\dfrac{Fl^3}{12EI}$.
$$k_{lame}=\frac{F}{x}=\frac{12EI}{l^3}=\frac{E\,b\,h^3}{l^3},\qquad \boxed{K_T=2\,k_{lame}=\frac{24EI}{l^3}=\frac{2\,E\,b\,h^3}{l^3}}\qquad(I=\tfrac{bh^3}{12})$$
- Deux lames en **parallèle** : les raideurs s'additionnent. La slide donne les deux : $K=12EI/l^3$ pour **une** lame, $K_T=2Ebh^3/l^3$ pour la **table**.
- $K\propto b\,h^3/l^3$, indépendante de $e$.

### Moment de flexion et course admissible (S11, p. 7-8)
Le moment varie linéairement le long de la lame, de $-Pl/2$ (encastrement) à $+Pl/2$ (bloc), nul à $l/2$. Contrainte maximale aux deux extrémités, sur la face extérieure :
$$\sigma_{max}=\frac{M\,y}{I}=\frac{6M}{b\,h^2}\quad(y=h/2)$$
$$M_{adm}=\frac{b\,h^2\,\sigma_{adm}}{6},\quad F_{adm}=\frac{2M_{adm}}{l}=\frac{b\,h^2\,\sigma_{adm}}{3\,l}\;(\text{par lame}),\quad x_{adm}=\frac{F_{adm}}{k_{lame}}$$
$$\boxed{x_{adm}=\frac{\sigma_{adm}\,l^2}{3\,E\,h}}$$
- Indépendant de $b$ (une lame plus large est plus raide et supporte plus de force, mais la course ne change pas). La même course vaut pour la table : $F_{table}=2F_{adm}$ et $K_T=2k$.
- $x_{adm}\propto l^2/h$ : lames **longues et minces** = grande course. $K\propto h^3/l^3$ : même levier pour la raideur.
- Le **signe** $\pm x_{adm}$ est symétrique : la course totale est $2x_{adm}$.
- Contrainte de la slide : $\sigma_{min}$ en haut de la section (compression), $\sigma_{max}$ en bas (traction), répartition linéaire de la fibre neutre à $\pm h/2$.
- Translation parasite **à la course max** : $\lambda_{max}=\dfrac{3x_{adm}^2}{5l}=\dfrac{\sigma_{adm}^2\,l^3}{15\,E^2h^2}$ (borne supérieure).

### Charge critique et raideur sous charge (Complément, S11, p. 2)
La slide cite le flambage dans la liste des critères sans formule. Pour la table : une lame guidée (extrémités sans rotation, translation transversale libre) flambe à $N_{c,lame}=\pi^2EI/l^2$ (longueur efficace $l$). Deux lames :
$$\boxed{\bar N_c=\frac{2\pi^2EI}{l^2}=\frac{\pi^2E\,b\,h^3}{6\,l^2}}$$
La raideur diminue avec la charge de compression $N$ : $K(N)\approx K_T\left(1-\dfrac{N}{\bar N_c}\right)$ (développement : $24EI/l^3-6N/(5l)$, nul à $20EI/l^2\approx2\pi^2EI/l^2$ à 1.3 % près, vérifié). La table perd sa raideur de guidage quand $N\to\bar N_c$. Voir [[12_Lames_Flexibles_Raideurs]] et [[15_Flambage]].

### Table à cols prismatiques (*necked-down hinges*) (S11, p. 9-14)
Lame de longueur $l$ dont le milieu est épais (bras quasi rigide) et dont les deux extrémités sont des **cols** de longueur $l_c$, épaisseur $h$ (notée $h_c$ ci-dessous pour le distinguer de la lame uniforme), largeur $b$. Paramètre sans dimension
$$\xi=\frac{2\,l_c}{l},\qquad 0<\xi\le1\quad(\xi=1:\text{lame uniforme},\ \xi\to0:\text{cols très courts})$$
Cahier des charges de la slide : course $f$, encombrement $l$ et $b$ donnés ; quelle longueur de col $l_c$ est optimale ?

**Dérivation** (une lame guidée, $M(t)=F(l/2-t)$ à la distance $t$ de l'extrémité) : on intègre $M/EI_c$ sur chaque col (rotation $\theta_c$), puis le bras garde la pente $\theta_c$. Résultat (sympy) :
$$f=\frac{F\,l^3}{E\,b\,h_c^3}\;\xi\,(3-3\xi+\xi^2),\qquad \xi(3-3\xi+\xi^2)=1-(1-\xi)^3$$
$$\boxed{K_0^{table}=\frac{2\,E\,b\,h_c^3}{\xi\,(3-3\xi+\xi^2)\,l^3}}\qquad \boxed{f_{adm}=\frac{\xi\,(3-3\xi+\xi^2)\,l^2\,\sigma_{adm}}{3\,E\,h_c}}$$
- La force admissible est celle de la section du col, moment maximal $Fl/2$ à l'extrémité : $F_{adm}=bh_c^2\sigma_{adm}/(3l)$ par lame. Puis $f_{adm}=F_{adm}\,(f/F)$.
- Vérifications : $\xi=1$ redonne $K=2Ebh^3/l^3$ et $f_{adm}=\sigma l^2/(3Eh)$ ✓. $\xi\to0$ : $f\to F\,3\xi\,l^3/(Ebh_c^3)=\theta_c\,l$ avec $\theta_c=Ml_c/(EI_c)=6Fl\,l_c/(Ebh_c^3)$ ✓ (col court = charnière : $f=\theta_c l$).
- Pour une course $f$ imposée, l'épaisseur maximale du col est $h_c(\xi)=\dfrac{\xi(3-3\xi+\xi^2)\,l^2\sigma_{adm}}{3Ef}$ : **courbe croissante, saturant à $\xi=1$** (slide p. 11, gauche). Plus $\xi$ est petit, plus le col est mince : sensibilité aux tolérances d'usinage.

Les cinq critères du livre (A à E) sont les courbes des slides p. 11-13 et 14 :

| Critère (livre) | Grandeur | Évolution avec $\xi$ | Meilleur choix |
|---|---|---|---|
| A (p. 11) | épaisseur du col $h_c\propto\xi(3-3\xi+\xi^2)$ | croît, sature à 1 | $\xi$ grand |
| C (p. 11) | élancement $\varepsilon=l_c/h_c\propto 1/(3-3\xi+\xi^2)$ | croît (1/3 à 1) | $\xi$ petit |
| E (p. 12) | raideur naturelle $K_0\propto h_c^3/[\xi(\dots)]\propto[\xi(3-3\xi+\xi^2)]^2$ | croît, sature | $\xi$ petit (plus souple) |
| D (p. 12) | raideur transverse en compression $K_c$ | décroît ; baisse avec $N$ | $\xi$ petit |
| B (p. 13) | charge critique $N_c$ | **courbe en cloche** | $\xi\approx0.3$ |

- Raideur transverse (Complément, ordre de grandeur) : $K_c\approx E\,b\,h_c/l_c\cdot\dots$ (col en compression, quatre cols en série/parallèle). Rapport de raideurs $K_c/K_0\approx(3-3\xi+\xi^2)\,(l/h_c)^2$ : maximal pour $\xi$ petit. Cas $\xi=1$ : $(l/h)^2$ ✓.
- **Charge critique, modèle du livre** : bras comprimé avec $N=\bar N/2$, col assimilé à une colonne d'Euler de longueur efficace $l_c=\xi l/2$ :
$$N_c=\frac{4\pi^2EI_c}{\xi^2l^2},\qquad h_c\to h_c(\xi)\;\Rightarrow\;N_c(\xi)\propto\xi\,(3-3\xi+\xi^2)^3$$
$$\frac{dN_c}{d\xi}\propto(3-3\xi+\xi^2)^2\,(3-12\xi+7\xi^2)=0\;\Rightarrow\;\boxed{\xi_{opt}=\frac{6-\sqrt{15}}{7}\approx0.304},\quad l_{c,opt}=\xi_{opt}\frac l2\approx\frac{l}{6.58}$$
(racines de $7\xi^2-12\xi+3$ : $(6\pm\sqrt{15})/7$, on garde celle dans $]0,1[$.) Vérifié.
- **Conclusion de la slide p. 14** : raccourcir les cols ($\xi\downarrow$) donne un col plus court (☺), une raideur de compression plus grande (☺), une raideur naturelle plus faible (☺), mais un col plus mince (☹, limite technologique). Pratique du livre : on prend la plus petite épaisseur usinable, on en déduit $\xi$ par $f_{adm}$, puis $l_c=\xi l/2$.

> [!warning] Charge critique : l'optimum 0.3 dépend du modèle d'Euler simplifié
> Le livre (formules 5.72 et 5.96-5.98) utilise $N_c=4\pi^2EI_c/(\xi^2l^2)$. Mon recalcul avec le modèle complet (col élastique + bras rigide qui bascule, équation $u\tan u=\xi/(1-\xi)$, $N_c=EI_cu^2/l_c^2$) donne une charge critique **croissante** jusqu'à $\xi=1$, sans maximum. À l'examen, on utilise le résultat du cours ($\xi_{opt}=(6-\sqrt{15})/7$). Complément, doute non résolu : le modèle du livre n'est exact pour aucun $\xi$ sauf approximativement pour des cols moyens.

### Table à cols circulaires (*right-circular hinges*) (S11, p. 15-20)
Cols en demi-cercles concaves de rayon $r$, épaisseur minimale $h_{min}$ (notée $e$ dans les formules). Profil : $h(x)=2r+e-2\sqrt{r^2-(r-x)^2}$, $0\le x\le2r$. Avantage sur le col prismatique : **pas d'angle vif**, donc pas de concentration de contrainte.

> [!warning] Condition « $r<5h_{min}$ » de la slide p. 15 : l'inégalité est inversée
> La slide dit : « if $r<5h_{min}$, stress concentration effects are considered negligible ». Le livre (§4.5.1, éq. 4.12) donne la définition du col circulaire : $r/e>5$ (« rayon des demi-cercles au moins supérieur à cinq fois l'épaisseur minimale »), condition qui garantit un facteur de concentration voisin de 1. **Correct : concentration négligeable si $r>5\,h_{min}$.** Physiquement : un rayon grand = transition douce = peu de concentration ; un petit rayon est un angle vif. Domaine de la formule ci-dessous : $r/e\ge5$ (exemple p. 19 : $r/e=40$).

**Raideur angulaire** du col (couple $M$, rotation $\theta$) :
- Formule « exacte » : $K=\dfrac{M}{y'(2r)}$ avec $y''=\dfrac{M}{EI(x)}$, donc $K=\left[\displaystyle\int_0^{2r}\frac{12\,dx}{E\,b\,h(x)^3}\right]^{-1}$.
- Formule simplifiée (domaine $1\,\mu\mathrm{m}<e<1\,\mathrm{mm}$, $0.1\,\mathrm{mm}<r<1\,\mathrm{m}$ d'après la slide ; erreur $<2.6\,\%$) :
$$\boxed{K\approx0.07\,E\,b\,e^{2.5}\,r^{-0.5}}\qquad(\text{coefficient exact }2/(9\pi)=0.0707)$$
- Dimension : $\mathrm{Pa}\cdot\mathrm{m}\cdot\mathrm{m}^{2.5}\cdot\mathrm{m}^{-0.5}=\mathrm{Pa\,m}^3=\mathrm{N\,m}$ ✓ ($K$ en N m/rad).
- Lois de similitude (slide) : $K^*\propto b^*,\ E^*,\ e^{*\,2.5},\ r^{*\,-0.5}$.
- Col standard de la slide : $e=50\,\mu\mathrm{m}$, $r=3\,\mathrm{mm}$. Recalcul : intégrale exacte $0.0480$ N m/rad (pour $E=210$ GPa, $b=10$ mm), formule $0.0474$ : écart 1.3 %. ✓
- La slide p. 17 montre aussi un abaque (rayon $r$ en fonction de l'épaisseur $e$, courbes de raideur normalisée), repris en p. 20.

**Course admissible d'une table à lames à cols circulaires** (4 cols, lames de longueur $l$ entre centres des cols) : le moment max est $M=Fl/2$ à chaque col ; $\sigma=6M/(be^2)$ donne $M_{adm}=b\,e^2\sigma_{adm}/6$. Chaque col tourne de $\pm\theta$ avec $\theta_{adm}=M_{adm}/K$, et la table bouge de $f=\theta\,l$ :
$$\theta_{adm}=\frac{M_{adm}}{K}=\frac{3\pi}{4}\,\frac{\sigma_{adm}}{E}\sqrt{\frac re},\qquad \boxed{f_{max}\approx\frac{3\pi\,\sigma_{adm}\,r^{0.5}\,l}{4\,E\,e^{0.5}}=f_{max,n}\,\frac{\sigma_{adm}\,l}{E}}$$
avec $f_{max,n}=\dfrac{3\pi}{4}\sqrt{\dfrac re}\approx15$ pour $r/e=40$ : c'est la **course linéaire normalisée** lue sur l'abaque (p. 20, axe de droite, la croix « + » marque le point de l'exemple).
- **Loi de similitude** : $e\to e/2\ \Rightarrow\ f_{max}\to\sqrt2\,f_{max}$ (car $f\propto e^{-0.5}$). Conséquences en même temps : $K\to K/2^{2.5}=K/5.66$, $F_{adm}\propto be^2\to F_{adm}/4$, $r/e$ double (reste $>5$). Plus le col est fin, plus il tourne, mais moins il supporte de force.
- Parasite (p. 18) : pour une rotation de $5^\circ$ le déplacement $PP'$ du centre de rotation d'un pivot à col vaut quelques $10^{-4}\,L$ ($\approx 6\times10^{-4}L$ pour $r/L\to0$, $1.7\times10^{-4}L$ pour $r/L=0.5$, lecture de la courbe) : il **diminue** quand $r/L$ augmente. Le col circulaire est donc plus précis qu'un col à angle vif (les trois formes dessinées : col carré, col arrondi, col circulaire).

### Récapitulatif guidages en translation (S11, p. 21)
Table à lames parallèles : translation parabolique, **point d'entraînement à mi-hauteur**, **écartement des lames**, calcul de raideur et course. Cols prismatiques : rapports de raideur élevés (☺), élancement plus faible (☺), épaisseur réduite = limite technologique (☹). Optimisation de la forme du col.

### Pivots flexibles : types (S11-12, p. 22)
Trois familles de la slide : pivot à lames croisées **séparées** (*cross spring pivot*, 3D), **non séparées** (*unseparated*, plan), **RCC** (*remote-center-compliance*, plan, axe de rotation hors de la structure).

### Pivot à lames croisées symétrique (S12, p. 23-24)
Deux lames de longueur $l$ qui se croisent sans se toucher (plans différents), axe de rotation à la **croisée** (à mi-longueur). Chaque lame subit un moment **constant** $-M$ (flexion pure, diagramme rectangulaire de la slide p. 24) :
$$\theta=\frac{M\,l}{E\,I}\;\Rightarrow\;K_{lame}=\frac{EI}{l},\qquad \boxed{K_\theta=\frac{2EI}{l}=\frac{E\,b\,h^3}{6\,l}}$$
$$\sigma_{max}=\frac{Mh}{2I}=\frac{Eh\theta}{2l}\;\Rightarrow\;\boxed{\theta_{adm}=\frac{2\,\sigma_{adm}\,l}{E\,h}}$$
- Deux lames en parallèle : $2EI/l$. Le livre donne la même chose (éq. 6.2, 6.3). Grandes rotations (Haringx) : à $45^\circ$ la raideur monte de 10 % et la contrainte de 30 % par rapport aux formules d'arc de cercle.
- Avantages : **plus grande course**, disponible dans le commerce. Inconvénients : **grande translation parasite**, structure **3D** (difficile à fabriquer). Translation parasite $PP'\approx0.1\,l\,\theta^2$ (livre : 0.112-0.125 $l\theta^2$ selon Haringx/Mesnager ; formule généralisée plus bas : $\theta^2L/(12)$ à $\alpha=0$, voir $\alpha=45^\circ$ : $0.118\,L\theta^2$ ✓).

### Pivot à lames croisées non séparées (S12, p. 25)
Les deux lames sont **fusionnées** dans le même plan (monolithique, usinable par électroérosion : mention seulement). Longueur d'une lame d'un encastrement à l'autre : $L$ ; demi-lame : $l=L/2$. Hypothèse (petits angles) : le croisement est l'axe de rotation fixe. Chaque **demi-lame** est donc une poutre encastrée en bout, dont l'autre extrémité (le croisement) a **flèche nulle** et tourne de $\alpha=\theta/2$ (le bloc tourne de $\theta$ en deux demi-tours).
- Poutre encastrée, rotation imposée $\alpha$ en bout, flèche nulle : $M_{tip}=\dfrac{4EI\alpha}{l}$, force $\dfrac{6EI\alpha}{l^2}$ ; le moment passe de $-M/2$ (encastrement) à $+M$ (bout), **nul à $l/3$** de l'encastrement : c'est le diagramme de la slide.
- $M_{tip}=\dfrac{4EI(\theta/2)}{L/2}=\dfrac{4EI\,\theta}{L}$ par lame ; deux lames :
$$\boxed{K_\theta=\frac{8EI}{L}}\qquad\boxed{\theta_{adm}=\frac{\sigma_{adm}\,L}{2\,E\,h}}\qquad(\sigma=\tfrac{M_{tip}h}{2I}=\tfrac{2Eh\theta}{L})$$
- **Facteur 4** par rapport au pivot **séparé** de mêmes lames (même $L$, $E$, $I$) : raideur $8/2=4$ fois plus grande, course $2/(1/2)=4$ fois plus petite. Explication : dans le pivot séparé le moment est constant et vaut $EI\theta/L$ ; dans le pivot non séparé le bout est tenu en position (pas de flèche), il faut un moment $4EI\alpha/l$ pour tourner de $\alpha$ sur une longueur moitié : la demi-lame est plus courte (donc plus raide) et son moment est concentré à l'extrémité (donc contrainte plus élevée à rotation égale).
- ☺ structure plane, monolithique ; ☹ 4 fois moins de course, 4 fois plus raide que les lames séparées identiques.
> [!warning] Le livre contredit sa propre formule sur la course
> Le livre (formule 6.5) et la slide p. 25 disent « un quart de la course du pivot séparé ». Son tableau récapitulatif de fin de livre (p. 131) donne pourtant $\pm14^\circ$ (moitié de $\pm28^\circ$). Avec les mêmes données : $28^\circ/4=7^\circ$. On garde le facteur 4 (formule et slide).

### Pivot à lames croisées asymétrique (S12, p. 26)
Si l'axe n'est pas au milieu des lames mais à $p=0.127\,L$ de l'extrémité ($n=0.873\,L$ de l'autre), **la translation parasite s'annule** (au second ordre en $\theta$). C'est le zéro du facteur $(9\delta^2+9\delta+1)$ de la formule généralisée :
$$9\delta^2+9\delta+1=0\;\Rightarrow\;\delta=-\frac12\pm\frac{\sqrt5}{6}\in\{-0.1273,\ -0.8727\}\;\Rightarrow\;p=0.127L,\ n=0.873L$$
Par rapport au pivot croisé symétrique : raideur multipliée de $\approx2.7$ (la slide dit $\approx3.3$, voir piège), course divisée par $3.24$ (slide : $3.2$ ✓). Source : Wittrick (1951).

### Pivot RCC (*Remote-Center-Compliance*) (S12, p. 27)
Deux lames de longueur $l$ (largeur $b$, épaisseur $h$, $e$ entre lames dans la figure) qui ne se croisent pas : l'axe de rotation $O$ est **hors de la structure**, à la distance $p$ du bout de lame (« pivot virtuel »). Diagramme de moment : linéaire, moment max au bout.
- ☺ structure plane ; axe virtuel (libre pour y placer un objet) ; ☹ **course limitée, surtout si $p$ est grand** ; ☹ **raideur élevée, surtout si $p$ est grand**.
- C'est le cas $\delta=p/L>0$ de la formule généralisée (le livre : $\pm5^\circ$ pour $p=l/4$, $\pm7^\circ$ si $p\to0$, pour des lames dont la lame simple fait $\pm28^\circ$).

### Pivot à lames croisées généralisé (S12, p. 28-29)
Une lame de longueur $L$ encastrée à la base ; le bloc mobile tourne de $\theta$ autour d'un axe situé à la distance $p$ du bout de la lame, $\delta=p/L$ ($\delta<0$ axe dans la lame, $\delta>0$ axe dehors). Le bout de la lame tourne de $\theta$ et se déplace de $-p\,\theta$. Superposition de flexions (cantilever) : $w=\dfrac{FL^3}{3EI}+\dfrac{ML^2}{2EI}$, $\theta=\dfrac{FL^2}{2EI}+\dfrac{ML}{EI}$. Résultats pour une lame (sympy) :
$$F=-\frac{6EI\theta\,(1+2\delta)}{L^2},\quad M_{bout}=\frac{2EI\theta\,(2+3\delta)}{L},\quad M_{base}=-\frac{2EI\theta\,(1+3\delta)}{L}$$
Deux lames, énergie $\tfrac12K\theta^2=2U$ :
$$\boxed{K_\theta=\frac{8EI}{L}\left(3\delta^2+3\delta+1\right)},\qquad I=\frac{bh^3}{12},\ \delta=\frac pL$$
$$\boxed{\theta_{adm}=\frac{\sigma_{adm}L}{E\,h\,(2+3\delta)}}\qquad\boxed{\lvert PP'\rvert\approx\left\lvert\frac{(9\delta^2+9\delta+1)\,\theta^2L}{15\cos\alpha}\right\rvert}$$
- $\alpha$ : demi-angle entre les deux lames ; $\theta$ en radians ; $\sigma_{adm}$ contrainte admissible dans les lames.
- **Vérification par cas limites** :

| Cas | $\delta$ | $K_\theta$ | $\theta_{adm}$ | Moment le long de la lame |
|---|---|---|---|---|
| Croisé symétrique | $-0.5$ | $\dfrac{8EI}{L}\cdot\dfrac14=\dfrac{2EI}{L}$ ✓ | $\dfrac{\sigma L}{Eh\cdot0.5}=\dfrac{2\sigma L}{Eh}$ ✓ | constant $=EI\theta/L$, $F=0$ ✓ |
| Non séparé | $0$ | $\dfrac{8EI}{L}$ ✓ | $\dfrac{\sigma L}{2Eh}$ ✓ | $-M/2\to M$, nul à $L/3$ ✓ |
| Asymétrique | $-0.127$ | $5.34\,EI/L$ | $0.618\,\sigma L/(Eh)$ | |
| RCC | $>0$ | croît | décroît | linéaire |

- **Domaine de $\theta_{adm}$** : la formule suppose le moment maximal au **bout** ($\lvert3\delta+2\rvert\ge\lvert3\delta+1\rvert$, soit $\delta\ge-0.5$), domaine des graphiques de la slide ($-0.5\le\delta\le0.2$). Pour $\delta<-0.5$, le maximum est à la base, remplacer $(2+3\delta)$ par $\lvert1+3\delta\rvert$ (Complément).
- Graphiques p. 29, exemple $\sigma_{adm}/E=0.4\,\%$, $L/h=50$ : $\theta_{max}(\delta)=0.2/(2+3\delta)$ rad vaut $22.9^\circ$ à $\delta=-0.5$, $11.5^\circ$ à $\delta=0$, $4.4^\circ$ à $0.2$ ✓ (lecture graphique 23, 11, 4.5). Raideur normalisée $\tilde K=KL/(EI)=8(3\delta^2+3\delta+1)$ : 2 à $-0.5$, 13.8 à $0.2$ ✓.
- Translation parasite normalisée pour $\theta=15^\circ$, $\alpha=45^\circ$ : $\lvert PP'\rvert/L=0.81\,\%$ ($\delta=-0.5$), 0 ($\delta=-0.127$), $0.65\,\%$ ($\delta=0$), $2.04\,\%$ ($\delta=0.2$) ✓ (la courbe de la slide : minimum nul à $\delta\approx-0.12$ ✓).

### Pivot croisé à cols, RCC à cols, comparaison (S12, p. 30-32)
- **Pivot croisé à quatre cols** (p. 30) : deux chaînes cinématiques à cols circulaires qui se croisent (comme un parallélogramme croisé), centre instantané $P$ qui se déplace en $P'$ ; **3D** car les deux chaînes se croisent. Figure : [[Flex_4_SIZING_2021.pdf#page=30|slide p. 30]]. Livre : raideur angulaire du pivot croisé $\approx$ raideur angulaire de chaque col, course voisine du **double** de celle d'un col.
- **RCC à cols** (p. 31) : mêmes cols, structure **plane**, paramètres $\eta$ (position de l'axe), angles $\alpha,\beta,\gamma,\delta$ des quadrilatères. Figure : [[Flex_4_SIZING_2021.pdf#page=31|slide p. 31]].
- **Comparaison** (p. 32), pivots inscrits dans le même carré de côté 1, RCC avec $\eta=1/4$ :

| | RCC à cols | Croisé à cols |
|---|---|---|
| Rotation max du col le plus sollicité pour une rotation $\gamma$ du bloc | $>\gamma$ (☹) | $\approx\gamma/2$ (☺) |
| Translation parasite $PP'$ | $\approx$ égale pour les deux (livre : $\approx1.5\times$ celle des lames croisées) | idem |
| Fabrication | plane (☺) | 3D (☹) |

Conclusion : à encombrement égal, le croisé a presque **le double de course**, le RCC est plus facile à usiner.

### Récapitulatif pivots (S12, p. 33)
Pivots à lames croisées (séparées : 3D, **grande** course ; non séparées : 2D, **courte** course), RCC, translation parasite, barres de torsion (cité seulement : torsion de lames, voir [[07_Torsion]]).

### Tableau « critère → quel guidage » (Complément, synthèse du chapitre)

| Critère | Choix | Pour | Contre |
|---|---|---|---|
| Course linéaire maximale, fabrication simple | **Table à 2 lames** | $x_{adm}=\sigma l^2/(3Eh)$, formule simple, très sensible au **point d'entraînement** | raideur de compression plus faible, $\lambda=3x^2/(5l)$ |
| Raideur transverse/compression élevée à course égale | **Table à cols prismatiques** ($\xi\approx0.2$-$0.3$) | $K_c/K_0$ grand, col court | cols minces (limite d'usinage), angles vifs |
| Pas de concentration de contrainte, miniature | **Table à cols circulaires** ($r/e>5$) | pas d'angle vif, $f_{max}=\frac{3\pi}{4}\frac{\sigma}{E}\sqrt{r/e}\,l$ | course plus faible que lame de même $l$, $K\propto e^{2.5}$ sensible à l'épaisseur |
| Plus grande course angulaire | **Pivot croisé symétrique** (lames séparées) ou **croisé à 4 cols** | flexion pure, $\theta_{adm}=2\sigma l/(Eh)$ | 3D, grande translation parasite (lames) |
| Pivot plan, monolithique | **Non séparé** | 2D, une seule pièce | course et raideur $\times\frac14$ et $\times4$ |
| Translation parasite nulle | **Asymétrique** $p=0.127L$ | $PP'\to0$ au 2e ordre | course $/3.2$, raideur $\times2.7$ |
| Axe de rotation hors de la matière (pivot virtuel) | **RCC** | structure plane, axe libre | course limitée, raideur élevée si $p$ grand |
| Pivot plan à grande course, cols | **RCC à cols** ($\eta=1/4$) | plan, cols circulaires | course $\le$ moitié du croisé |

## Méthodes

> [!abstract] 1. Dimensionner une table à lames parallèles (Ex 11.5 questions 1-3)
> 1. $\sigma_{adm}=\sigma_D/S$.
> 2. $x_{adm}=\dfrac{\sigma_{adm}l^2}{3Eh}$.
> 3. $\lambda=\dfrac{3x_{adm}^2}{5l}$ (ou pour un $x$ donné).
> 4. $I=bh^3/12$, $K=\dfrac{24EI}{l^3}$ (table de 2 lames).
> 5. Force pour atteindre $x_{adm}$ : $F=Kx_{adm}$ ; comparer à la force de l'actionneur.
> Vérifier dimension de chaque résultat, donner la formule avant le nombre.

> [!abstract] 2. Courbe force-course avec actionneur « pusher » et ressort de précharge (Ex 11.5 questions 4-6, 10)
> 1. Le pusher ne peut que **pousser** (jusqu'à $F_{pusher}$). Le guidage et le ressort doivent le rappeler avec au moins $F_{min}$ pour garder le contact.
> 2. Sans ressort : $F_g=Kx\ge F_{min}\Rightarrow x_{min}=F_{min}/K$ ; course utile $x_{adm}-x_{min}$.
> 3. Avec ressort de raideur $K_s$ précontraint : à $-x_{adm}$ il faut $F_s=F_{min}+Kx_{adm}$ ; compression $x_{butée}=(Kx_{adm}+F_{min})/K_s$ ; $x_{pré}=x_{butée}+x_{adm}$ ; $F_{pré}=K_sx_{pré}$.
> 4. Force totale $F(x)=Kx+F_{pré}+K_sx$. Plage utile : là où $F_{min}\le F(x)\le F_{pusher}$.

> [!abstract] 3. Trouver $l_c$ d'une table à cols prismatiques (Ex 11.5 question 8)
> 1. Course demandée $x_{adm}$ ; $f_{adm}(\xi)=[1-(1-\xi)^3]\dfrac{\sigma l^2}{3Eh_c}$.
> 2. $h$ du col donné : poser $f_{adm}=x_{adm}$ ; avec $x_{adm}=\sigma l^2/(3Eh)$ (lame uniforme de même $\sigma$) : $1-(1-\xi)^3=h_c/h$.
> 3. $\xi=1-(1-h_c/h)^{1/3}$, $l_c=\xi l/2$.
> 4. Raideur : $K=2Ebh_c^3/[\xi(3-3\xi+\xi^2)l^3]$.

> [!abstract] 4. Col circulaire : raideur et course (exemple p. 19)
> 1. Vérifier $r/e>5$.
> 2. $K=0.07Ebe^{2.5}r^{-0.5}$ ; $M_{adm}=be^2\sigma_{adm}/6$ ; $\theta_{adm}=M_{adm}/K$.
> 3. $f_{max}=\theta_{adm}\,l$ pour une lame à deux cols (ou $3\pi\sigma r^{0.5}l/(4Ee^{0.5})$), ou lecture sur abaque : $f_{max}=f_{max,n}\sigma l/E$.
> 4. Pour une variation : loi de similitude ($e^{-0.5}$, $e^{2.5}$, $r^{\pm0.5}$).

> [!abstract] 5. Choisir et dimensionner un pivot à lames
> 1. Position de l'axe $\to\delta=p/L$ ($-0.5$ croisé, $0$ non séparé, $>0$ RCC).
> 2. $K_\theta=\dfrac{8EI}{L}(3\delta^2+3\delta+1)$, $\theta_{adm}=\dfrac{\sigma_{adm}L}{Eh(2+3\delta)}$ (si $\delta\ge-0.5$).
> 3. Translation parasite : $\dfrac{(9\delta^2+9\delta+1)\theta^2L}{15\cos\alpha}$ ; elle est nulle pour $\delta=-0.127$.
> 4. Toujours donner $\theta$ en rad, puis convertir en degrés.

> [!abstract] 6. Convertisseur par translations parasites (Ex 11.6)
> 1. Chaque lame de $k=12EI/L^3$, trois en parallèle : $k_{eq}=3k$.
> 2. Raccourcissement d'une lame déformée de $x$ : $3x^2/(5L)$. Lame prédéformée de $x_0$ puis poussée à $x_0+x$ : $3[(x+x_0)^2-x_0^2]/(5L)$.
> 3. Sortie = différence des raccourcissements : $y=y''-y'$.
> 4. Simplifier : le terme en $x^2$ disparaît, $y$ est **linéaire** en $x$ : rapport constant $i=x/y$.

## Exemples

> [!example] Slide p. 19 : course admissible d'une table à cols circulaires
> Données : $e=100\,\mu\mathrm{m}$, $r=4\,\mathrm{mm}$, $b=10\,\mathrm{mm}$, $l=50\,\mathrm{mm}$, $E=210\,\mathrm{GPa}$, $\sigma_{adm}=800\,\mathrm{MPa}$ (livre p. 94 et 137).
> Analytique : $r/e=40>5$ ✓. $f_{max}=f_{max,n}\,\sigma_{adm}l/E$ ; formule simplifiée $f_{max}=\dfrac{3\pi\sigma_{adm}r^{0.5}l}{4Ee^{0.5}}$.
> Numérique :
> - Abaque : $f_{max,n}\approx15$ $\Rightarrow f_{max}=15\times800\cdot10^6\times0.05/210\cdot10^9=2.86\,\mathrm{mm}$ ✓.
> - Formule simplifiée : $2.84\,\mathrm{mm}$ ✓ (recalcul : $2.838$).
> - Valeur exacte (slide, programme Matlab) : $2.83\,\mathrm{mm}$ (recalcul $M_{adm}l/K_{exact}=2.830$ ✓).
> - Loi de similitude : $e\to e/2$ (50 µm) donne $f_{max}\to\sqrt2\,f_{max}=4.0\,\mathrm{mm}$. Complément : $K_{col}$ passe de $0.232$ à $0.041$ N m/rad (÷5.66), $F_{adm}$ est ÷4.
> Complément (table complète) : $K_{col}=0.232$ N m/rad, $F_{adm,lame}=be^2\sigma/(3l)=0.533\,\mathrm{N}$, $K_{table}=4K_{col}/l^2=372\,\mathrm{N/m}$, $x=F/K=2.87\,\mathrm{mm}$ (cohérent avec 2.84, écart du coefficient $0.07$ vs $0.0707$).

> [!example] Ex 11.5 : table à lames parallèles entraînée par un « pusher » (Série 11)
> **Données reconstituées** (la solution ne donne pas l'énoncé ; chaque valeur est déduite d'un résultat imprimé) :
> - $l=L=50\,\mathrm{mm}$ (de $\lambda=3x^2/(5L)$ avec $x=6.72$, $\lambda=0.54$) ; $b=10\,\mathrm{mm}$, $h=0.3\,\mathrm{mm}$, $E=193\,\mathrm{GPa}$ (la solution impose $Eh=5.79\cdot10^7\,\mathrm{N/m}$ et $bh^2=9.0\cdot10^{-10}\,\mathrm{m}^3$ ; ce jeu, acier inoxydable, en est un possible) (donnée reconstituée).
> - $\sigma_D=1400\,\mathrm{MPa}$, $S=3$, soit $\sigma_{adm}=467\,\mathrm{MPa}$ (donnée reconstituée de $\sigma_D/S=467$).
> - $F_{pusher}=10\,\mathrm{N}$, $F_{min}=2\,\mathrm{N}$ (lus sur les graphiques) ; ressort de précharge $K_s=500\,\mathrm{N/m}$ (de $F_{pré}/x_{pré}=10.96/21.92$) ; cols : épaisseur $h_c=0.1\,\mathrm{mm}$ (de $\xi\,(3-3\xi+\xi^2)=1/3$ avec $L_c=3.1605\,\mathrm{mm}$ et de l'asymptote 20 mm de la courbe) (données reconstituées).
>
> **1. Course admissible.** $x_{adm}=\dfrac{\sigma_{adm}L^2}{3Eh}=\dfrac{467\cdot10^6\times(0.05)^2}{3\times193\cdot10^9\times0.3\cdot10^{-3}}=\boxed{6.72\,\mathrm{mm}}$.
> **2. Mouvement parasite.** $\lambda=\dfrac{3x_{adm}^2}{5L}=\boxed{0.54\,\mathrm{mm}}$.
> **3. Force.** $I=bh^3/12=2.25\cdot10^{-14}\,\mathrm{m}^4$ ; $K=\dfrac{24EI}{L^3}=\boxed{834\,\mathrm{N/m}}$ ; $F=Kx_{adm}=\boxed{5.6\,\mathrm{N}}<10\,\mathrm{N}$ : l'actionneur a assez de force.
> **4. Course minimale** pour garantir la précharge $F_{min}$ : $x_{min}=F_{min}/K=\boxed{2.4\,\mathrm{mm}}$ ; course utilisable $x_{adm}-x_{min}=4.32\,\mathrm{mm}$ (graphique 1 : la droite $F=Kx$, rectangle gris de $x_{min}$ à $x_{adm}$, force de 2 à 5.6 N, sous le pusher à 10 N).
> **5. Ressort de précharge** (rappel pour garder le contact sur toute la course) : à $-x_{adm}$ le guidage pousse $-5.6\,\mathrm{N}$, donc le ressort doit fournir $F+F_{min}=5.6+2=7.6\,\mathrm{N}$ :
> - $x_{butée}=\dfrac{F+F_{min}}{K_s}=\dfrac{7.6}{500}=15.20\,\mathrm{mm}$ ($F=5.6\,\mathrm{N}$ ici est la force du guidage à $x_{adm}$).
> - $x_{pré}=x_{butée}+x_{adm}=\boxed{21.92\,\mathrm{mm}}$ ; $F_{pré}=K_sx_{pré}=\boxed{10.96\,\mathrm{N}}$.
> **6. Caractéristique guidage + ressort** : $F(x)=Kx+K_s(x_{pré}+x)$, raideur totale $1334\,\mathrm{N/m}$. Aux extrémités : $F(-x_{adm})=2\,\mathrm{N}$, $F(+x_{adm})=5.6+14.32=19.9\,\mathrm{N}>F_{pusher}$. Le pusher ne peut pas aller jusqu'à $+x_{adm}$ : $F(x)=10\,\mathrm{N}$ en $x=-0.72\,\mathrm{mm}$, plage utilisable $[-6.72,-0.72]\,\mathrm{mm}=6.0\,\mathrm{mm}$ (rectangle de gauche), mieux que 4.32 mm mais encore loin des 13.4 mm possibles.
> **7. Mesures pour diminuer la raideur du système** : ressort de précharge moins raide ; guidage moins raide (lames plus minces) ; guidage à quatre cols ; mécanisme de compensation de raideur.
> **8. Longueur minimale des cols** (même $S$, mêmes $E$, $\sigma_{adm}$) : avec $f_{adm}=[1-(1-\xi)^3]\dfrac{\sigma L^2}{3Eh_c}$ et $x_{adm}=\dfrac{\sigma L^2}{3Eh}$, la condition $f_{adm}=x_{adm}$ donne $1-(1-\xi)^3=\dfrac{h_c}{h}=\dfrac13$, soit $\xi=1-(2/3)^{1/3}=0.1264$ et $L_c=\dfrac{\xi L}{2}=\boxed{3.16\,\mathrm{mm}}$ (la solution : 3.1605). La courbe $f_{adm}(L_c)$ sature à 20 mm.
> **9. Table à quatre cols** : $\xi=2L_c/L=0.1264$ ; $K_{cols}=\dfrac{2Ebh_c^3}{\xi(3-3\xi+\xi^2)L^3}=\boxed{92.6\,\mathrm{N/m}}$ ; $F_{cols}=K_{cols}x_{adm}=\boxed{0.62\,\mathrm{N}}$ (9 fois plus souple).
> **10.** $x_{butée}=\dfrac{0.62+2}{500}=5.24\,\mathrm{mm}$ ; $x_{pré}=5.24+6.72=11.96\,\mathrm{mm}$ ; $F_{max}=K_{cols}x_{adm}+K_s(x_{pré}+x_{adm})=0.62+500\times18.68\cdot10^{-3}=\boxed{9.96\,\mathrm{N}}\le10\,\mathrm{N}$ : **toute la plage $\pm x_{adm}$ est utilisable** (grand rectangle), avec force d'appui $\ge F_{min}$.

> [!example] Ex 11.6 : convertisseur micrométrique (Série 11)
> **Données reconstituées** : trois lames identiques, longueur $L=30\,\mathrm{mm}$ (de la courbe $i(x_0)$ : $i=1000$ pour $x_0=0.025\,\mathrm{mm}$ donne $L=6x_0i/5$) ; $Ebh^3=0.0168\,\mathrm{N\,m}^2$ (de $k_{eq}=1867\,\mathrm{N/m}$ ; jeu plausible $E=210\,\mathrm{GPa}$, $b=10\,\mathrm{mm}$, $h=0.2\,\mathrm{mm}$) ; entrée $x=2\,\mathrm{mm}$ (de $y'=80\,\mu\mathrm{m}$) ; pré-déformation $x_0=0.5\,\mathrm{mm}$ (de $i=50$) (données reconstituées).
> Principe : trois lames en parallèle guident le bloc d'entrée. Deux sont droites, une est **pré-déformée** de $x_0$. Le bloc de sortie $S$ est lié au **raccourcissement différentiel**.
> **1. Raideur** : $k_{eq}=3\,k_{lame}=3\cdot\dfrac{12EI}{L^3}=3\cdot\dfrac{12E}{L^3}\cdot\dfrac{bh^3}{12}=\dfrac{3Ebh^3}{L^3}=\boxed{1867\,\mathrm{N/m}}$.
> **2.1 Raccourcissement des deux lames droites** : $y'=\dfrac{3x^2}{5L}=\boxed{80\,\mu\mathrm{m}}$.
> **2.2 Déplacement vertical de $S$** : lame pré-déformée, raccourcissement $y''=\dfrac{3(x+x_0)^2}{5L}-\dfrac{3x_0^2}{5L}=120\,\mu\mathrm{m}$ ; $y=y''-y'=\boxed{40\,\mu\mathrm{m}}$.
> **3. Rapport de transmission** : $i=\dfrac{x}{y}=\boxed{50}$. Démonstration de la constance :
> $$y=\frac{3}{5L}\left[(x+x_0)^2-x_0^2-x^2\right]=\frac{3}{5L}\,2x\,x_0=\frac{6x_0}{5L}\,x\;\Rightarrow\;\boxed{i=\frac xy=\frac{5L}{6x_0}}$$
> Le terme parabolique en $x^2$ de la lame droite est **compensé** par celui de la lame prédéformée : sortie linéaire, indépendante de $x$ (au second ordre).
> **4. $i(x_0)$** : hyperbole $i=5L/(6x_0)$ ; $i=50$ à $x_0=0.5\,\mathrm{mm}$, $i=1000$ à $x_0=0.025\,\mathrm{mm}$, $i\to\infty$ si $x_0\to0$. Complément : force d'entrée à $x=2\,\mathrm{mm}$ : $F=k_{eq}x=3.7\,\mathrm{N}$.

> [!example] Pivots : comparaison chiffrée d'un pivot de $L=20\,\mathrm{mm}$ (Complément, pour s'entraîner)
> Lames $h=0.1\,\mathrm{mm}$, $E=210\,\mathrm{GPa}$, $\sigma_{adm}=500\,\mathrm{MPa}$ : $\sigma/E=2.38\cdot10^{-3}$, $L/h=200$, produit $=0.476$.
> - Croisé symétrique $\delta=-0.5$ : $\theta_{adm}=2\times0.476=0.95\,\mathrm{rad}$ ?? hors domaine (petits angles). Retenir : l'hypothèse $\theta\ll1$ fixe la limite (au-delà de $\approx0.5\,\mathrm{rad}$ les formules perdent leur précision, Haringx : +10 % de raideur à 45°).
> - Non séparé $\delta=0$ : $0.476/2=0.238\,\mathrm{rad}=13.6^\circ$.
> - RCC $\delta=0.25$ : $0.476/2.75=0.173\,\mathrm{rad}=9.9^\circ$.
> Ordre de grandeur uniquement : choisir $L/h$ et $\sigma/E$ décide de la course avant le choix du pivot.

## Réflexes QCM

Aucune question clicker n'apparaît dans les slides de ce chapitre. Réflexes à connaître :

| Si... | alors... |
|---|---|
| $l\times2$ (table à lames, $b,h$ fixes) | $K\to K/8$ ; $x_{adm}\times4$ ; $F_{adm}/2$ ; $\lambda$ (à $x$ fixé) $/2$ ; $\lambda$ à $x_{adm}$ : $\times8$ ; $\bar N_c/4$ |
| $h\times2$ | $K\times8$ ; $x_{adm}/2$ ; $F_{adm}\times4$ ; $\bar N_c\times8$ |
| $b\times2$ | $K\times2$ ; $x_{adm}$ **inchangé** ; $F_{adm}\times2$ ; $\bar N_c\times2$ |
| $E\times2$ | $K\times2$ ; $x_{adm}/2$ ($\sigma_{adm}$ fixé) |
| $\sigma_{adm}\times2$ | $x_{adm}\times2$ ; $\lambda_{max}\times4$ |
| $e$ (écart des lames) $\times2$ | $K$ inchangée ; rotation parasite $\varphi\propto1/e^2$ : $/4$ |
| $d$ (écart au point d'entraînement) $\times2$ | $\varphi\times2$ |
| Col circulaire : $e\to e/2$ | $f_{max}\times\sqrt2$ ; $K/5.66$ ; $F_{adm}/4$ |
| Col circulaire : $r\times2$ | $f_{max}\times\sqrt2$ ; $K/\sqrt2$ |
| Col circulaire : $b\times2$ | $K\times2$ ; $f_{max}$ inchangé |
| Pivot non séparé vs séparé (mêmes lames) | $K\times4$, $\theta_{adm}/4$ |
| Pivot croisé symétrique : $l\times2$ | $K/2$ ; $\theta_{adm}\times2$ |
| $\delta$ augmente de $-0.5$ vers $+0.2$ | $K$ augmente ($2\to13.8$), $\theta_{adm}$ diminue |

Vrai/faux :
1. La raideur d'une table à deux lames dépend de l'écartement $e$ des lames. **Faux** : $K=2Ebh^3/l^3$ ; $e$ ne joue que sur la rotation parasite.
2. La course admissible d'une lame ne dépend pas de la largeur $b$. **Vrai.**
3. Il faut pousser une table à lames parallèles en haut de la table. **Faux** : à **mi-hauteur** des lames.
4. Le mouvement parasite est $\lambda=3x^2/(5l)$, proportionnel à $x$. **Faux** : proportionnel à $x^2$.
5. Un col circulaire avec $r<5e$ est sans concentration de contrainte. **Faux** : c'est $r>5e$ (erreur de la slide p. 15).
6. Raccourcir les cols prismatiques augmente la raideur de compression. **Vrai** (mais le col devient plus mince).
7. Le pivot à lames croisées non séparé a la même course que le séparé. **Faux** : $1/4$.
8. Le pivot RCC a une course élevée si $p$ est grand. **Faux** : course limitée, raideur élevée.
9. $\xi=1$ est une lame uniforme, $\xi\to0$ des cols très courts. **Vrai.**
10. Le pivot croisé à cols a environ le double de course du RCC. **Vrai** (comparaison p. 32).

Contrôles rapides : $x_{adm}$ en m avec $l$ en m, $h$ en m ; $\theta_{adm}$ en rad ; $r/e>5$ avant d'utiliser $K\approx0.07\ldots$ ; $K_T=24EI/l^3$ pour la table, $12EI/l^3$ pour une lame ; une table à 2 lames $\bar N_c=2\pi^2EI/l^2$.

## À mettre sur le formulaire

- Table 2 lames : $K=\dfrac{24EI}{l^3}=\dfrac{2Ebh^3}{l^3}$ ; $x_{adm}=\dfrac{\sigma_{adm}l^2}{3Eh}$ ; $\lambda=\dfrac{3x^2}{5l}$ ; $F_{adm}=\dfrac{bh^2\sigma_{adm}}{3l}$ (par lame) ; $\bar N_c=\dfrac{2\pi^2EI}{l^2}$.
- Point d'entraînement à $l/2$ ; décalage $d$ : $T=Pd/e$, $\varphi\approx\dfrac{2Pdl}{Ebhe^2}$.
- Cols prismatiques : $\xi=\dfrac{2l_c}{l}$ ; $K=\dfrac{2Ebh_c^3}{\xi(3-3\xi+\xi^2)l^3}$ ; $f_{adm}=\dfrac{\xi(3-3\xi+\xi^2)l^2\sigma_{adm}}{3Eh_c}$ ; $\xi(3-3\xi+\xi^2)=1-(1-\xi)^3$ ; $\xi_{opt}=\dfrac{6-\sqrt{15}}{7}\approx0.3$ ; $l_{c,opt}\approx l/6.58$.
- Col circulaire ($r>5e$) : $K\approx0.07Ebe^{2.5}r^{-0.5}$ ; $f_{max}=\dfrac{3\pi\sigma_{adm}r^{0.5}l}{4Ee^{0.5}}$ ; $e\to e/2\Rightarrow f\times\sqrt2$.
- Pivot croisé symétrique : $K=\dfrac{2EI}{l}$ ; $\theta_{adm}=\dfrac{2\sigma_{adm}l}{Eh}$. Non séparé : $K=\dfrac{8EI}{L}$ ; $\theta_{adm}=\dfrac{\sigma_{adm}L}{2Eh}$.
- Généralisé ($\delta=p/L$) : $K=\dfrac{8EI}{L}(3\delta^2+3\delta+1)$ ; $\theta_{adm}=\dfrac{\sigma_{adm}L}{Eh(2+3\delta)}$ ; $PP'\approx\dfrac{(9\delta^2+9\delta+1)\theta^2L}{15\cos\alpha}$ ; asymétrique $\delta=-0.127$.
- Convertisseur 11.6 : $i=\dfrac{5L}{6x_0}$.

> [!warning] Pièges
> - **Slide p. 15** : « $r<5h_{min}$ » est inversé ; correct : $r>5h_{min}$ (livre, éq. 4.12).
> - **Slide p. 26** : « raideur multipliée par $\approx3.3$ » : la formule généralisée (p. 28) donne $5.33/2=2.67$ à $\delta=-0.127$ ; la course divisée par 3.2 est correcte ($2\times(2-0.382)=3.24$). Je n'ai pas retrouvé le 3.3 ; en cas de doute, utiliser la formule p. 28.
> - **Slide p. 4** : « patasitic » = parasitic (faute de frappe). **Slide p. 17** : le domaine de $r$ s'écrit « $0.1\,\mathrm{mm}<r<1\,\mathrm{m}$ » (reproduit tel quel).
> - Table : $K=24EI/l^3=2Ebh^3/l^3$ ; une lame : $12EI/l^3=Ebh^3/l^3$. La slide p. 6 donne les deux, ne pas les confondre.
> - $x_{adm}$ est indépendant de $b$ ; $F_{adm}$ dépend de $b$ et est **par lame** ; la table prend $2F_{adm}$.
> - $\lambda=3x^2/(5l)$ à un $x$ donné ; $\lambda_{max}$ (à $x_{adm}$) varie comme $l^3/h^2$.
> - Pivot : $\theta$ en **radians** dans $PP'\approx\ldots\theta^2L$. $\theta_{adm}=\sigma L/[Eh(2+3\delta)]$ suppose $\delta\ge-0.5$.
> - Pivot non séparé : $L$ est la longueur **totale** d'une lame ($l=L/2$ la demi-lame). Facteur 4 par rapport au séparé **de même $L$**.
> - Cols : $h$ des formules $K$, $f_{adm}$ est l'épaisseur du **col** $h_c$ (et non celle du bras).
> - Les « données » de l'Ex 11.5 et 11.6 sont reconstituées (pas d'énoncé fourni dans les solutions) : refaire le calcul avec les formules, pas avec mes valeurs.
> - Livre vs slides : le tableau récapitulatif du livre donne $\pm14^\circ$ pour le non séparé, la formule (6.5) donne $\pm7^\circ$ ($28^\circ/4$).

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 11.5 (q. 1-3) | Table à lames, $x_{adm}$, $\lambda$, $K$, $F$ | $x_{adm}=\sigma l^2/(3Eh)=6.72\,\mathrm{mm}$ ; $\lambda=0.54\,\mathrm{mm}$ ; $K=834\,\mathrm{N/m}$ ; $F=5.6\,\mathrm{N}$ | ⭐ |
| 11.5 (q. 4-6) | Précharge, ressort, plage utile | $x_{min}=2.4\,\mathrm{mm}$ ; $x_{pré}=21.92\,\mathrm{mm}$ ; $F_{pré}=10.96\,\mathrm{N}$ ; plage $6.0\,\mathrm{mm}$ | ⭐ |
| 11.5 (q. 7) | Réduire la raideur du système | réponse qualitative (4 mesures) | normale |
| 11.5 (q. 8-10) | Table à 4 cols prismatiques | $\xi=1-(2/3)^{1/3}$, $L_c=3.16\,\mathrm{mm}$ ; $K=92.6\,\mathrm{N/m}$ ; $F_{max}=9.96\,\mathrm{N}$, plage $\pm x_{adm}$ | ⭐ |
| 11.6 | Convertisseur micrométrique | $k_{eq}=1867\,\mathrm{N/m}$ ; $y'=80$, $y=40\,\mu\mathrm{m}$ ; $i=5L/(6x_0)=50$ | normale |

## Liens
[[12_Lames_Flexibles_Raideurs]], [[16_Ressorts_Oscillateurs]], [[17_Cinematique_Grubler_Hyperstatisme]], [[18_Guidages_Flexibles_Cinematique]], [[15_Flambage]], [[11_Fleche_Des_Poutres]], [[07_Torsion]], [[_MICRO-200]]
