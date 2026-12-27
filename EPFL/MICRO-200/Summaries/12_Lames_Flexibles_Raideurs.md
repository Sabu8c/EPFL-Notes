---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [8]
source: ["2026_Semaine8b_flèche2of2_aferclass.pdf", "2026_Semaine8a_flèche1of2_afterclass.pdf", "2026_Series8b_Solutions.pdf"]
tags: [guidages-flexibles, lames-flexibles, raideur, constante-de-ressort, table-a-deux-lames, pivot-flexible, charge-axiale, flambage, accelerometre, matrice-de-rigidite]
---
# 12 — Lames flexibles et raideur des guidages

> [!info] Scope
> Semaine 8b, slides p. 1-51 (numéros = **pages du PDF** ; le numéro imprimé sur la slide est parfois décalé de 1 à 2). Partie 1 (p. 1-24) : intro et raideurs d'une lame, accéléromètre. Partie 2 (p. 25-51) : table à deux lames, pivot à lames, effet d'une force axiale. Rappel de la forme matricielle de la flèche : S8a p. 49-52.
> Série 8b : 8b.1 (AFM), 8b.2 (structure en équerre), 8b.3 (guidage tige + lame), 8b.4 (récupérateur d'énergie). Pas d'examen en main sur ce chapitre.
> Prérequis : [[11_Fleche_Des_Poutres]] ($w''=M/EI$, tables de flèches, superposition), [[01_Statique_Diagrammes_Des_Forces]] (corps libres), [[05_Deformation_Axiale_Thermique_Energie]] ($EA/L$, ressorts en parallèle).
> Suite : [[18_Guidages_Flexibles_Cinematique]], [[19_Guidages_Flexibles_Dimensionnement]] (Henein, semaines 11-14) ; flambage : [[15_Flambage]].
> **Exclu** : technologie et fabrication des flexures (vidéo « Wire EDM », p. 7 : culture générale). Cols et barres de torsion : seulement cités (p. 13-14), traités par Henein. La masse de la table et le mouvement parasite sont négligés ici (p. 28), repris dans [[19_Guidages_Flexibles_Dimensionnement]].

## Intuition

> [!tip] Un guidage sans frottement : on plie du métal au lieu de faire glisser (p. 4-12)
> Une glissière ou une charnière classique a du jeu, du frottement, de l'usure et colle (« stick & slip »). Une **lame flexible** (*flexure*, *blade*) est une poutre mince taillée dans la même pièce : elle plie là où on veut, et reste très raide dans les autres directions. En contrepartie : course limitée, force de rappel, mouvement parasite. À l'échelle du µm, aucun glissement n'est possible (forces de surface) : **tous les MEMS** sont des guidages flexibles.

> [!tip] « Les » raideurs d'une lame, pas « la » raideur (p. 14)
> Une même poutre encastrée n'a pas une seule constante de ressort. Cela dépend de **ce qu'on impose** au bout (une force ou un moment) et de **ce qu'on mesure** (un déplacement $y$ ou un angle $\theta$). Quatre raideurs de flexion, plus la traction $EA/L$. Il faut toujours dire laquelle on utilise.

> [!tip] Une lame guidée est deux demi-lames en S (p. 23, 35)
> Si le bout de la lame ne peut pas tourner ($\theta_L=0$, il est collé à un bloc rigide qui translate), le moment d'encastrement vaut $FL/2$ et le moment s'annule **au milieu**. Chaque moitié se comporte comme une poutre encastrée de longueur $L/2$ : elle fléchit de $F(L/2)^3/3EI=FL^3/24EI$, donc au total $FL^3/12EI$ et $k=12EI/L^3$. C'est **4 fois** la raideur $3EI/L^3$ d'une lame au bout libre.

> [!tip] La table à deux lames : on divise tout par 2 (p. 27-36)
> Deux lames identiques portent chacune la moitié de la force et se déforment de la même façon. La table est donc deux ressorts $12EI/L^3$ **en parallèle** : $K=24EI/L^3$. Le travail est de justifier ces symétries, parce que la statique seule laisse trop d'inconnues.

> [!tip] Un pivot sans ressort de rappel : croiser les lames (p. 38-45)
> Deux lames perpendiculaires dont les axes se coupent en $O$ forment un pivot virtuel autour de $O$. Plus $O$ est loin du bout des lames ($r$ grand), plus le pivot est raide en rotation, parce que la rotation oblige les lames à se **translater** en plus de tourner. Le minimum est obtenu quand les lames se croisent à mi-longueur ($r=-L/2$) : alors elles ne font que fléchir en arc de cercle.

> [!tip] Une charge sur la table ramollit les lames (p. 46-50)
> Une force de compression $P$ sur les lames ajoute un moment $N\cdot y$ qui aide la flexion : la raideur **baisse** et s'annule au flambage ($P=P_{cr}$). En traction c'est l'inverse (corde de guitare). On peut donc obtenir un guidage à très faible force de rappel, mais « proche du flambage ».

## Définitions & formules

### Avantages et inconvénients des guidages flexibles (S8b, p. 4-12)
- Conventionnel (glissière, charnière) : jeu, frottement, usure ; mais longue course, pas de force de rappel.
- Flexure :

| Avantages | Inconvénients |
|---|---|
| pas de frottement (pas de « stick & slip »), pas d'usure, pas de grippage, pas de lubrification | courses limitées |
| grandes rigidités transverses (donc précision) | force de rappel (peut aussi être un avantage) |
| pas de jeu | **mouvement parasite** |
| pièces monolithiques (pas d'assemblage) | modèles géométriques complexes |
| | lourd, fatigue (fiabilité), usinage difficile ou complexe |

- Exemples de la slide : pivot métallique sans charnière (Henein, ESA 2003) : $\pm10^\circ$, décalage de l'axe virtuel $\le1\ \mu$m, lames de 15 mm $\times$ 0.35 mm (p. 6) ; silicium : MEMS, translation à très grande rigidité en $x$ et faible $k$ en $y$ (p. 9), pivot « papillon » du micromoteur pas à pas EPFL-IMT (p. 10, actionnement électrostatique $F=\mathrm dE/\mathrm dx$) ; plastique : pince/ciseaux monolithiques (p. 11) ; vidéo Twente : la raideur du support diminue avec la flèche, moins vite pour des lames en parallèle que pour une seule (p. 5) ; ailes imprimées Disney (p. 25), pivot de l'oscillateur de montre Zenith (p. 40), pivot à 4 poutres (p. 37), pivot MEMS (p. 39). Une ligne chacune suffit : ce sont des photos.
- Livre de référence : S. Henein, *Conception des guidages flexibles* (PPUR).

### Les trois éléments flexibles élémentaires (S8b, p. 13-14)

| Élément | Ddl | Paramètres |
|---|---|---|
| **Col** (amincissement local) | 3 (2 rotations, 1 translation) | $b,e,r$ |
| **Barre de torsion** | 1 (rotation) | $l,b,h,e$ |
| **Lame** (*blade*) | 3 (2 rotations, 1 translation) | $l,b,h$ |

Cette semaine : **seulement les lames** (cols et torsion : Henein, semaines 11-14).

### Les constantes de ressort d'une poutre encastrée-libre (S8b, p. 15-18)
On encastre la poutre en $x=0$ et on agit au bout $x=L$. Une raideur est toujours « grandeur imposée / grandeur mesurée ».

| Raideur | Impose | Mesure | Valeur | Unité |
|---|---|---|---|---|
| $k_{traction}=F/x$ | force axiale $F$ | allongement $x$ | $\dfrac{EA}{L}$ | N/m |
| $k_{cis,y}=F/y$ | force transverse $F$ | flèche $y=w(L)$ | $\dfrac{3EI}{L^3}$ | N/m |
| $k_{cis,\theta}=F/\theta$ | force transverse $F$ | angle $\theta$ | $\dfrac{2EI}{L^2}$ | N/rad |
| $k_{flex,y}=M/y$ | moment $M$ | flèche $y$ | $\dfrac{2EI}{L^2}$ | N |
| $k_{flex,\theta}=M/\theta$ | moment $M$ | angle $\theta$ | $\dfrac{EI}{L}$ | N m/rad |
| $k_{tor}=M/\theta$ | couple de torsion | angle | grisé sur la slide, voir [[07_Torsion]] ($GI_p/L$) | N m/rad |

Dérivation (p. 16) : force $F$ en $x=L$. $w(x)=\dfrac{F}{6EI}(x^3-3Lx^2)$, $w'(x)=\dfrac{F}{EI}\left(\dfrac{x^2}{2}-Lx\right)$. En $x=L$ (la slide dessine $F$ vers le bas, d'où les signes $-$) : $\lvert w(L)\rvert=\dfrac{FL^3}{3EI}$, $\lvert\theta\rvert=\dfrac{FL^2}{2EI}$, d'où $k_{cis,y}=3EI/L^3$ et $k_{cis,\theta}=2EI/L^2$.
Moment $M_0$ en $x=L$ (Gere & Goodno, p. 17-18) : $w(L)=\dfrac{M_0L^2}{2EI}$, $\theta=\dfrac{M_0L}{EI}$, d'où $k_{flex,y}=2EI/L^2$ et $k_{flex,\theta}=EI/L$.

- Traction : $\sigma=E\varepsilon=Ex/L$ et $\sigma=F/A$, donc $F=EA\,x/L$ (note manuscrite p. 15).
- Réciprocité : $k_{cis,\theta}=k_{flex,y}=2EI/L^2$ (la même valeur numérique par symétrie de la matrice de souplesse ci-dessous).
- **Condition de validité** : un seul chargement à la fois, l'autre grandeur du bout est **libre** (pas de moment quand on met une force, et inversement). Si le bout est contraint (ex. $\theta_L=0$) il faut la matrice de rigidité (ci-dessous).

> [!tip] Pourquoi 3, 2, 2, 1 ?
> Ce sont les inverses des coefficients de la matrice de souplesse : $3=1/(1/3)$, $2=1/(1/2)$, $2=1/(1/2)$, $1=1/1$. Voir le paragraphe suivant.

### Forme matricielle de la flèche au bout (S8a, p. 49-52)
Poutre encastrée en $x=0$, longueur $L$, **force $F_L$** (vers le haut) et **moment $M_L$** (antihoraire) au bout. $M(x)=M_L+F_L(L-x)$ ; on intègre deux fois avec $w(0)=w'(0)=0$ :
$$\theta_L=\frac{M_LL}{EI}+\frac{F_LL^2}{2EI},\qquad w_L=\frac{M_LL^2}{2EI}+\frac{F_LL^3}{3EI}$$
Variables sans dimension : $\widetilde w_L=\dfrac{w_L}{L}$, $\widetilde F_L=\dfrac{F_LL^2}{EI}$, $\widetilde M_L=\dfrac{M_LL}{EI}$.
$$\boxed{\begin{bmatrix}\widetilde w_L\\\theta_L\end{bmatrix}=\begin{bmatrix}\tfrac13&\tfrac12\\\tfrac12&1\end{bmatrix}\begin{bmatrix}\widetilde F_L\\\widetilde M_L\end{bmatrix}}\ \text{(souplesse)}\qquad\boxed{\begin{bmatrix}\widetilde F_L\\\widetilde M_L\end{bmatrix}=\begin{bmatrix}12&-6\\-6&4\end{bmatrix}\begin{bmatrix}\widetilde w_L\\\theta_L\end{bmatrix}}\ \text{(rigidité)}$$
Dimensionnellement :
$$F_L=\frac{12EI}{L^3}w_L-\frac{6EI}{L^2}\theta_L,\qquad M_L=-\frac{6EI}{L^2}w_L+\frac{4EI}{L}\theta_L$$
- La matrice de rigidité est l'inverse de celle de souplesse : $\det=\tfrac13-\tfrac14=\tfrac1{12}$, inverse $=12\begin{bmatrix}1&-\tfrac12\\-\tfrac12&\tfrac13\end{bmatrix}$.
- Les tables de flèches de Gere & Goodno donnent la même chose, **10 fois plus vite** si on fait attention aux conventions de signe (p. 51) ; la forme matricielle montre la superposition (p. 52).
- Cas particuliers : $M_L=0$ donne $F_L=3EIw_L/L^3$ ; $\theta_L=0$ donne $F_L=12EIw_L/L^3$ ; $w_L=0$ donne $M_L=4EI\theta_L/L$.

### Lame guidée : pourquoi $12EI/L^3$ (S8b, p. 23, 35 ; calcul vérifié)
**Hypothèse** : le bout est lié à un bloc rigide qui translate sans tourner, donc $\theta_L=0$.
1. $\theta_L=\dfrac{F_LL^2}{2EI}+\dfrac{M_LL}{EI}=0\Rightarrow\boxed{M_L=-\dfrac{F_LL}{2}}$ (p. 34 : $\tfrac12V_1L=-M_1$).
2. $M(x)=M_L+F_L(L-x)=\dfrac{F_L}{2}(L-2x)$ : **linéaire, nul à $x=L/2$**, égal à $\pm F_LL/2$ aux deux bouts.
3. Flèche : $w(x)=w_L\dfrac{x^2(3L-2x)}{L^3}$ (courbe en S, pente maximale en $L/2$ : $\theta_{max}=\tfrac{3w_L}{2L}$).
4. $w_L=\dfrac{F_LL^3}{3EI}+\dfrac{M_LL^2}{2EI}=\dfrac{F_LL^3}{EI}\left(\dfrac13-\dfrac14\right)=\dfrac{F_LL^3}{12EI}$.
$$\boxed{k_{lame\ guidée}=\frac{F_L}{w_L}=\frac{12EI}{L^3}}$$
Contrôle par les demi-lames : chaque moitié (longueur $L/2$, moment nul à son bout libre) fléchit de $\dfrac{F(L/2)^3}{3EI}=\dfrac{FL^3}{24EI}$ ; deux moitiés : $\dfrac{FL^3}{12EI}$. ✓.
Sans le moment (erreur classique) on trouverait $3EI/L^3$ ; avec le mauvais signe de $M_L$ on trouverait $24EI/(7L^3)$.
- Rectangle ($b$ largeur, $h$ épaisseur, $I=bh^3/12$) : $k_{guidée}=Ebh^3/L^3$.
- Énergie : $U=\tfrac12F_Lw_L=\dfrac{F_L^2L^3}{24EI}$ (égal à l'intégrale de $M^2/2EI$).
- (Complément) Contrainte max en flexion pure aux bouts : $\sigma_{max}=\dfrac{M_{max}h/2}{I}=\dfrac{3Ehw_L}{L^2}$ (important au dimensionnement, [[19_Guidages_Flexibles_Dimensionnement]]).
- (Complément) Rapport traction/flexion : $\dfrac{EA/L}{12EI/L^3}=\dfrac{L^2}{h^2}$ pour un rectangle : une lame est $(L/h)^2$ fois plus raide en traction qu'en flexion (ex. $L/h=50\Rightarrow2500$). C'est la raison d'être du guidage : très raide dans le plan de la lame, souple dans la direction voulue. Même logique pour la direction transverse $b$ : rapport $b^2/h^2$ (lame de largeur $b$ pliée dans l'autre sens).

### Exemple : guidage en parallélogramme et accéléromètre simplifié (S8b, p. 19-24)
Deux poutres identiques $(L,E,I)$ doublement encastrées (au support et au bloc), bloc indéformable de masse $m$ ; le bloc ne translate qu'en $y$, **sans rotation** (petit mouvement parasite en $x$ négligé). Utilisé dans les accéléromètres et gyroscopes MEMS (p. 19). Accélération $a$ selon $y$ : trouver le déplacement $d$ et la sensibilité $d/a$.

Les slides résolvent d'abord par la matrice de rigidité (p. 21-23) puis comparent avec la table (p. 24, « méthode plus complète » de la p. 26) :
1. Force d'inertie $F=ma$, partagée entre les 2 lames par symétrie : $F_L=ma/2$ sur chacune (coupe à droite des lames : $V=\tfrac{ma}2\vec e_y$, moment $M_L$ **inconnu**, p. 22).
2. Bloc sans rotation : $\theta_L=0$, $w_L=d$.
3. $F_L=\dfrac{12EI}{L^3}w_L-\dfrac{6EI}{L^2}\theta_L$ devient $\dfrac{ma}{2}=\dfrac{12EI}{L^3}d$ :
$$\boxed{d=\frac{L^3m}{24EI}\,a},\qquad\boxed{\frac da=\frac{L^3m}{24EI}=\frac1{\omega_0^2}}\ \text{(sensibilité constante)},\qquad k_{lame}=\frac{F_L}{d}=\frac{12EI}{L^3},\quad k_{système}=2k_{lame}=\frac{24EI}{L^3}$$
Réponse à la question de la slide (« une lame ou deux ? ») : les **deux** pour $k_{système}$. (La pulsation propre est $\omega_0^2=k_{système}/m$, ce qui explique que $d/a=1/\omega_0^2$.)

Application numérique de la slide (p. 24) : $L=100\ \mu$m, $m=20\ \mu$g, $E=160$ GPa, $a=1\ \mathrm{m/s^2}$, section 2 µm $\times$ 10 µm (épaisseur $h=2\ \mu$m dans le sens de flexion, $b=10\ \mu$m) :
$I=bh^3/12=6.67\cdot10^{-24}\ \mathrm m^4$, $k=24EI/L^3=25.6$ N/m, $d/a=7.81\cdot10^{-10}\ \mathrm s^2$, $d=0.78$ nm, $f_0=\tfrac1{2\pi}\sqrt{k/m}=5.69$ kHz. Comparaison avec l'Analog Devices ADXL50 : $\mathrm dx/\mathrm da=0.43$ nm/g $=4.4\cdot10^{-11}\ \mathrm s^2$ ; cet accéléromètre est $\approx18$ fois plus sensible que l'ADXL50.

> [!warning] Arrondis de la slide p. 24
> La slide écrit « $d=0.75$ nm, $d/a=7.5\cdot10^{-10}\ \mathrm s^2$, $k=26$ N/m » ; la formule donne $0.78$ nm, $7.81\cdot10^{-10}$ et $25.6$ N/m (et $20\ \mu\mathrm g/26=7.7\cdot10^{-10}$ : même $7.5$ n'est pas cohérent). Écart $<5\%$, c'est de l'arrondi. Elle donne aussi $\mathrm dx/\mathrm da=4\cdot10^{-11}$ pour l'ADXL50 (exact : $4.4\cdot10^{-11}$).

### Table à deux lames : méthode générale (S8b, p. 27-29)
Table (*parallel spring stage*) : deux lames verticales de longueur $L$, largeur $b$ (profondeur), épaisseur $h$, écartées de $e$, encastrées dans le support et dans la base mobile ; force $F$ à la hauteur $a$ (mesurée depuis la base des lames), déplacement $X$, mouvement parasite $\lambda$ (négligé ici). Objectif : $K=F/X$.

> [!abstract] Les 9 étapes de la slide p. 29
> 1. Définir force d'entrée $F$ et déplacement de sortie $X$.
> 2. Diagramme des forces.
> 3. Isoler les éléments flexibles et identifier leurs déformations $x_i$.
> 4. Calculer $X=X(x_i)$.
> 5. Identifier toutes les forces et moments externes sur les éléments flexibles.
> 6. Les déterminer en fonction de $F$ (**attention : il faudra souvent des hypothèses supplémentaires**).
> 7. Calculer les déformations $x_i$ des éléments flexibles.
> 8. Déterminer $X$.
> 9. $K=F/X$.

### Table à deux lames : diagrammes de corps libre et hypothèses (S8b, p. 30-34)
Attention aux axes : poutres verticales, $y$ positif vers la droite, $x$ vers le haut (p. 30).

**Étape 5 : les inconnues.** Sur chaque lame, au pied (indice $b$, base fixe) et en tête (indice $a$, base mobile) : une force transverse $F$, une force axiale $T$, un moment $M$.
- Système entier (p. 30) : 7 inconnues ($X$, 4 forces, 2 moments) mais 3 équations seulement.
- Divisé en 3 sous-systèmes (base mobile + lame 1 + lame 2, p. 31) : **13 inconnues** (7 + 6) mais $3\times3=9$ équations.

**Statique de la base mobile (p. 32).** Avec $F_1,F_2$ (transverses), $T_1,T_2$ (axiales), $M_{1a},M_{2a}$ (moments en tête) :
- $\sum F_x=0$ : $T_1=-T_2$. **Une lame est en traction, l'autre en compression** (annotation de la slide).
- $\sum F_y=0$ : $F=F_1+F_2$.
- Moments en $P_1$ : $0=-M_{1a}-M_{2a}-T_2e+aF$.

**Statique d'une lame** (p. 34) : $M_{1a}+M_{1b}-F_1L=0$ (les forces transverses en haut et en bas forment un couple $F_1L$).

**Deux hypothèses (p. 33) qui ferment le système :**
1. Chaque lame se déforme de **manière identique à ses deux extrémités** : $M_{1a}=M_{1b}=M_1$, $M_{2a}=M_{2b}=M_2$ (forme en S, la pente est nulle aux deux bouts).
2. Les deux lames se déforment de **façon identique** : $F_1=F_2$, $M_1=M_2$.

Conséquences :
$$F_1=F_2=\frac F2,\qquad 2M_1=F_1L\Rightarrow\boxed{M_1=M_2=\frac{FL}{4}}\ \text{(fonction de }F)$$
Équilibre de la base mobile en $P_1$ avec $M_1=M_2=FL/4$ : $2M=aF-eT_2$, donc
$$\boxed{T_1=-T_2=\frac Fe\left(\frac L2-a\right)}$$
**Simplification du cours (p. 34)** : on se limite au cas **sans traction dans les lames** : on impose $a=L/2$ pour que $T_1=T_2=0$. Alors $X$ ne dépend que de la flexion.

> [!tip] Pourquoi ce choix de $a$ ?
> Si $a=L/2$, la force passe à mi-hauteur des lames : elle ne crée pas de couple sur la base, donc les lames ne sont pas sollicitées en traction-compression.

(Complément, calculé avec une rigidité axiale $EA$ et $A=bh$) si $a\ne L/2$, la base mobile tourne de $\varphi=\dfrac{FL(2a-L)}{E(Ae^2+4I)}$ (rotation parasite $\sim\dfrac{FL(2a-L)}{EAe^2}$) et l'erreur relative sur $X$ est de l'ordre de $\dfrac{h^2}{e^2}\dfrac{L-2a}{L}$ : négligeable si $h\ll e$. Pour $a=L/2$ : $\varphi=0$ et $X=FL^3/24EI$ exactement.

### Table à deux lames : calcul de $K$, trois façons (S8b, p. 35-36)
Chaque lame est une poutre encastrée-libre en bas (axe $x$ vers le haut), en haut : force $F_1=F/2$ et moment $M_1=FL/4$ (sens opposé à celui qui fait fléchir dans le sens de $F$). On cherche $X=y_1(L)=y_2(L)$.

**Option 1 : formules de la matrice de souplesse, S8a p. 51** (p. 35).
$$X=w_L=\frac{F_1L^3}{3EI}-\frac{M_1L^2}{2EI}=\frac{FL^3}{EI}\left(\frac16-\frac18\right)=\frac{FL^3}{24EI}\quad\Rightarrow\quad\boxed{K=\frac FX=\frac{24EI}{L^3}}$$
Le signe $-$ vient du moment, qui s'oppose à la flèche donnée par la force ; sans lui on aurait $6EI/L^3$.

**Option 2 : utiliser les raideurs $k$ du tableau p. 15** (p. 36).
$$X=\frac{F_1}{k_{cis,y}}-\frac{M_1}{k_{flex,y}}\quad\Rightarrow\quad K=\left[\frac1{2k_{cis,y}}-\frac{L}{4k_{flex,y}}\right]^{-1}=\left[\frac{L^3}{2\cdot3EI}-\frac{L\cdot L^2}{4\cdot2EI}\right]^{-1}=\frac{24EI}{L^3}$$
(Ici $F_1/k_{cis,y}$ est la flèche due à la force, $M_1/k_{flex,y}$ celle due au moment : attention au signe de chaque terme.)

**Option 3 : raccourci des raideurs guidées** (cours p. 23-24, série 8b.3 p. 15). Le bloc ne tourne pas : chaque lame est une lame **guidée**, $k=12EI/L^3$. Deux lames en parallèle :
$$K=2\cdot\frac{12EI}{L^3}=\frac{24EI}{L^3}$$
(Rappel de la slide : $K_{système}=8\times$ la rigidité d'une simple poutre encastrée $3EI/L^3$.)

> [!tip] Laquelle choisir ?
> **Option 3 est de loin la plus rapide** (une ligne) : il suffit de justifier que le bloc ne tourne pas (le moment $M_1$ existe mais n'est pas à calculer) et de savoir que la lame guidée vaut $12EI/L^3$. L'option 1 (matrice) et l'option 2 (tableau) donnent le même résultat mais demandent $M_1$ et les signes. La quatrième voie, intégrer $M(x)$ puis $w(x)$ avec les conditions aux limites (méthode de la série 8b.1/8b.2), est la plus lente. Pour **toute** autre géométrie de bloc (ex. une tige en plus d'une lame), l'approche à privilégier est celle de la série 8b.3 (compatibilité $w_1=w_2$).

### Exemple : le pivot à lames (S8b, p. 38-45)
**Hypothèses (p. 38)** : le bloc rigide ne pivote qu'autour du point $O$ (intersection des axes neutres des lames) ; **$O$ ne se déplace pas** selon $x$ ni $y$ ; petit angle $\theta$. Deux lames identiques $(L,E,I)$, encastrées dans le sol, perpendiculaires, entrant dans un bloc ; $r$ = distance de la face du bloc à $O$ (moitié du bloc si $O$ est au centre ; $r<0$ si les lames se croisent). On impose un moment $M_0$ et on cherche $\theta$, donc la raideur en rotation $K_\theta=M_0/\theta$ (on veut un pivot **sans force de rappel**, donc $K_\theta$ minimale, tout en gardant les autres raideurs maximales).

**Étape 1 : cinématique d'une lame (p. 43).** Bout de la lame (côté bloc) : $\theta_L=\theta$ (le bloc tourne). Le bout se déplace perpendiculairement à la lame de $w_L\approx-r\sin\theta\approx-r\theta$ (**petit angle** $\theta$). Matrice de rigidité (S8a) :
$$F_L=\frac{12EI}{L^3}(-r\theta)-\frac{6EI}{L^2}\theta=-\frac{6EI}{L^2}\left(1+\frac{2r}{L}\right)\theta,\qquad M_L=\frac{6EI}{L^2}r\theta+\frac{4EI}{L}\theta=\frac{2EI}{L}\left(3\frac rL+2\right)\theta$$
**Étape 2 : équilibre du bloc (p. 44).** Les deux lames exercent chacune $F_L$ à distance $r$ de $O$ (bras de levier) et $M_L$ :
$$M_0=-2F_Lr+2M_L=\frac{12EI}{L^2}r\left(1+\frac{2r}{L}\right)\theta+\frac{4EI}{L}\left(3\frac rL+2\right)\theta$$
En posant $\rho=r/L$ : $12\rho(1+2\rho)+4(3\rho+2)=24\rho^2+24\rho+8$, d'où
$$\boxed{K_\theta=\frac{M_0}{\theta}=\frac{8EI}{L}\left[3\left(\frac rL\right)^2+3\,\frac rL+1\right]}$$
$K_\theta$ [N m/rad] dépend de $E,I,L$ **et de $r$**. Contrôle par l'énergie : $2U/\theta^2=2\times\left(12\rho^2+12\rho+4\right)\dfrac{EI}{L}$ (une lame $\to12\rho^2+12\rho+4$) : identique.

**Minimum (p. 45).** $\dfrac{\mathrm dK_\theta}{\mathrm d\rho}=0\Rightarrow6\rho+3=0\Rightarrow\rho=-\tfrac12$ (le discriminant $9-12<0$ : $K_\theta$ ne s'annule jamais) :
$$\boxed{r=-\frac L2:\quad K_{\theta,min}=\frac{2EI}{L}}$$

| $r/L$ | $-1$ | $-\tfrac12$ | $0$ | $\tfrac12$ | $1$ |
|---|---|---|---|---|---|
| $K_\theta\,L/EI$ | 8 | **2** | 8 | 26 | 56 |

(la courbe est une parabole **symétrique** autour de $r=-L/2$.)

- **$r=0$** : les axes des lames se croisent à l'extrémité des lames ; $K_\theta=8EI/L$ ; $F_L=-6EI\theta/L^2$, $M_L=4EI\theta/L$ ; le moment s'annule à $x=L/3$.
- **$r=-L/2$** : les lames se croisent **à leur milieu** (pivot à lames croisées, p. 45). Alors $F_L=0$ et $M(x)=EI\theta/L$ est **constant** : la lame est en flexion pure, un arc de cercle, sans effort tranchant. C'est le pivot idéal : $O$ reste immobile sans qu'il faille appliquer une force, et la raideur est **4 fois plus faible** qu'en $r=0$.
- Quand $r$ croît, la rotation force le bout de la lame à se translater de $r\theta$, ce qui coûte de l'énergie ($F_L\ne0$).
- (Complément) Moments aux deux bouts : $M(0)=-\dfrac{2EI\theta}{L}(3\rho+1)$ (encastrement), $M(L)=\dfrac{2EI\theta}{L}(3\rho+2)$ (côté bloc), d'où $\sigma=\dfrac{M\,h/2}{I}$, par exemple $\sigma_{bloc}=\dfrac{Eh\theta(3\rho+2)}{L}$. Pour $\rho=-\tfrac12$ les deux valent $EI\theta/L$ : contrainte minimale pour un angle donné.

> [!warning] Slide p. 43 : exposants faux dans la matrice
> La slide écrit $M_L=\dfrac{-6EI}{L^3}w_L+\dfrac{4EI}{L^2}\theta_L$. Les puissances de $L$ sont fausses (dimension) : la bonne ligne est $M_L=-\dfrac{6EI}{L^2}w_L+\dfrac{4EI}{L}\theta_L$ (voir S8a p. 51-52 et le résultat de la p. 43, qui est correct).

### Effet d'une force axiale $P$ sur la table (S8b, p. 46-50)
Question : que vaut $K$ si on pose un poids $P$ sur la table ? Avant, $a=L/2$ évitait toute traction ; maintenant les lames sont chargées axialement et **$K$ dépend de $P$**. On garde la symétrie : même déformation dans les deux lames.

**Mise en équation (p. 47-49).** Chaque lame porte $N=P/2$ (compression). Lame encastrée en $x=0$, bout libre ($x=L$) avec $F_1,M$, déplacement $X$ ($y(L)=X$, $y'(L)=0$). On coupe à la cote $x$ ; le morceau du haut (de $x$ à $L$) donne le moment interne
$$M_1(x)=M-N\left[X-y(x)\right]-F_1(L-x)$$
(le terme $N\,[X-y]$ est le bras de levier de la force axiale : **c'est lui qui rend le problème non linéaire**, il couple $y$ et $M$). Avec $k^2=N/EI=P/2EI$, l'équation de la flèche est
$$\boxed{y''(x)+k^2y(x)=-\frac{F_1x}{EI}+\frac{F_1L+NX-M}{EI}}$$
Conditions aux limites : $y(0)=0$, $y'(0)=0$ (encastrement), $y'(L)=0$ (bloc sans rotation).

> [!warning] Signe de la slide p. 49
> La slide écrit $y''(x)=\dfrac{M_1(x)}{EI}$ juste avant l'équation encadrée. Avec $M_1(x)$ tel que défini, c'est $y''=-\dfrac{M_1}{EI}$ (convention de signe de la figure) qui redonne l'équation encadrée, vérifiée. Utiliser l'équation encadrée.

**Solution** (vérifiée) : $y=A\cos kx+B\sin kx-\dfrac{F_1x}{N}+\dfrac{F_1L+NX-M}{N}$.
- $y'(0)=0\Rightarrow B=\dfrac{F_1}{Nk}$ ; $y'(L)=0\Rightarrow A=-\dfrac{F_1}{Nk}\tan\dfrac{kL}2$.
- $y(0)=0\Rightarrow M=\dfrac{F_1}{k}\tan\dfrac{kL}2$ (pour $P\to0$ : $M\to F_1L/2$ ✓).
- $X=y(L)=\dfrac{F_1}{N}\left(\dfrac2k\tan\dfrac{kL}2-L\right)$.
Raideur du **système** ($F=2F_1$, $N=P/2$) :
$$\boxed{K=\frac FX=\frac{P}{\dfrac2k\tan\dfrac{kL}{2}-L}},\qquad k=\sqrt{\frac{P}{2EI}}$$

> [!warning] Slide p. 50 : numérateur $P/2$
> La slide écrit $K=\dfrac{P/2}{\frac2k\tan\frac{kL}2-L}$. Avec $P/2$ on obtient $F_1/X$, c'est-à-dire la raideur **d'une** lame ($12EI/L^3$ pour $P\to0$). Pour la table, avec $K=F/X$ et $K_{P=0}=24EI/L^3$ (rappelé p. 46), le numérateur est $P$. Le graphe normalisé $Z=K/K_0$ est le même dans les deux cas.

**Forme réduite.** Avec $\vartheta=kL/2$, $u=P/P_{cr}$ ($\vartheta=\tfrac\pi2\sqrt u$) :
$$Z=\frac K{K_0}=\frac{\vartheta^3}{3(\tan\vartheta-\vartheta)},\qquad K_0=K_{P=0}=\frac{24EI}{L^3}$$
(Complément, simple à vérifier : $\vartheta\to0$ donne $Z\to1$ ; $\vartheta\to\pi/2$ donne $Z\to0$.)

**Charge critique (p. 50).** $K=0$ quand le dénominateur de $K$ devient infini, c'est-à-dire $\tan\dfrac{kL}2=\infty$, $\dfrac{kL}2=\dfrac\pi2$, $k=\dfrac\pi L$ :
$$\boxed{P_{cr}=\frac{2\pi^2EI}{L^2}}$$
C'est le flambage d'Euler de chaque lame **encastrée-guidée** ($L_{eff}=L$, charge $P/2$ par lame : $P/2=\pi^2EI/L^2$), voir [[15_Flambage]]. À $K=0$ la table n'a plus de rappel : flambage. Proche de $P_{cr}$ on a une très faible force de rappel, mais on « travaille proche du flambage » (p. 50).

**Petite charge.** Développement de $Z$ :
$$K\simeq\frac{24EI}{L^3}-\frac{6P}{5L}\ \ (\text{pente exacte}),\qquad\boxed{K\simeq K_0\left(1-\frac P{P_{cr}}\right)}\ \text{(droite du graphe p. 50)}$$
La droite $Z=1-u$ s'écarte de la vraie courbe de moins de $0.0035$ sur tout $0\le u\le1$ ($Z(0.5)=0.5035$, $Z(0.9)=0.1013$). La pente exacte à l'origine est $-\pi^2/10=-0.987$ (la droite $1-u$ est celle qui vaut 0 en $P_{cr}$). Le développement au 1er ordre seul donne $K=0$ en $P=20EI/L^2$ au lieu de $19.74\,EI/L^2$ ($+1.3\%$).
- **Compression** ($P>0$, charge sur la table) : $K$ **diminue**, $Z=1-u$.
- **Traction** ($P<0$, on tire sur les lames) : $K$ **augmente**, $Z\simeq1+\lvert u\rvert$ ($\tan\to\tanh$ ; erreur de la droite 0.6 % à $\lvert u\rvert=0.5$, 3 % à 3). Même effet que la tension d'une corde de guitare.
- Au-delà de $P_{cr}$ la formule redevient négative : table instable (inutilisable).

### Mouvement parasite $\lambda$ (S8b, p. 4, 12, 27-28 ; Complément pour l'ordre de grandeur)
Une lame ne change pas de longueur : quand la tête se déplace de $X$, elle descend de $\lambda$ (p. 28 : « nous allons négliger le déplacement parasite $\lambda$ »). Pour la lame guidée : $\lambda=\dfrac12\displaystyle\int_0^Ly'^2\,\mathrm dx=\dfrac{3X^2}{5L}$ (quadratique : pour $X=L/10$, $\lambda=0.006\,L$). Les deux lames de la table ont le même $\lambda$, donc le bloc descend sans tourner. Chiffrage et compensation du mouvement parasite : [[19_Guidages_Flexibles_Dimensionnement]] ; cinématique (centre de rotation, ddl) : [[18_Guidages_Flexibles_Cinematique]].

## Méthodes

> [!abstract] 1. Choisir la bonne raideur d'une lame (série 8b.1 b, cours p. 15)
> 1. Que **impose-t-on** au bout (force ou moment) ? Que **mesure-t-on** ($y$ ou $\theta$) ?
> 2. Lire la ligne du tableau : $3EI/L^3$, $2EI/L^2$, $2EI/L^2$, $EI/L$, $EA/L$.
> 3. Si le bout est **contraint** (bloc qui ne tourne pas, $\theta_L=0$) : matrice de rigidité, d'où $12EI/L^3$.
> 4. Vérifier l'unité : N/m, N/rad, N, N m/rad.

> [!abstract] 2. Raideur d'un guidage à lames (série 8b.3, cours p. 29)
> 1. $F$ et $X$ ; diagramme des forces du système entier.
> 2. Séparer en sous-systèmes (bloc + chaque élément) ; $\sum F=0,\ \sum M=0$.
> 3. Compter inconnues et équations ; ajouter les **hypothèses de symétrie** nécessaires (moments égaux aux deux bouts, éléments identiques).
> 4. **Compatibilité** : le bloc est indéformable, donc les déplacements en tête de tous les éléments sont égaux ($X=w_1=w_2$), et son angle est connu (souvent 0).
> 5. Chaque élément : formule de flèche ou raideur. Éléments en **parallèle** : les forces s'additionnent ($F=\sum F_i$), la raideur aussi. En série : les déplacements s'additionnent.
> 6. $K=F/X$. Contrôles : $A\to0$ ou $I\to0$ doit redonner le cas limite.

> [!abstract] 3. Table à deux lames (cours p. 30-36)
> $F_1=F_2=F/2$, $M_1=M_2=FL/4$, $T_1=-T_2=F(L/2-a)/e$ ; force appliquée à $a=L/2$ pour supprimer $T$ ; $K=24EI/L^3$ (ou $2\times12EI/L^3$).

> [!abstract] 4. Pivot à lames (cours p. 41-45)
> Blocage de $O$ ($w_L=-r\theta$, $\theta_L=\theta$) $\to$ $F_L,M_L$ par la matrice de rigidité $\to$ équilibre du bloc $M_0=2M_L-2rF_L$ $\to$ $K_\theta=\frac{8EI}L(3\rho^2+3\rho+1)$. Minimum en $\rho=-\tfrac12$.

> [!abstract] 5. Force axiale sur les lames (cours p. 46-50)
> Garder la symétrie, $N=P/2$ ; équation différentielle $y''+k^2y=\dots$ ; $K=P/\left(\frac2k\tan\frac{kL}2-L\right)$ ; $P_{cr}=2\pi^2EI/L^2$ ; si $P\ll P_{cr}$ : $K\simeq K_0(1-P/P_{cr})$.

> [!abstract] 6. Poutre à deux tronçons, matériaux différents (série 8b.4)
> Moments $M_1(x),M_2(x)$ (avec réactions $R_1=q_2l_2$, $M_1(l_1)=-q_2l_2^2/2$ du tronçon 2 sur le 1) ; $w''=M/EI$ par tronçon ; 4 conditions : $w_1(0)=w_1'(0)=0$ et continuité de $w$, $w'$ en $B$ ; **ou** superposition de formulaires (force, moment, charge répartie) **en ajoutant** à $w_2$ la flèche $w_1(l_1)$ et la rotation $(x-l_1)w_1'(l_1)$.

> [!abstract] 7. Structure en équerre (série 8b.2)
> Découper en poutres, transmettre force **et moment** à la coupe ; flèche = rotation de la 1re poutre $\times$ bras de levier + flèche propre de la 2e.

## Exemples

> [!example] Série 8b.1 — Microscope à force atomique (AFM)
> **Donnée** : poutre encastrée de longueur $a=500\ \mu$m, hauteur de la pointe $b=80\ \mu$m, épaisseur $e=10\ \mu$m, largeur $l=14\ \mu$m, $E=150$ GPa. Zone A (surface plate) : pointe verticale poussée de $\delta=30\ \mu$m. Zone B (pente 30°) : réaction normale $R=1$ mN.
> $I=\dfrac{le^3}{12}=1.167\cdot10^{-21}\ \mathrm m^4$ (pyramide négligée), $EI=1.75\cdot10^{-10}\ \mathrm{N\,m^2}$.
> **a)** $M(x)=F(a-x)$, maximal en $x=0$ (encastrement) : $M(0)=Fa$. Avec $w(a)=\delta=\dfrac{Fa^3}{3EI}$ : $F=\dfrac{3EI\delta}{a^3}$ et
> $$M(0)=\frac{3EI\delta}{a^2}=6.3\cdot10^{-8}\ \mathrm{N\,m}=63\ \mathrm{nN\,m}\quad(F=126\ \mu\mathrm N)$$
> **b)** $F=k_{eff}\,\delta$ donne $k_{eff}=\dfrac{3EI}{a^3}=4.2\ \mathrm{N/m}$ (constante de ressort $k_{cis,y}$).
> **c)** Zone B : la réaction $R$ est perpendiculaire à la pente, à 30° de la verticale, soit 60° de l'horizontale : $\vec R=R(-\cos60,\ \sin60)$. $\sum F=0$ :
> $O_x=R\cos60=0.5$ mN, $O_y=-R\sin60=-0.866$ mN.
> $\sum M_z=0$ en O (bras $(a,\,-b-e/2)$) : $M_O=-aR\sin60+\left(b+\tfrac e2\right)R\cos60=-0.39\ \mu\mathrm{N\,m}$ (avec $b$ seul : $-0.393$) : **sens opposé** à celui dessiné.
> **d)** À $x$ : $M(x)=R\sin60\,(a-x)-Rb\cos60$ ; $w'(a)=\dfrac1{EI}\left(\tfrac12a^2R\sin60-abR\cos60\right)=0.504$ rad $=29^\circ$ (avec $w'(0)=0$).
> Alternative (S8a p. 51) : force $F_L=R\sin60$ **et moment** $M_L$ car la force est au bout de la pyramide, pas au bout de la poutre.
>
> > [!warning] Série 8b.1 p. 6
> > Le texte écrit « $M_L=R\,b\cos(60)$ » alors que la formule suivante (et le résultat 0.504 rad) utilise le moment de **signe opposé** ($-abR\cos60$). Avec $M_L=+Rb\cos60$ on obtiendrait 0.733 rad : faux. Aussi : 0.504 rad n'est pas un petit angle ; $\tan\theta=0.504$ donnerait $26.8^\circ$ ; la solution identifie $w'(a)$ et $\theta$ (petits angles).
> (Complément) pente au bout en zone A : $\theta=\tfrac{3\delta}{2a}=0.09$ rad ; contrainte max en A : $\sigma=M(0)\tfrac e2/I=270$ MPa.

> [!example] Série 8b.2 — Équerre AC + CD
> **Donnée** : poutre AC (longueur $2L$, encastrée en A, ne fléchit que selon $x$), poutre CD (longueur $L$, ne fléchit que selon $y$), même $EI$. Force $F$ horizontale en B (à $L/2$ de A, sur AC), charge répartie $F/L$ sur CD (total $F$) et force $F$ en D. Déflexion verticale totale de D, petits angles, mouvement parasite de C négligé.
> **Corps libre global** : réactions en A. On coupe en C : sur AC, $R_1=0$ (horizontale), $-M_1=FL+\dfrac{FL}2=\dfrac{3FL}2$ (moment de CD sur AC), $N_1$ inutile pour la flèche (p. 8).
> **Méthode 1 (superpositions et tables)** :
> - Poutre AC : force $F$ à $L/2$ du pied plus moment $M_1=3FL/2$ au bout :
> $$\theta_{AC}=\frac{F(L/2)^2}{2EI}+\frac{M_1(2L)}{EI}=\frac{FL^2}{8EI}+\frac{3FL^2}{EI}=\frac{25}{8}\frac{FL^2}{EI}$$
> - Poutre CD, encastrée en C : force ponctuelle $F$ au bout plus charge répartie $F/L$ :
> $$\delta_{CD}=\frac{FL^3}{3EI}+\frac{(F/L)L^4}{8EI}=\frac{11}{24}\frac{FL^3}{EI}$$
> - La rotation de AC en C fait basculer CD : $\delta_{D}=\theta_{AC}L+\delta_{CD}$.
> $$\boxed{\delta_{TOT}=\frac{25}{8}\frac{FL^3}{EI}+\frac{11}{24}\frac{FL^3}{EI}=\frac{43}{12}\frac{FL^3}{EI}}\quad(\text{vers le bas})$$
> (La slide écrit $\theta_{AC}=-\tfrac{25}8\tfrac{FL^2}{EI}$ et $\delta_{AC}=-\tfrac{155}{48}\tfrac{FL^3}{EI}$ : le signe $-$ suit leur repère ; $\delta_{AC}$ n'est pas nécessaire.)
> **Méthode 2 (intégration de la charge, p. 9-11)** : on traite chaque poutre séparément ($V\to M\to w'\to w$, conditions d'encastrement).
> - AC : réactions $A_y=F$, $M_A=-\tfrac{FL}2+M_1=-2FL$ ; $V=F$ pour $x<L/2$, $0$ au-delà ; $M=Fx+M_A$ puis $M=M_1$ constant ; continuité de $w'$ en $L/2$ : $w'(L/2)=-\dfrac{7FL^2}{8EI}$ ; puis $\theta_{AC}=w'(2L)=-\dfrac{25}8\dfrac{FL^2}{EI}$.
> - CD : $A_y=2F$, $M_A=-\tfrac{3FL}2$, $V=-\dfrac FLx+2F$, $M=-\dfrac F{L}\dfrac{x^2}2+2Fx+M_A$ ; $w_{CD}(L)=-\dfrac{11}{24}\dfrac{FL^3}{EI}$.
> Même résultat que la méthode 1.
> Contrôle (Complément) : si $F$ était à $L/3$ de A, on trouverait $\tfrac{253}{72}\tfrac{FL^3}{EI}$ : pas le résultat de la slide.
>
> > [!warning] Série 8b.2 : deux coquilles
> > (i) p. 8 : « force $F$ à $L/3$ » : la figure (distances $L/2$ et $3L/2$) et le résultat $43/12$ correspondent à **$L/2$**. (ii) p. 11, eq. (52) : l'évaluation est écrite avec $(2L)$ ; avec $x=L$ elle donne bien $-\tfrac{11}{24}\tfrac{FL^3}{EI}$ (eq. 53), avec $(2L)$ on trouverait $-FL^3/EI$.

> [!example] Série 8b.3 — Guidage flexible : tige + lame
> **Donnée** : une lame (section $A$, moment $I_{x,lame}$) et une tige (moment $I_z=I_y$ selon la direction) de même longueur $L$ et module $E$, encastrées dans un même bloc vert indéformable qui ne tourne pas. Force $F$ appliquée (a) selon $y$, (b) selon $z$. Trouver $K$ du système complet.
> **Cas (a), force selon $y$ :** la lame travaille en **traction** ($N_2=kw_2$, $k=AE/L$), la tige en **flexion guidée**.
> 1. Bloc : $F=V_1+N_2$.
> 2. Tige : $\theta_L=0\Rightarrow\tfrac{L^2}{2EI}V_1+\tfrac L{EI}M_1=0$, soit $\tfrac12V_1L=-M_1$ ; flèche $w_1=\dfrac{V_1L^3}{12EI}$.
> 3. Lame : $w_2=\dfrac{N_2L}{AE}$.
> 4. Compatibilité $X=w_1=w_2$ : $\dfrac{V_1L^3}{12EI}=\dfrac{N_2L}{AE}$, avec $F=V_1+N_2$ : $V_1=\dfrac F{1+AL^2/12I}$.
> $$\boxed{k=\frac FX=\frac{12EI}{L^3}\left(1+\frac{AL^2}{12I}\right)=\frac{12EI}{L^3}+\frac{AE}L}$$
> Contrôles : $A\to0$ (pas de lame) : tige seule ; $I\to0$ (pas de tige) : lame seule. **Interprétation** : deux ressorts en parallèle, $12EI/L^3$ (poutre guidée, voir slide 23) et $EA/L$ (traction). Chaque terme est celui d'un tableau de ce chapitre.
> **Cas (b), force selon $z$ :** tige et lame fléchissent toutes deux (tige avec $I_y$, lame avec $I_{x,lame}$, la lame travaille cette fois dans le sens de la flexion) :
> $w_1=\dfrac{V_1L^3}{12EI_y}$, $w_2=\dfrac{V_2L^3}{12EI_{x,lame}}$, $w_1=w_2\Rightarrow\dfrac{V_2}{I_{x,lame}}=\dfrac{V_1}{I_y}$, $F=V_1+V_2$ :
> $$\boxed{k=\frac{12EI_{x,lame}}{L^3}\left(1+\frac{I_y}{I_{x,lame}}\right)=\frac{12E\,(I_{x,lame}+I_y)}{L^3}}$$
> Deux ressorts guidés en parallèle : leurs raideurs s'ajoutent.
> Numérique (Complément) : $k(a)=E(AL^2+12I)/L^3$, $V_1=\dfrac{12FI}{AL^2+12I}$ (la tige reprend la part $12I/(AL^2+12I)$ de la force : si $A L^2\gg12I$, la lame reprend presque tout).

> [!example] Série 8b.4 — Récupérateur d'énergie (poutre à deux tronçons)
> **Donnée** : poutre encastrée en A, tronçon 1 ($0<x<l_1$, $E_1,I_1,h_1=200\ \mu$m, $\rho_1=3000\ \mathrm{kg/m^3}$, $E_1=10$ GPa), tronçon 2 ($l_1<x<l$, masse, $h_2=800\ \mu$m, $\rho_2=15000$, $E_2=156.25$ GPa) ; $l=20$ mm, $b=2$ mm ; poids propre réparti. Rapport $\lambda=l_2/l$. Trouver la flèche en $x=l$ en fonction de $\lambda$.
> **Charges** : $I_{1,2}=\dfrac{bh_{1,2}^3}{12}$, $q_{1,2}=\rho_{1,2}\,b\,h_{1,2}\,g$ ($q_1=0.01177$ N/m, $q_2=0.2354$ N/m ; $E_2I_2/E_1I_1=1000$).
> **Moments** (donnés) : $M_1(x)=-\dfrac{q_1}{2}(l_1^2-2l_1x+x^2)-\dfrac{q_2}{2}(l^2-l_1^2-2lx+2l_1x)$ ; $M_2(x)=-\dfrac{q_2}{2}(l^2-2lx+x^2)$. Au raccord, $M_1(l_1)=M_2(l_1)=-\tfrac{q_2}2l_2^2$ ✓.
> **1) Quatre conditions aux limites** :
> $$w_1(0)=0,\quad w_1'(0)=0,\quad w_2(l_1)=w_1(l_1),\quad w_2'(l_1)=w_1'(l_1)$$
> **2)** On intègre deux fois $w_i''=M_i/(E_iI_i)$ (avec ces 4 conditions). Forme compacte (vérifiée, $B_i=E_iI_i$, $l_2=l-l_1$, le signe $-$ = vers le bas) :
> $$w(l)=-\frac{3B_1q_2\,l_2^4+B_2\left[12q_2\,l^3l_1-18q_2\,l^2l_1^2+4(q_1+2q_2)\,l\,l_1^3-(q_1+2q_2)\,l_1^4\right]}{24\,B_1B_2}$$
> Cas limites : $l_2=0$ ($l_1=l$) $\to w(l)=-\dfrac{q_1l^4}{8B_1}$ ; $l_1=0$ $\to-\dfrac{q_2l^4}{8B_2}$.
> **3) Valeurs** : $|w(l)|$ en µm : $\lambda=0$ : 17.66 ; 0.2 : 169.4 ; 0.4 : 262.0 ; 0.5 : 282.2 ; **0.548 : 284.7 (maximum)** ; 0.6 : 281.7 ; 0.8 : 205.3 ; 1 : 0.35. La courbe est en cloche, max à $\lambda_{max}\approx0.55$ (graphe de la p. 20), valeur $\approx285\ \mu$m. Intérêt pratique : placer la masse sur la moitié de la poutre augmente la puissance d'un facteur 20.
> **Autre voie (p. 21-22)** : le tronçon 1 voit **aussi** la masse du tronçon 2 : il faut $R_1=q_2l_2=V_1(l_1)$ et $M_1=-\tfrac{q_2}{2}l_2^2$ au raccord, puis superposer (force + moment + charge répartie, fig. 8b.4.5) $w_1(x)$, et pour la droite ajouter $w_1(l_1)+(x-l_1)w_1'(l_1)$ (corps rigide).
> **Source des deux solutions** : résultat identique (« on retrouve bien le même résultat »).
>
> > [!warning] Série 8b.4 : formules à ne pas recopier
> > - Énoncé p. 19 : « $E_1=10$ GPa, $E_1=156.25$ GPa » : le second est $E_2$.
> > - Éq. (65), coefficient $A$ : le terme en $l\,l_1^2$ est écrit $+12\left(\tfrac{E_2I_2}{E_1I_1}-1\right)l\,l_1^2$ ; il faut le **signe opposé**, $-12\left(\tfrac{E_2I_2}{E_1I_1}-1\right)l\,l_1^2$ (écart $-24\,l\,l_1^2(B_1-B_2)/B_1$, vérifié par sympy). $B$ (66) est juste.
> > - Éq. (79) : $w_2(x)=-\dfrac{q_2x^2}{24E_2I_2}(6l^2-4lx+x^2)+\dots$ utilise $x$ et $l$ ; avec le formulaire d'un tronçon de longueur $l_2$ il faut $u=x-l_1$ et $l_2$ : $-\dfrac{q_2u^2}{24E_2I_2}(6l_2^2-4l_2u+u^2)+w_1(l_1)+u\,w_1'(l_1)$ (comme écrit dans le texte juste au-dessus, p. 22).
> > - Éq. (74)-(77) : les signes intermédiaires ne sont pas cohérents entre eux ($+R_1x^2/\dots$ avec $R_1>0$ dirigé vers le haut) ; seule (78) a été vérifiée.
> > - Avec $g=10$ au lieu de 9.81, le maximum devient 290.2 µm.

> [!example] Accéléromètre : numérique complet (p. 24)
> Voir ci-dessus : $k=25.6$ N/m, $d=0.78$ nm pour $a=1\ \mathrm{m/s^2}$, $f_0=5.69$ kHz. Si on prend $b$ et $h$ **échangés** ($h=10\ \mu$m) on trouverait $k=640$ N/m, $f_0=28.5$ kHz, $d/a=3.1\cdot10^{-11}\ \mathrm s^2$ : l'épaisseur $h$ est le paramètre qui domine ($k\propto h^3$).

## Réflexes QCM

**Proportionnalités** (lame rectangulaire $I=bh^3/12$)

| Si... | $k=12EI/L^3$ (guidée) | $K_{table}=24EI/L^3$ | $K_\theta$ pivot | $P_{cr}=2\pi^2EI/L^2$ | $d/a$ (accéléromètre) |
|---|---|---|---|---|---|
| $L\times2$ | $\div8$ | $\div8$ | $\div2$ ($\propto1/L$ à $\rho$ fixé) | $\div4$ | $\times8$ |
| $h\times2$ | $\times8$ | $\times8$ | $\times8$ | $\times8$ | $\div8$ |
| $b\times2$ | $\times2$ | $\times2$ | $\times2$ | $\times2$ | $\div2$ |
| $E\times2$ | $\times2$ | $\times2$ | $\times2$ | $\times2$ | $\div2$ |
| $m\times2$ | = | = | = | = | $\times2$ |

- $k_{traction}/k_{flexion}$ d'une lame guidée $=(L/h)^2$ : la lame est très raide dans son plan.
- Remplacer 2 lames d'épaisseur $h$ par 4 lames d'épaisseur $h/2$ : $K\propto n\,h^3$, soit $4\cdot\tfrac18/2=\tfrac14$ de la raideur initiale.
- Lame encastrée-libre : $3EI/L^3$ ; **guidée** : $12EI/L^3$ (4 fois plus) ; table (2 lames guidées) : $24EI/L^3$ (8 fois plus qu'une lame libre).
- $K_\theta$ du pivot : $\min=2EI/L$ en $r=-L/2$ ; en $r=0$ : $8EI/L$ ; fonction symétrique autour de $r=-L/2$.
- $P/P_{cr}=0.5\Rightarrow K\approx0.5\,K_0$.
- À petite flèche $X$, le mouvement parasite $\lambda\propto X^2/L$.

**Questions clicker du cours**

> [!question] p. 17-18: Que vaut $k_{flexion,y}=\dfrac{M}{w(x=L)}$ ?
> Choix : A. $\dfrac{2EI}{L^2}$ ; B. $\dfrac{2EI}{L^3}$ ; C. $\dfrac{L^2}{2EI}$ ; D. $\dfrac{EI}{2L^2}$.
> **A : $2EI/L^2$** (94 % de bonnes réponses). Un moment $M_0$ en bout donne $w(L)=M_0L^2/2EI$ (Gere & Goodno), donc $M/w=2EI/L^2$. Unité : N m / m = N. B $=2EI/L^3$ est en N/m (c'est le style de $F/y$, pas de $M/y$) ; C est l'inverse (une souplesse) ; D n'a pas la bonne dimension.

> [!question] p. 14: « Quelle est **la** constante de ressort d'une lame ? »
> La question est barrée : il y en a plusieurs (traction, cisaillement $y$ et $\theta$, flexion $y$ et $\theta$), selon ce qu'on applique (force ou moment) et ce qu'on mesure.

> [!question] p. 24: « Avons-nous calculé $k$ d'une lame ou des deux lames ? »
> $k_{lame}=12EI/L^3$ pour **une** lame ; $k_{système}=2k_{lame}=24EI/L^3$ pour les deux (à comparer aux p. 35-36).

> [!question] p. 38: Quelle conception pour minimiser la rigidité en rotation (et maximiser la rigidité pour les autres déformations) ?
> Lames **croisées à mi-longueur** ($r=-L/2$) : $K_\theta=2EI/L$ minimale ; les autres rigidités (traction des lames, direction transverse) restent élevées.

> [!question] p. 46: Que vaut $K$ si on ajoute une force $P$ ?
> $K$ **dépend de $P$** : $K=P/\left(\tfrac2k\tan\tfrac{kL}2-L\right)$, $k=\sqrt{P/2EI}$ ; $K_{P=0}=24EI/L^3$ (seulement pour $a=L/2$) ; $K\to0$ en $P_{cr}=2\pi^2EI/L^2$ : flambage.

**Vrai / faux**
- Une lame encastrée-libre a une constante de ressort unique : **faux**.
- $k_{flex,y}$ s'exprime en N/m : **faux** (en N ; $k_{flex,\theta}$ en N m/rad).
- Une lame guidée est 4 fois plus raide qu'une lame libre : **vrai** ($12$ contre $3$).
- Dans la table, une lame est en traction et l'autre en compression si $a\ne L/2$ : **vrai** ($T_1=-T_2$).
- Poser un poids sur la table augmente $K$ : **faux** (diminue ; augmente en traction).
- Le pivot est le plus souple si le croisement est à l'extrémité des lames ($r=0$) : **faux** (au milieu, $r=-L/2$).
- Dans un guidage flexible, le mouvement parasite est nul : **faux** (faible, $\propto X^2$).
- Sensibilité de l'accéléromètre $d/a$ constante : **vrai** (régime linéaire), $d/a=1/\omega_0^2$.

## À mettre sur le formulaire

- Raideurs d'une lame encastrée-libre : $\dfrac{EA}L$ ; $\dfrac{3EI}{L^3}\ (F/y)$ ; $\dfrac{2EI}{L^2}\ (F/\theta,\ M/y)$ ; $\dfrac{EI}L\ (M/\theta)$.
- Matrice : $\begin{bmatrix}F_L\\M_L\end{bmatrix}=\begin{bmatrix}12EI/L^3&-6EI/L^2\\-6EI/L^2&4EI/L\end{bmatrix}\begin{bmatrix}w_L\\\theta_L\end{bmatrix}$
- Lame guidée ($\theta_L=0$) : $M_L=-F_LL/2$, $k=12EI/L^3$ ; table à 2 lames : $K=24EI/L^3$ ($a=L/2$).
- Table : $F_1=F_2=F/2$, $M_1=FL/4$, $T_1=-T_2=\dfrac Fe\left(\dfrac L2-a\right)$.
- Accéléromètre : $d/a=\dfrac{L^3m}{24EI}$.
- Pivot : $K_\theta=\dfrac{8EI}L\left(3\dfrac{r^2}{L^2}+3\dfrac rL+1\right)$ ; $\min=2EI/L$ en $r=-L/2$.
- Charge axiale : $K=\dfrac P{\frac2k\tan\frac{kL}2-L}$, $k=\sqrt{P/2EI}$ ; $P_{cr}=2\pi^2EI/L^2$ ; $K\simeq K_0(1-P/P_{cr})$.
- Éléments en parallèle (bloc rigide) : $K=\sum k_i$, avec compatibilité $w_i$ égal.
- Tige + lame (8b.3) : $k=\dfrac{12EI}{L^3}+\dfrac{EA}L$ (a) ; $k=\dfrac{12E(I_{x,lame}+I_y)}{L^3}$ (b).

> [!warning] Pièges
> - Utiliser $3EI/L^3$ pour une lame **guidée** : c'est $12EI/L^3$ (le bloc empêche la rotation).
> - Oublier le moment d'encastrement $M_1=FL/4$ dans l'option 1/2 : on trouve $6EI/L^3$ ou $24/7$ au lieu de $24$.
> - Prendre la raideur d'**une** lame pour celle de la table (facteur 2).
> - Confondre $k_{cis,\theta}=F/\theta$ (N/rad) et $k_{flex,y}=M/y$ (N) : même valeur, unités différentes.
> - Oublier que la formule $24EI/L^3$ suppose $a=L/2$ (pas de traction) et $P=0$.
> - Pivot : oublier que $r$ est mesuré depuis le **bout de la lame** et que $r<0$ pour des lames croisées.
> - Force axiale : numérateur $P$ (système) et non $P/2$ (une lame) ; ne pas confondre $P$ et $N=P/2$.
> - Série 8b.2 : oublier le moment $M_1=3FL/2$ transmis de CD à AC.
> - Série 8b.4 : oublier d'ajouter $w_1(l_1)$ et la rotation de corps rigide à $w_2$.
> - Réponse numérique seule : zéro point ; donner d'abord l'expression analytique.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 8b.1 | AFM : poutre encastrée, pointe sur plan puis sur pente | $M_{max}=63$ nN m, $k_{eff}=3EI/a^3=4.2$ N/m, réactions $O_x=0.5$ mN, $O_y=-0.866$ mN, $M_O=-0.39\ \mu$N m, $\theta(a)=0.504$ rad ($29^\circ$) | normale |
| 8b.2 | Équerre AC + CD, déflexion de D | superposition, transmission de $M$ à la coupe, $\delta_{TOT}=\dfrac{43}{12}\dfrac{FL^3}{EI}$ | normale |
| 8b.3 | Guidage tige + lame, forces selon $y$ ou $z$ | compatibilité de bloc, $k=\dfrac{12EI}{L^3}\left(1+\dfrac{AL^2}{12I}\right)$ ; $k=\dfrac{12E(I_{x,lame}+I_y)}{L^3}$ | ⭐ |
| 8b.4 | Récupérateur d'énergie, deux tronçons | 4 conditions aux limites, superposition, $\lambda_{max}=0.55$, $w_{max}\approx285\ \mu$m. Long (calcul symbolique) | normale |

## Liens

- [[11_Fleche_Des_Poutres]] : flèche, tables, matrice de souplesse (S8a).
- [[15_Flambage]] : $P_{cr}$ d'Euler, longueur efficace.
- [[18_Guidages_Flexibles_Cinematique]] : types de guidages, mouvement parasite, centre de rotation.
- [[19_Guidages_Flexibles_Dimensionnement]] : contrainte admissible, course max, mouvement parasite chiffré.
- [[13_Poutres_Hyperstatiques]], [[07_Torsion]] (raideur de torsion), [[_MICRO-200]].
