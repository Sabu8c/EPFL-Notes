---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [12, 13]
source: ["Transmissions-EPFL2024.pdf", "SOL_TRA.pdf", "SOL_TE18.pdf", "SOL_TE26_light.pdf"]
tags: [courroie, adherence-tangentielle, formule-d-euler, pre-tension, limiteur-de-couple, embrayage-a-ressort, courroie-trapezoidale, courroie-crantee, contrainte-de-flexion]
---
# 21 — Transmission par adhérence : courroies et embrayages à ressort

> [!info] Scope
> Semaines 12-13 (Prof. Henein). Deck `Transmissions` : **PDF p. 59-79** (partie III, transmission de couple par adhérence tangentielle, puis embrayages à ressort). Les numéros imprimés sur les slides sont décalés de 1 (PDF p. 59 = slide 58).
> Série 12 (`SOL_TRA`, PDF p. 7-9) : Ex 12.10 (courroie plate), 12.11 et 12.12 (embrayage à ressort), 12.14 (hissage de charge avec frottement).
> Examens : **TE18 Ex 3** (convoyeur à bande, ressort anti-recul) et **TE26 Ex 3** (courroie plate sans galet tendeur). Les deux examens contiennent donc un problème de cette famille : chapitre prioritaire.
> Les séries et examens Henein ne contiennent que les **solutions** : les énoncés sont reconstitués à partir des solutions, marqués « (donnée reconstituée) ».
> Pas de question clicker dans les pages 59-79.
> Hors examen : accouplements (PDF p. 41-58, dont les slides « roue libre » p. 57 et « limiteur de couple à patins » p. 58). Non résumés ici. Les p. 79-85 (transformation de mouvement) sont dans [[20_Transmissions_Rendement_Inertie_Reduite]].
> Prérequis : [[20_Transmissions_Rendement_Inertie_Reduite]] (rapport $i$, rendement), [[16_Ressorts_Oscillateurs]] (ressort, $EI$), [[07_Torsion]] (couple, contrainte), [[09_Flexion_Pure_Moment_Quadratique]] ($\sigma=My/I$).

## Intuition

> [!tip] La corde autour d'un bollard (p. 59, 68)
> Quelques tours de corde autour d'un poteau retiennent un bateau avec une force minuscule dans la main. Chaque petit morceau de corde qui touche le poteau « colle » un peu et décharge la corde. Le gain est **exponentiel** dans l'angle d'enroulement : $T_1=T_2\,e^{\mu\alpha}$. Une courroie sur une poulie, un frein à bande, un descendeur en huit ou le ressort d'un embrayage sont la même chose.

> [!tip] Le brin tendu et le brin mou (p. 59)
> Ce qui est transmis, c'est la **différence** $T_1-T_2$ des deux brins. Quand la poulie menante tourne, elle tire un brin (tendu) et relâche l'autre (mou). Si la courroie est mise au repos avec la même tension $T_0/2$ des deux côtés, la rotation transfère de la tension d'un brin à l'autre. Tout le problème est de savoir **laquelle** des tensions est imposée par la pré-tension : le résultat en dépend beaucoup.

> [!tip] Pré-tension sur le brin mou = « embrayage », sur le brin tendu = « limiteur » (p. 65, 78)
> Impose-t-on $T_2$ (brin mou) : le couple max vaut $T_2(e^{\mu\alpha}-1)$, il explose avec $\mu$ ($\times 8$ pour $\mu=0.6$, $\alpha=210^\circ$). Impose-t-on $T_1$ (brin tendu) : le couple max vaut $T_1(1-e^{-\mu\alpha})$, qui sature à $T_1$ quand $\mu\alpha$ est grand : **presque insensible à $\mu$**, donc précis. Le premier est un embrayage (on veut accrocher fort), le second un limiteur de couple (on veut un seuil reproductible).

> [!tip] Le ressort de l'embrayage est une courroie enroulée (p. 75-78)
> Un ressort hélicoïdal de diamètre libre $D_i<D$ est monté de force sur un tambour de diamètre $D$. Il serre le tambour comme une courroie pré-tendue. Si le tambour tend à **serrer** les spires, on a un embrayage (sens où l'exponentielle joue à fond). S'il tend à les **desserrer**, on a un limiteur de couple.

> [!tip] La courroie plie à chaque tour (p. 69)
> Une courroie épaisse sur une petite poulie est pliée à chaque passage : la fibre extérieure s'allonge de $a/(2r)$. Cette contrainte de flexion s'**ajoute** à la traction. D'où des petites poulies interdites pour des courroies épaisses (surtout en acier).

## Définitions & formules

### Classification des courroies (S12, p. 61-63, 72)
| Type | Glissement | Ce qui limite le couple | Exemple |
|---|---|---|---|
| Avec glissement (asynchrone) | oui, par adhérence | le glissement | courroie plate, trapézoïdale |
| Sans glissement (synchrone) | non | cisaillement des dents ou tension max dans la courroie | courroie dentée |

- Une courroie permet de **varier la vitesse, le couple et le sens**, et relie des arbres **distants**.
- **Courroie plate** : adaptée aux grandes vitesses. Rapport $i=d_2/d_1$ (rapport des diamètres de poulies). Rendement de la courroie seule $\approx 97\,\%$ (hors pertes des paliers).
- Applications d'adhérence tangentielle de la même loi (p. 61) : frein à bande (le tambour tourne, la bande est tirée), descendeur en huit d'escalade (plus on enroule la corde, plus le freinage est fort).

### Force tangentielle transmissible : loi d'Euler-Eytelwein (S12, p. 59, 64)
**Hypothèses** : poulie circulaire, courroie parfaitement souple (pas de rigidité de flexion), pas de force centrifuge (vitesses modérées), $\mu$ constant (frottement de Coulomb), glissement imminent sur **tout** l'arc d'enroulement.

**Démonstration en 4 lignes.** Élément de courroie d'angle $d\theta$ sur la poulie, tension $T$ d'un côté, $T+dT$ de l'autre.
1. Radialement : la poulie pousse avec $dN=T\,d\theta$ (les deux tensions donnent $2T\sin(d\theta/2)\approx T\,d\theta$).
2. Tangentiellement, à la limite du glissement : $dT=\mu\,dN$.
3. D'où $\dfrac{dT}{T}=\mu\,d\theta$.
4. On intègre de $0$ à $\alpha$ : $\ln\dfrac{T_1}{T_2}=\mu\alpha$, donc

$$\boxed{T_1=T_2\,e^{\mu\alpha}}$$

Force tangentielle (celle qui fait tourner la poulie) et couple :

$$\boxed{F=T_1-T_2=T_2\left(e^{\mu\alpha}-1\right)=T_1\,\frac{e^{\mu\alpha}-1}{e^{\mu\alpha}}=T_1\left(1-e^{-\mu\alpha}\right)},\qquad \boxed{M=F\,R}$$

- $T_1$ [N] : tension du **brin tendu** ; $T_2$ [N] : tension du **brin mou** ; $\mu$ [-] : coefficient de frottement courroie-poulie ; $\alpha$ [**rad**] : angle d'enroulement ; $R$ [m] : rayon de la poulie ; $F$ [N], $M$ [N m].
- Les trois écritures sont les mêmes. On choisit celle qui contient la tension **connue** : $T_2(e^{\mu\alpha}-1)$ si $T_2$ est donné, $T_1(e^{\mu\alpha}-1)/e^{\mu\alpha}$ si $T_1$ est donné.
- Contrôle : $\alpha=0$ ou $\mu=0$ donne $F=0$ ; $\mu\alpha\to\infty$ donne $T_1/T_2\to\infty$, $F\to T_1$ (tout le brin tendu est utile).
- **Aucune dépendance en $R$** dans le rapport $T_1/T_2$ : $R$ n'intervient que dans $M=FR$.
- C'est une **limite** : $F_{\text{réelle}}\le F_{\max}$. Au-delà, ça glisse.

Quatre moyens d'augmenter le couple (p. 64) : augmenter $\mu$, augmenter $\alpha$, augmenter $T_2$, augmenter $R$.

### Quel brin est tendu ? (S12, p. 59 ; TE26 Q1 ; Ex 12.14)
Le frottement de la poulie sur la courroie est dirigé dans le sens de **l'entraînement relatif**. La tension croît dans ce sens.
- **Poulie menante** (moteur) : la courroie quitte la poulie menante par le brin **tendu**, qui va vers la poulie menée.
- **Poulie menée** (récepteur, charge) : la courroie y arrive par le brin tendu, repart par le brin mou.
- **Frein à bande, bollard, barre fixe** : le brin tendu est celui **vers lequel on tire** la courroie par rapport à la surface fixe. Le brin du côté charge est tendu si la charge tire la corde.
- **Inverser le sens de rotation inverse brin tendu et brin mou** (si le moteur reste menant).
- **Plusieurs poulies** : $F=T_1-T_2$ est la **même** sur toutes les poulies (les deux brins sont communs), mais $e^{\mu\alpha}$ diffère. La poulie qui glisse en premier est celle de plus petit $\mu\alpha$ : à $\mu$ égal, celle de **plus petit angle d'enroulement**. Il faut **toujours** prendre le $\alpha$ le plus petit pour $F_{\max}$.
- $\alpha$ toujours en **radians** : $\alpha=210^\circ=3.665\ \mathrm{rad}$, $n$ tours $=2\pi n$.

### Trois cas de pré-tension (S12, p. 65, 78 ; Ex 12.10 ; TE26 Q2)
La courroie est montée avec une pré-tension. Que fixe-t-elle ?

| Cas | Ce qui est imposé | Force transmissible | Limite $\mu\to\infty$ | Sensibilité à $\mu$ |
|---|---|---|---|---|
| 1. Brin **mou** imposé | $T_2$ | $F=T_2\left(e^{\mu\alpha}-1\right)$ | $\infty$ | très forte (embrayage) |
| 2. Brin **tendu** imposé | $T_1$ | $F=T_1\left(1-e^{-\mu\alpha}\right)$ | $T_1$ | faible (**limiteur**) |
| 3. **Somme** imposée | $T_0=T_1+T_2$ | $F=T_0\,\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}+1}$ | $T_0$ | moyenne |

Le cas 3 se montre en trois lignes (TE26 Q2). De $T_1=T_2e^{\mu\alpha}$ et $T_0=T_1+T_2=T_2(e^{\mu\alpha}+1)$ :
$$T_2=\frac{T_0}{e^{\mu\alpha}+1},\quad T_1=\frac{T_0\,e^{\mu\alpha}}{e^{\mu\alpha}+1},\quad \boxed{F=T_1-T_2=T_0\,\frac{e^{\mu\alpha}-1}{e^{\mu\alpha}+1}=T_0\tanh\frac{\mu\alpha}{2}}$$

Quand le cas 3 s'applique : courroie élastique sur **entraxe fixe**, sans galet tendeur. Quand un brin se tend, l'autre se détend d'autant : la somme reste constante au premier ordre (Complément : justification, matériau linéaire).

**Valeurs numériques** (calculées) :

| $\alpha$ | $\mu$ | $e^{\mu\alpha}$ | $e^{\mu\alpha}-1$ (cas 1, $F/T_2$) | $1-e^{-\mu\alpha}$ (cas 2, $F/T_1$) | $\tanh(\mu\alpha/2)$ (cas 3, $F/T_0$) |
|---|---|---|---|---|---|
| $\pi$ | 0.2 | 1.874 | 0.874 | 0.467 | 0.304 |
| $\pi$ | 0.3 | 2.566 | 1.566 | 0.610 | 0.439 |
| $\pi$ | 0.5 | 4.810 | 3.810 | 0.792 | 0.656 |
| $2\pi$ | 0.3 | 6.586 | 5.586 | 0.848 | 0.736 |
| $2\pi$ | 0.5 | 23.14 | 22.14 | 0.957 | 0.917 |
| $210^\circ$ | 0.6 | 9.017 | 8.017 | 0.889 | 0.800 |
| $8\pi$ (4 tours) | 0.3 | 1880 | 1880 | 0.9995 | 0.9989 |

**Effet de l'inversion du sens de rotation.** Le moteur restant menant, les brins échangent leurs rôles : le brin qui était tendu devient mou.
- **Cas 3 (somme imposée)** : $F=T_0\tanh(\mu\alpha/2)$ ne contient ni $T_1$ ni $T_2$ : le couple transmissible est **le même dans les deux sens** (TE26 Q4).
- **Cas 1 ou 2, la pré-tension est appliquée sur un brin physique donné** (un galet tendeur appuie sur *un* brin) : après inversion ce brin change de statut. Un galet qui imposait $T_2$ impose maintenant $T_1$. Le couple passe de $T(e^{\mu\alpha}-1)$ à $T(1-e^{-\mu\alpha})$ : il **varie fortement avec le sens**. C'est la remarque finale du corrigé TE26 : « avec un galet tendeur, le couple varierait fortement selon le sens ».
- Ex 12.10 question 3 : exactement ce changement de cas, avec la même valeur $T=20$ N.

> [!warning] Sources à corriger (p. 60)
> Les deux graphes de la p. 60 (exemple $\alpha=4$ tours, $F$ en fonction de $\mu$) ont leurs titres **échangés**. Le graphe de gauche s'appelle « Contrôle tension brin TENDU » mais trace $e^{\mu\alpha}-1$ (0 à 1880 pour $\mu=0.3$), c'est-à-dire le facteur qui multiplie $T_2$, le brin **mou**. Le graphe de droite s'appelle « brin MOU » mais trace $(e^{\mu\alpha}-1)/e^{\mu\alpha}$ (limité à 1), le facteur qui multiplie $T_1$, le brin **tendu**. Vérifié : $e^{0.3\cdot8\pi}-1=1880$ et $1-e^{-0.3\cdot8\pi}=0.9995$. La p. 65 ($F/T_2$ pour le « brin mou », $F/T_1$ pour le « brin tendu ») est correcte.

### Coefficients de frottement (S12, p. 59, 65)
| Courroie | Poulie | $\mu$ |
|---|---|---|
| Coton imprégné | acier | 0.2 à 0.25 |
| Soie | acier | 0.3 |
| Polyester-néoprène | acier | 0.5 à 0.6 |

Sur la p. 65 ($\alpha=210^\circ$, plages $\mu=0\ldots0.6$) : $F/T_2$ monte de 0 à environ 8 (cas 1 très sensible), $F/T_1$ monte de 0 à environ 0.89 en saturant (cas 2). Les slides indiquent que ce second comportement est « intéressant pour limiteur de couple ».

### Exemple 1 de la partie III : frein de mobile horloger (S12, p. 66-67)
Fil (brin mou) enroulé de $\alpha=2\pi$ sur un axe entraîné par un barillet moteur, brin tendu tenu par une lame ressort réglable par une vis. Couple de freinage :
$$M=FR=T_1\,\frac{e^{\mu\alpha}-1}{e^{\mu\alpha}}\,R,\qquad \alpha=2\pi$$
Le couple se règle avec la tension $T_1$ (vis de réglage). Pour $\mu=0.5$ : $1-e^{-\pi}=0.957$, et environ 1 % de variation de couple pour 10 % de variation de $\mu$ (calculé : $+10\,\%$ sur $\mu$ donne $+1.2\,\%$, $\Delta M/M=\Delta\mu\cdot2\pi e^{-\pi}/0.957$). Pourquoi : on est dans le cas 2.

### Exemple 2 : influence de $\alpha$ sur le brin mou (S12, p. 68)
À la limite du glissement $T_2=T_1/e^{\mu\alpha}$. Pour $\mu=0.3$, la courbe $T_2/T_1$ décroît exponentiellement de 1 (0 tour) vers 0 :
- 1 tour : $e^{-0.3\cdot2\pi}=0.152$ ; 2 tours : $e^{-0.3\cdot4\pi}=0.023$ (calculé).
- Photo de la slide : cordage de bateau sur un taquet (*Hacksaw Ridge*). Deux tours suffisent à retenir une charge avec 2 % de son poids.

### Contrainte maximale admissible dans la courroie (S12, p. 69)
La courroie subit **traction** et **flexion**. Notations : $a$ épaisseur de la courroie, $b$ largeur, $s=ab$ section, $E$ module d'Young, $r$ rayon de courbure de la fibre neutre (= rayon de la poulie à l'ordre 1).
$$\sigma_{tr}=\frac{T_1}{s},\qquad \sigma_{fl}=\frac{E\,a}{2\,r},\qquad \boxed{\sigma_{tot}=\sigma_{tr}+\sigma_{fl}\le\sigma_{adm}}$$
- Le brin le plus chargé est le brin tendu : $T_1$.
- Pourquoi $\sigma_{fl}=Ea/2r$ : la fibre extérieure est à $y=a/2$ de la fibre neutre ; $\varepsilon=y/r$ ; $\sigma=E\varepsilon$ (même idée que $\sigma=-E y/\rho$ en [[09_Flexion_Pure_Moment_Quadratique]]).
- La flexion se paie à **chaque tour** : diminuer $r$ augmente $\sigma_{fl}$ en $1/r$.
- Si la flexion est **alternée** (passage sur un galet tendeur qui plie dans l'autre sens), prendre $\sigma_{adm}/2$.

| Matière de la courroie | $\sigma_{adm}$ [MN/m² = MPa] |
|---|---|
| Coton imprégné | 2 |
| Soie | 3.5 |
| Polyester-néoprène | 10 |
| Bande d'acier ressort | $\approx 200$ |

(Complément) Chaîne de dimensionnement : $P$ et vitesse $v=\omega R$ donnent $F=P/v$, puis $T_1=F\,e^{\mu\alpha}/(e^{\mu\alpha}-1)$, puis $\sigma_{tr}=T_1/(ab)\le\sigma_{adm}-\sigma_{fl}$. À grande vitesse la force centrifuge ajoute la même tension $\rho A v^2$ aux deux brins et réduit la force utile : non traité dans le cours.

### Courroies trapézoïdales (S12, p. 70-71)
- Section en coin dans une poulie à gorge. Effet de coin : l'**augmentation de la force de frottement** sans augmenter la tension. On peut donc **diminuer la tension** dans la courroie, donc les charges et le frottement dans les **paliers**.
- Constitution (slide) : (a) poulie à gorge, (b) câblage de la courroie (coton, nylon), (c) toile caoutchoutée, (d) masse de caoutchouc, (e) espace vide. $P$ = force radiale, $N$ = réaction sur un flanc, $\beta$ = angle de la gorge.
- **Position correcte** : la courroie touche les **flancs** (angle $\alpha$ de gorge), l'espace du fond reste libre. **Courroie usée** : elle touche le **fond**, l'**effet de coin est perdu** : la courroie glisse alors que la tension est la même. Remplacer la courroie.

(Complément) Quantification : sur un flanc d'angle de gorge total $\beta$, $P=2N\sin(\beta/2)$, force de frottement $2\mu N=\mu P/\sin(\beta/2)$. On remplace donc $\mu$ par
$$\mu_{eff}=\frac{\mu}{\sin(\beta/2)}$$
dans $e^{\mu\alpha}$. Exemple : $\beta=40^\circ$ donne $1/\sin20^\circ=2.92$ ; $\mu=0.3$ devient $0.88$. La slide ne donne pas la formule ni la valeur de $\beta$.

### Courroies dentées (crantées) (S12, p. 72-73)
- Transmission **synchrone** (pas de glissement) : poulies à denture fraisée. 2 flasques de guidage sur la petite roue, ou un flasque par roue.
- Rendement jusqu'à **99 %**. Pré-tension **inférieure** aux courroies plates (moins de charge sur les paliers).
- Limite de couple : cisaillement des dents ou tension maximale du câblage. Critères de dimensionnement dans [Clavel, 2010].
- Applications (p. 73) : entraînement linéaire, robot cartésien, laminage de film, convoyeur.

### Comparaison d'encombrement (S12, p. 74)
Même puissance 50 kW, $n_1=1500$ tr/min, $i=3$ :

| | Type de transmission | Diamètre des roues [mm] | Entraxe [mm] | Largeur [mm] |
|---|---|---|---|---|
| (a) | courroies trapézoïdales | 190 × 570 | 810 | 101 |
| (b) | courroie dentée | 198 × 594 | 588 | 63 |
| (c) | chaîne (Westinghouse) | 138 × 412 | 297 | 76 |
| (d) | engrenage | 90 × 270 | 180 | 26 |

(Unités : mm, déduites des rapports $570/190=3$, etc. ; la slide ne les imprime pas.) Lecture : l'engrenage est le plus compact, puis la chaîne, puis la courroie dentée ; la courroie trapézoïdale est la plus encombrante (entraxe 4.5 fois celui de l'engrenage).

### Embrayage à ressort : principe (S12, p. 75)
Ressort hélicoïdal (4) **monté** de diamètre moyen $D$ sur un tambour. Au repos non monté, son diamètre moyen est $D_i<D$ (ressort (5), enroulé à gauche dans la représentation). Une extrémité est solidaire de l'arbre menant (1) via la roue de commande (3), le tambour est sur l'arbre mené (2). La **différence $D-D_i$** impose la pré-contrainte : le ressort serre le tambour comme une courroie pré-tendue.

### Embrayage à ressort utilisé comme embrayage (S12, p. 76)
**Sens qui serre les spires contre le tambour** (hypothèse : le fil ne casse pas en traction).
$$\boxed{C=\frac{D^2-D_i^2}{D\,D_i^2}\,E\,I\left(e^{\mu\alpha}-1\right)}$$
- $C$ [N m] : couple transmissible par friction ; $\alpha$ [rad] : angle d'enroulement de la **partie active** du ressort sur le tambour ($\alpha=2\pi n$, $n$ spires actives) ; $D$ [m] : diamètre moyen **monté** ; $D_i$ [m] : diamètre moyen **détendu** (non monté) ; $E$ [Pa] : module du fil ($2.1\cdot10^{11}$ N/m² pour l'acier) ; $I$ [m⁴] : moment quadratique de la section du fil.
- Fil rond $\varnothing d$ : $I=\pi d^4/64$. Fil rectangulaire $b\times h$ : $I=bh^3/12$ ($h$ = dimension dans la direction radiale, celle de la flexion).
- Dimension : $[(\mathrm{m}^2)/(\mathrm{m}^3)]\cdot[\mathrm{N\,m^2}]=\mathrm{N\,m}$. ✓
- Lecture comme une courroie (Complément, simple réécriture) : avec $C=F\,D/2$ et $F=T_2(e^{\mu\alpha}-1)$, la formule est le **cas 1** avec une pré-tension équivalente du brin mou
$$T_p=\frac{2C}{D(e^{\mu\alpha}-1)}=\frac{2EI\,(D^2-D_i^2)}{D^2D_i^2}=2EI\left(\frac1{D_i^2}-\frac1{D^2}\right)$$
  imposée par l'écart $D-D_i$. Plus $D_i$ est petit devant $D$, plus $T_p$ est grande.
- **Tolérance sur $D_i$ pour l'embrayage** : $C$ **diminue** quand $D_i$ augmente. Le pire cas (couple minimal garanti) est $D_i$ **maximal** : $D_i=(1+\gamma)D_{i,nom}$.

### Embrayage à ressort utilisé comme limiteur de couple (S12, p. 77-78)
**Sens qui desserre les spires du tambour** : les spires glissent sur le tambour, le couple est limité.
$$\boxed{C_{lim}=\frac{D^2-D_i^2}{D\,D_i^2}\,E\,I\,\frac{e^{\mu\alpha}-1}{e^{\mu\alpha}}}$$
- C'est le **cas 2** : la pré-tension équivalente $T_p$ est maintenant celle du **brin tendu**. Faible sensibilité à $\mu$, donc seuil de couple reproductible.
- Exemple de la slide : limiteur à 4 spires utiles, $\alpha=8\pi$, $\mu$ de 0.1 à 0.5 :
  - $\mu=0.1$ : $\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}}=0.919$ ; $\mu=0.5$ : $\approx 1$ (calculé : $0.999997$), identique si $\mu\to\infty$.
  - Donc quand $\mu$ varie de 0.1 à l'infini, le couple transmis varie de **moins de 10 %** (exactement 8.1 %).
- **Tolérance sur $D_i$ pour le limiteur** : $C_{lim}$ **augmente** quand $D_i$ diminue. Le pire cas pour le rendement (couple de glissement maximal, perte maximale) est $D_i$ **minimal** : $D_i=(1-\gamma)D_{i,nom}$.

**Récapitulatif embrayage / limiteur.**

| | Embrayage | Limiteur de couple |
|---|---|---|
| Sens de rotation du tambour | **serre** les spires | **desserre** les spires |
| Formule | $\dfrac{D^2-D_i^2}{DD_i^2}EI\,(e^{\mu\alpha}-1)$ | $\dfrac{D^2-D_i^2}{DD_i^2}EI\,\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}}$ |
| Équivalent courroie | cas 1 (pré-tension sur le brin mou) | cas 2 (pré-tension sur le brin tendu) |
| Sensibilité à $\mu$ | forte | faible ($<10\,\%$ pour $\mu\ge0.1$, 4 spires) |
| Rôle | accrocher fort, rester accroché | seuil de couple précis |
| $C\ge$ ? | $C_{min}\ge S\,M$ (ne doit pas glisser) | $C_{lim,max}$ le plus petit possible (perte) |
| Pire cas pour $D_i$ | **maximal** $(1+\gamma)D_{i,nom}$ | **minimal** $(1-\gamma)D_{i,nom}$ |
| Nombre de spires | grand : $e^{\mu\alpha}\gg1$ | $e^{\mu\alpha}\gg1$ pour saturer à 1 |

Hypothèse de saturation : dès que $e^{\mu\alpha}\gtrsim1000$, $(e^{\mu\alpha}-1)/e^{\mu\alpha}\ge0.999$ et la formule se réduit à $C_{lim}\approx\dfrac{D^2-D_i^2}{DD_i^2}EI$ (c'est l'approximation « $\approx 1$ » du corrigé 12.11 et TE18 Q5).

### Quelle formule pour quel sens ? (TE18 Q2, S12 p. 76-77)
Une fois le ressort enroulé (à gauche ou à droite), un seul sens de rotation du tambour **serre** les spires. Dans l'autre le tambour tend à les écarter. Dans TE18 : sens de **montée** des caisses = le tambour tend à desserrer, le ressort glisse (limiteur) et laisse monter ; sens du **recul** = le tambour resserre le ressort, qui s'accouple avec l'axe de blocage (embrayage) et retient. Un ressort de **même diamètre** fait donc deux fonctions selon le sens : c'est un **anti-retour**. Le bon sens d'enroulement est donné par l'examen (« sens 1, figure a »).

### Contrôle de la résistance du fil (S12, p. 79)
Deux contraintes dans le fil du ressort : flexion (courbure imposée par $D_i\to D$) et traction (effort tangentiel transmis).

**Flexion.** Un élément du fil de rayon $R_i=D_i/2$ est ramené à $R=D/2$ : variation de courbure $1/R_i-1/R$. Le moment de flexion dans le fil :
$$M=\left(\frac1{R_i}-\frac1R\right)EI=\frac{R-R_i}{R\,R_i}\,EI=\boxed{2\,\frac{D-D_i}{D\,D_i}\,EI}$$
(Vérification : $1/R_i-1/R=2/D_i-2/D=2(D-D_i)/(DD_i)$.) Contrainte de flexion en fibre extérieure, $\sigma=y_{max}M/I$ avec $y_{max}$ la demi-épaisseur radiale :
$$\text{fil rond }\sigma=\frac{d\,M}{2I},\qquad \text{fil rectangulaire de hauteur }h:\ \sigma=\frac{h\,M}{2I}=\frac M W,\ W=\frac{bh^2}{6}$$
Pour le fil rond cela se simplifie en $\sigma_{fl}=E\,d\,\dfrac{D-D_i}{D\,D_i}$, de même que $\sigma=E\,h\,\dfrac{D-D_i}{DD_i}$ pour le rectangle.

**Traction.** L'effort tangentiel dans le fil est $F=C/(D/2)=2C/D$. Alors
$$\boxed{\sigma_{tr,\text{rond}}=\frac{2C}{D}\cdot\frac{4}{\pi d^2},\qquad \sigma_{tr,\text{rect}}=\frac{2C}{D}\cdot\frac{1}{b\,h}}$$

> [!warning] Sources à corriger (p. 79)
> La slide associe à « fil de section circulaire de diamètre » la formule $\sigma=\dfrac{2C}{D}\cdot\dfrac1{bh}$ et à « fil de section rectangulaire » la formule $\sigma=\dfrac{2C}{D}\cdot\dfrac4{\pi d^2}$. Les deux **sont échangées** : l'aire d'un fil rond est $\pi d^2/4$, celle d'un rectangle est $bh$. Vérifié par le corrigé 12.12, qui retrouve $F_{adm}=\sigma_{adm}\cdot bh=400$ N pour un fil $1\times1$ mm.

**Contrainte admissible dans le ressort** (tableau de la p. 79, en MN/m² = MPa) :

| | Fil rond | | Fil rectangulaire | |
|---|---|---|---|---|
| Plage ($\varnothing$ ou $b$, $h$) [mm] | $\sigma_{adm}$ embrayage | $\sigma_{adm}$ limiteur | $\sigma_{adm}$ embrayage | $\sigma_{adm}$ limiteur |
| 0 à 0.8 | 600 | 1000 | 500 | 800 |
| 0.8 à 3 | 500 | 800 | 400 | 600 |

Le limiteur autorise une contrainte plus élevée car il est moins chargé en traction (il ne transmet que $C_{lim}$ faible).

**Les deux limites d'un embrayage à ressort** (Ex 12.12) :
a. **Frottement** : $C_{frott}=\dfrac{D^2-D_i^2}{DD_i^2}EI(e^{\mu\alpha}-1)$ : le ressort glisse sur le tambour.
b. **Résistance du fil** : $C_{adm}=F_{adm}\,D/2$ avec $F_{adm}=\sigma_{adm}\cdot\text{section}$ : le fil casse. Le couple transmissible est le **plus petit** des deux.

## Méthodes

> [!abstract] 1. Force et couple transmissibles d'une courroie (Ex 12.10, TE26 Ex 3)
> 1. Dessiner les deux poulies, le sens de rotation, **le moteur**. Désigner le brin tendu ($T_1$) et le brin mou ($T_2$) (voir encadré « Quel brin est tendu ? »).
> 2. Convertir tous les $\alpha$ en radians. Pour plusieurs poulies, garder le **plus petit** $\mu\alpha$.
> 3. Déterminer le **cas de pré-tension** : $T_2$ imposé, $T_1$ imposé ou $T_0=T_1+T_2$ imposé.
> 4. Écrire $F_{max}$ avec la formule du cas (analytique d'abord).
> 5. $M=F\,R$ avec le rayon de la poulie considérée.
> 6. Si $\mu$ est donné en intervalle : valeur **minimale** de $\mu$ pour le couple garanti, valeur maximale pour le dimensionnement de la courroie.

> [!abstract] 2. Pré-tension sur la somme (TE26 Q2)
> $T_0=T_1+T_2$, $T_1=T_2e^{\mu\alpha}$ donne $T_2=T_0/(e^{\mu\alpha}+1)$ puis $F=T_0(e^{\mu\alpha}-1)/(e^{\mu\alpha}+1)$. On n'a pas besoin de calculer $T_1$. Le couple est le même dans les deux sens.

> [!abstract] 3. Corde sur une barre fixe ou tournante (Ex 12.14)
> 1. Barre **fixe** : la corde glisse. La tension croît dans le sens du mouvement de la corde (vers la main à la montée, vers la charge à la descente). Si la charge monte, le brin de la charge est mou ($T_2=mg$) et la main tire $T_1=T_2+F=T_2e^{\mu\alpha}$. À la descente (retenue), la charge est côté tendu : $T_1=mg$, $T_2=T_1/e^{\mu\alpha}$.
> 2. Barre **tournante** (cabestan), vitesse périphérique plus grande que celle de la corde : le frottement a le même signe dans les deux sens, **le brin de la charge est toujours le brin tendu**.
> 3. Plus d'enroulement ($n$ tours en plus : $\alpha\to\alpha+2\pi n$) réduit $T_2$ exponentiellement.

> [!abstract] 4. Dimensionner un embrayage à ressort : nombre de spires et diamètre libre (Ex 12.11, TE18 Q4)
> 1. Couple requis : $C\ge S\,M$ (facteur de sécurité $S$).
> 2. **Pire cas** pour un embrayage : $D_i$ maximal $=(1+\gamma)D_{i,nom}$.
> 3. Isoler l'exponentielle : $e^{\mu\alpha}\ge\dfrac{S\,M\,D\,D_i^2}{(D^2-D_i^2)EI}+1$.
> 4. $\alpha=2\pi n$ donne $\boxed{n\ge\dfrac1{2\pi\mu}\ln\left(\dfrac{S\,M\,D\,(1+\gamma)^2D_{i,nom}^2}{\left(D^2-(1+\gamma)^2D_{i,nom}^2\right)EI}+1\right)}$.
> 5. Arrondir $n$ **au-dessus**. Prendre $\mu$ le **plus petit** de la plage.
> 6. Si le couple requis est connu et $n$ très grand : $e^{\mu\alpha}-1\approx e^{\mu\alpha}$ et l'on isole $D_i$ : $D_i=\sqrt{\dfrac{D^2EI}{CD+EI}}$ (Ex 12.11).

> [!abstract] 5. Rendement d'un limiteur à ressort (TE18 Q5)
> 1. En fonctionnement normal le ressort **glisse** et dissipe $C_{lim}$. Le moteur fournit $M+C_{lim,max}$ : $\eta=\dfrac{M}{M+C_{lim,max}}$.
> 2. Pire cas pour $\eta$ : $D_i$ **minimal** $=(1-\gamma)D_{i,nom}$.
> 3. Si $n$ est assez grand : $(e^{\mu\alpha}-1)/e^{\mu\alpha}\approx1$, d'où $\eta\approx\dfrac{M}{M+\dfrac{D^2-D_i^2}{DD_i^2}EI}$ (avec $D_i=(1-\gamma)D_{i,nom}$).

> [!abstract] 6. Vérifier la résistance du fil (Ex 12.11, 12.12)
> 1. $M=2\dfrac{D-D_i}{DD_i}EI$ puis $\sigma_{fl}=M/W$ (carré $b\times h$ : $W=bh^2/6$). Le calcul ne dépend pas de $\mu$ ni de $n$.
> 2. $\sigma_{tr}=\dfrac{2C}{D}\cdot\dfrac1{\text{section}}$ avec la bonne section (rond $\pi d^2/4$, rectangle $bh$).
> 3. Comparer à $\sigma_{adm}$ du tableau (p. 79) : colonne embrayage ou limiteur, plage de dimension.
> 4. Pour le couple admissible côté fil : $C_{adm}=\sigma_{adm}\cdot\text{section}\cdot D/2$.

## Exemples

> [!example] Ex 12.10 — Courroie plate à deux poulies (S12, p. 64-65, SOL_TRA p. 7)
> **Énoncé reconstitué** : courroie plate entre une grande poulie A (angle d'enroulement $\alpha_A=210^\circ$, galet tendeur C) et une petite poulie B (rayon $R_B=20$ mm, $\alpha_B=180^\circ$). Le coefficient $\mu$ varie de 0.4 à 0.6. La pré-tension du brin mou est $T_2$ (valeur déduite des résultats : $T_2=20$ N, donnée reconstituée ; $66.6/(e^{0.4\cdot210\pi/180}-1)=19.99$). Questions : (1) force tangentielle transmissible ; (2) couple moteur minimal ; (3) même chose si la pré-tension $T_2$ est appliquée sur le brin tendu.
> **1. Pré-tension sur le brin mou** : $F=T_2(e^{\mu\alpha}-1)$.
> $$F_{A,min}=T_2\left(e^{0.4\cdot210\pi/180}-1\right)=66.6\ \mathrm N,\quad F_{A,max}\,(\mu=0.6)=160.3\ \mathrm N$$
> $$F_{B,min}=T_2\left(e^{0.4\pi}-1\right)=50.3\ \mathrm N,\quad F_{B,max}=111.7\ \mathrm N$$
> **2.** La valeur garantie est la plus faible, sur la **petite poulie** (angle plus faible) à $\mu_{min}=0.4$ : $F_{min}=F_{B,min}=50.3$ N.
> $$M_{min}=F_{B,min}R_B=50.3\cdot0.020=1.0\ \mathrm{N\,m}$$
> **3. Pré-tension sur le brin tendu** ($T_1=20$ N) : $F=T_1\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}}$.
> $$F_{A}=15.4\ \text{à}\ 17.7\ \mathrm N,\qquad F_B=14.3\ \text{à}\ 17.0\ \mathrm N$$
> Les forces sont **plus faibles** qu'au cas 1, mais la variation avec $\mu$ est faible : de 14.3 à 17.0 N sur B ($+19\,\%$ pour $\mu$ multiplié par 1.5), contre 50.3 à 111.7 N ($\times2.2$) au cas 1. Cet agencement permet de faire un **limiteur de couple très précis**.
> Lien avec les 3 cas : si on inverse le sens du moteur (ou si le galet est déplacé sur l'autre brin), le cas 1 devient le cas 2.

> [!example] Ex 12.11 — Embrayage à ressort n°1 : diamètre libre et nombre de spires (S12, p. 76, SOL_TRA p. 8)
> **Énoncé reconstitué** : fil carré $b=h=1$ mm, acier $E=210$ GPa, tambour $D=20$ mm, couple à transmettre $C=100$ mN m, $\mu=0.2$ ou $0.3$.
> **1. Diamètre libre $D_i$.** Avec $n$ grand, $(e^{\mu\alpha}-1)/e^{\mu\alpha}\approx1$ :
> $$C\,D\,D_i^2=(D^2-D_i^2)EI\ \Rightarrow\ D_i^2(CD+EI)=D^2EI\ \Rightarrow\ \boxed{D_i=\sqrt{\frac{D^2EI}{CD+EI}}}$$
> $I=bh^3/12=8.33\cdot10^{-14}\ \mathrm m^4$, $EI=0.0175\ \mathrm{N\,m^2}$ : $D_i=18.95\ \mathrm{mm}$ (source : 18.94).
> **2. Nombre de spires.** On veut $\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}}\ge0.999$ : $e^{\mu\alpha}\ge1000$, $\mu\alpha\ge\ln1000=6.908$, donc $\alpha\ge\ln1000/\mu$.
> $\mu=0.2$ : $\alpha\ge34.5$ rad, soit 5.5 tours. $\mu=0.3$ : $\alpha\ge23.0$ rad, soit 3.7 tours. (Pour $\mu=0.4$, la source dit que le rapport vaut déjà $\approx1$.)
> **3. Contrainte maximale** : $M=2\dfrac{D-D_i}{DD_i}EI=97\ \mathrm{mN\,m}$ ; $W=bh^2/6$ ; $\sigma_{max}=M/W=584\ \mathrm{MPa}$ (calculé : 583.8).
> Remarque (Complément) : 584 MPa dépasse $\sigma_{adm}=400$ MPa du tableau p. 79 (fil rectangulaire de 0.8 à 3 mm, embrayage), et reste au-dessous de la limite du limiteur (600 MPa). Le corrigé ne conclut pas.

> [!warning] Erreur de la source : Ex 12.11 question 2
> Le corrigé écrit « Pour $\mu=0.3$ on a $\alpha\ge23.2$ rad (3.7 tours) ». $\ln1000/0.3=23.03$ rad (3.665 tours, arrondi 3.7). La valeur 23.2 est une faute de frappe, l'arrondi à 3.7 tours reste correct.

> [!example] Ex 12.12 — Embrayage à ressort n°2 : embrayage et limiteur (S12, p. 76-79, SOL_TRA p. 8-9)
> **Énoncé reconstitué** : $D=15$ mm, $D_i=14.8$ mm, fil carré $a=1$ mm, $E=2.1\cdot10^{11}$ Pa, $\mu=0.2$, $n=6$ spires actives ($\alpha=12\pi$), $\sigma_{adm}=400$ N/mm² (embrayage, fil rect.). On demande le couple transmissible (a) par frottement, (b) par résistance du fil, puis (2) en limiteur.
> **1a.** $I=a^4/12=0.0833\cdot10^{-12}\ \mathrm m^4$, $EI=0.0175\ \mathrm{N\,m^2}$.
> $$C_{frott}=\frac{D^2-D_i^2}{DD_i^2}EI\left(e^{\mu\alpha}-1\right)=31.7\ \mathrm{mN\,m}\cdot\left(e^{2.4\pi}-1\right)\approx59.7\ \mathrm{N\,m}$$
> (Source : 59.46 N m avec $I$ arrondi à $0.083\cdot10^{-12}$ ; exact : 59.7.) Le facteur géométrique vaut $f=\dfrac{D^2-D_i^2}{DD_i^2}EI=31.7\ \mathrm{N\,mm}$.
> **1b.** $\sigma_{adm}=400\ \mathrm{N/mm^2}$, section $1\times1\ \mathrm{mm^2}$ : $F_{adm}=400$ N.
> $$C_{adm}=F_{adm}\frac D2=400\cdot7.5\cdot10^{-3}=\boxed{3\ \mathrm{N\,m}}$$
> **Le fil limite** : le couple maximal transmissible en embrayage est **3 N m**, et non 59.7 N m. Le frottement n'est pas le facteur limitant.
> **2. Limiteur de couple** :
> $$C_{lim}=f\,\frac{e^{\mu\alpha}-1}{e^{\mu\alpha}}=31.7\ \mathrm{N\,mm}\cdot0.9995=\boxed{31.7\ \mathrm{N\,mm}}$$
> (source : 31.6 N mm). 59.7 N m en embrayage contre 31.7 mN m en limiteur : **un facteur 1880** pour le même ressort, selon le sens de rotation.
> **Contrôle de flexion** : $\sigma_{max}=E\,a\dfrac{D-D_i}{DD_i}=189\ \mathrm{MPa}$ (source : $189\cdot10^6$ N/m²). Inférieur aux 400 MPa (embrayage) : « le rayon de courbure est donc acceptable ».

> [!warning] Erreurs de la source : Ex 12.12
> - Le corrigé écrit, à la dernière ligne (p. 9) : « Le rayon de courbure est donc acceptable pour cette **courroie** ». Il s'agit du **fil du ressort** (courroie est un copier-coller de l'exercice 12.10).
> - Dans le calcul de $C_{frott}$, le dénominateur s'écrit $(15\cdot14.8^2)\cdot10^{-6}$. Il faut $10^{-9}$ (dimension $\mathrm{m}^3$). Le résultat final (59.46 N m) est correct.
> - Le résultat 59.46 N m est une valeur théorique ; le couple réel est limité par le fil à 3 N m. Ne pas oublier cette comparaison à l'examen.

> [!example] Ex 12.14 — Hissage de charge avec frottement (S12, p. 59, SOL_TRA p. 9-10)
> **Énoncé reconstitué** : un sac de masse $m=25$ kg ($mg=245.3$ N) est hissé par une corde passant sur une barre ou un tambour, que la meunière tient d'une main. Frottement corde-barre : $\mu=0.3$ (déduit : $F=252$ N donne $e^{\mu\alpha}=2.0276$, $\mu=\ln2.0276/(3\pi/4)=0.3000$). Angle d'enroulement initial $\alpha=3\pi/4$. Questions 1-2 : barre fixe, montée puis descente. Questions 3-4 : barre qui tourne, avec 1 tour de plus ($\alpha=11\pi/4$). Question 5 : commentaire.
> **Q1. Barre fixe, montée.** Le brin de la charge est le brin **mou** : $T_2=mg=245.3$ N.
> $$F=T_2(e^{\mu\alpha}-1)=252\ \mathrm N,\qquad T_1=T_2+F=T_2e^{\mu\alpha}=497.3\ \mathrm N\ (\approx50.7\ \mathrm{kg})$$
> Le frottement **s'additionne** au poids.
> **Q2. Barre fixe, descente (retenue).** Le brin de la charge est le brin **tendu** : $T_1=mg=245.3$ N.
> $$F=T_1\frac{e^{\mu\alpha}-1}{e^{\mu\alpha}}=124.3\ \mathrm N,\qquad T_2=T_1-F=\frac{T_1}{e^{\mu\alpha}}=120.9\ \mathrm N\ (=12.3\ \mathrm{kg})$$
> Le frottement **aide** à retenir.
> **Q3-4. Barre tournante** (même sens de rotation à la montée et à la descente) : le frottement garde le même signe dans les deux cas car la corde défile plus lentement que la surface de la barre. Le brin de la charge est le brin tendu : $T_1=mg=245.3$ N. $\alpha=\dfrac{3\pi}4+2\pi=\dfrac{11\pi}4$, $e^{\mu\alpha}=13.35$.
> $$F=T_1\frac{e^{\mu\alpha}-1}{e^{\mu\alpha}}=226.9\ \mathrm N,\qquad T_2=T_1-F=\frac{T_1}{e^{\mu\alpha}}=\boxed{18.4\ \mathrm N}\ (=1.88\ \mathrm{kg})$$
> La meunière retient 25 kg avec 1.9 kg-force, **à la montée comme à la descente**.
> **Q5. Commentaire.** Le système réduit l'effort. Il fonctionne dans les deux sens (montée et descente) en exploitant un moteur qui tourne **toujours dans le même sens**, sans embrayage, ni inverseur, ni accouplement temporaire. Inconvénients : usure de la corde et du tambour, mauvais rendement.

> [!warning] Point à vérifier : Ex 12.14 question 5
> Le corrigé dit que la force est réduite de **96 %** à la montée et de **92 %** à la descente. 96 % compare 18.4 N à 497.3 N (montée, barre fixe) : $1-18.4/497.3=96.3\,\%$. Mais 92 % compare 18.4 N au poids 245.3 N ($1-18.4/245.3=92.5\,\%$), pas à la descente barre fixe (120.9 N, soit $-84.8\,\%$). Les deux pourcentages n'ont pas la même base. Les valeurs 18.4, 497.3 et 120.9 N sont exactes.

> [!example] TE18 Ex 3 — Convoyeur à bande avec ressort anti-recul (SOL_TE18 p. 3-4)
> **Énoncé reconstitué (partiel)** : convoyeur incliné d'un angle $\theta$, rayon du tambour $R$. Des caisses de masse $m$ reposent sur la bande (18 caisses à la fois). Un ressort d'embrayage entre le tambour et un axe de blocage doit empêcher le recul en cas de coupure de courant (anti-recul). Facteur de sécurité $S=2$, tolérance $\gamma=0.01$ sur $D_i$. Les valeurs de $\theta$, $R$, $m$, $\mu_b$, $D$, $D_{i,nom}$, section du fil, $E$ et $\mu$ **ne sont pas déductibles** du corrigé.
> **Q1.** Statique d'une caisse : $f=mg\sin\theta$, $N=mg\cos\theta$. Non glissement : $f\le\mu_bN$, donc
> $$\tan\theta\le\mu_b$$
> **Q2.** Le ressort doit être enroulé dans le sens 1 (figure a). À la **montée**, le tambour tend à **desserrer** les spires : le ressort est un **limiteur de couple** et désolidarise le tambour de l'axe de blocage. Au **recul**, le tambour **resserre** les spires : le ressort est un **embrayage** et bloque.
> **Q3.** Équilibre du tambour : $M=R\,T_{bande}$ ; équilibre de la bande : $T_{bande}=18\,mg\sin\theta$. Donc
> $$M=18\,R\,m\,g\sin\theta=33.7\ \mathrm{N\,m}\quad\Rightarrow\quad R\,m\sin\theta=\frac{33.7}{18\cdot9.81}=0.191\ \mathrm{kg\,m}\ \text{(déduit)}$$
> **Q4.** Dimensionnement en embrayage : $C\ge S\,M=2M$, avec $D_i=(1+\gamma)D_{i,nom}$ (pire cas : $D_i$ le plus **grand**, couple de friction le plus faible).
> $$e^{\mu\alpha}\ge\frac{2M\,D\,D_i^2}{(D^2-D_i^2)EI}+1,\quad \alpha=2\pi n$$
> $$\boxed{n\ge\frac1{2\pi\mu}\ln\left(\frac{2M\,D\,(1+\gamma)^2D_{i,nom}^2}{\left(D^2-(1+\gamma)^2D_{i,nom}^2\right)EI}+1\right)}\quad\Rightarrow\ n\ge5\ \text{spires actives}$$
> **Q5.** Rendement du convoyeur en fonctionnement normal (le ressort glisse en limiteur) :
> $$\eta=\frac{M}{M+C_{lim,max}},\qquad D_i=(1-\gamma)D_{i,nom}\ (\text{pire cas : couple limite le plus grand})$$
> $$\eta\approx\frac{M}{M+\dfrac{D^2-(1-\gamma)^2D_{i,nom}^2}{D\,(1-\gamma)^2D_{i,nom}^2}\,EI}=98.5\,\%$$
> Très peu d'énergie est dissipée dans le ressort.
> Déductions (Complément) : $\eta=0.985$ donne $C_{lim,max}=M(1/\eta-1)=0.51$ N m, soit 1.5 % de $M$. L'embrayage doit tenir $2M=67.4$ N m : $e^{\mu\alpha}-1\ge67.4/C_{emb}$ avec $C_{emb}$ calculé à $D_i$ maximal, donc $e^{\mu\alpha}-1\gtrsim131$ et $\mu\alpha\gtrsim4.9$ (borne basse).

> [!warning] À noter : TE18 Q4 et Q5
> Les deux dimensionnements utilisent des tolérances **opposées** de $D_i$ pour le **même ressort** : $D_i$ maximal pour que l'embrayage tienne (Q4), $D_i$ minimal pour que le limiteur dissipe le moins (Q5). Ce n'est pas un oubli : les deux pires cas ne se produisent pas dans la même grandeur.

> [!example] TE26 Ex 3 — Courroie plate sans galet tendeur (SOL_TE26 p. 1-2)
> **Énoncé reconstitué** : un ventilateur offre une résistance aérodynamique (opposé à une éolienne). Deux poulies de **même diamètre** $d$, courroie plate **sans galet tendeur**, $\alpha=180^\circ=\pi$ sur chaque poulie. Une masse $m$ fixe la pré-tension totale $T_0=mg=49.05$ N (donc $m=5$ kg). $\mu=0.3$ (déduit, ci-dessous).
> **Q1.** Le ventilateur résiste : le brin de **droite** est le brin tendu ($T_1$), celui de gauche le brin mou ($T_2$).
> **Q2.** Les angles et $\mu$ sont égaux : $F$ est la même sur les deux poulies. $T_1=T_2e^{\mu\alpha}$ et $T_0=T_1+T_2$ (cas 3) :
> $$T_2=\frac{T_0}{e^{\mu\alpha}+1},\qquad F=T_2(e^{\mu\alpha}-1)=\boxed{T_0\frac{e^{\mu\alpha}-1}{e^{\mu\alpha}+1}}$$
> Numérique : $T_0=49.05$ N ; $\mu\alpha=0.3\pi=0.9425$ ; $e^{\mu\alpha}=2.566$ ; $T_2=13.75$ N ; $T_1=35.3$ N ; $F=21.54$ N.
> **Q3.** Même diamètre, donc même couple sur les deux poulies :
> $$C=\frac{F\,d}{2}=0.646\ \mathrm{N\,m}\quad(d=60\ \mathrm{mm},\ \text{déduit de }2C/F=0.0600\ \mathrm m)$$
> **Q4.** Sens opposé : le brin de **gauche** devient le brin **tendu** et celui de **droite** le brin **mou**. La somme $T_0$ restant imposée, $F$ est inchangée : $C=0.646$ N m. Avec un galet tendeur, le couple varierait fortement avec le sens (inconvénient pour un ventilateur).
> Vérification de $\mu=0.3$ : $T_2=13.75$ N à $T_0=49.05$ N donne $e^{\mu\alpha}=T_0/T_2-1=2.567$, $\mu=\ln2.567/\pi=0.300$.

> [!warning] Erreur de la source : TE26 Q4
> Le corrigé écrit : « Dans le sens de rotation opposé, le brin **gauche devient le brin mou** et le brin **droite le brin tendu** ». C'est **inversé** : à la Q1 le brin de droite est déjà le brin tendu et celui de gauche le brin mou. Après inversion, c'est le brin de **gauche qui devient tendu** et celui de droite mou. Le résultat ($C$ inchangé, 0.646 N m) est correct car $F=T_0\tanh(\mu\alpha/2)$ ne dépend pas du brin.

## Réflexes QCM

**Proportionnalités** (loi d'Euler, $F=T_2(e^{\mu\alpha}-1)$)

| Si... | Effet |
|---|---|
| $\mu\times2$ ou $\alpha\times2$ (cas 1) | $e^{\mu\alpha}-1$ augmente de façon **exponentielle**, bien plus que $\times2$ |
| $\alpha$ augmente d'un tour | $T_1/T_2$ multiplié par $e^{2\pi\mu}$ ($\times6.6$ pour $\mu=0.3$) |
| rayon de poulie $R\times2$ | $T_1/T_2$ **inchangé**, $F$ inchangée, $M=FR$ $\times2$ |
| $T_2\times2$ (cas 1) | $F\times2$ |
| $\mu\to\infty$ (cas 1 / 2 / 3) | $F\to\infty$ / $T_1$ / $T_0$ |
| inversion du sens (cas 3) | $F$ inchangée |
| inversion du sens (galet sur un brin) | passage du cas 1 au cas 2 : $F$ chute de $T(e^{\mu\alpha}-1)$ à $T(1-e^{-\mu\alpha})$ |
| $D_i\uparrow$ (embrayage) | $C\downarrow$ ; limiteur : $C_{lim}\downarrow$ aussi (mais ce qui compte est le pire cas) |
| $d\times2$ (fil rond) | $I\times16$, $C\times16$ à $D$, $D_i$ fixes ; $\sigma_{fl}\times2$ |
| passage embrayage $\to$ limiteur | $C$ divisé par $e^{\mu\alpha}$ |

**Rappels de quiz** (pas de clicker dans ces pages)

> [!question] Quelle force tangentielle peut transmettre une courroie : $T_1-T_2$ ou $T_1+T_2$ ?
> **$T_1-T_2$.** La somme n'est pas transmise (elle charge les paliers).

> [!question] Pour augmenter le couple transmissible, quels leviers ? (p. 64)
> $\mu$, $\alpha$, $T_2$, $R$. Seul $R$ ne change pas le rapport $T_1/T_2$, il agit sur le bras de levier.

> [!question] Poulie de $\alpha=210^\circ$, une autre de $180^\circ$, même $\mu$ : laquelle glisse la première ?
> **La petite ($180^\circ$)** : plus petit $\mu\alpha$.

> [!question] Quel type de pré-tension pour un limiteur précis ?
> Sur le **brin tendu** (cas 2) : $F=T_1(1-e^{-\mu\alpha})$, saturé quand $\mu\alpha$ est grand.

> [!question] Courroie trapézoïdale usée, mêmes tensions : le couple baisse. Pourquoi ?
> La courroie touche le **fond** de la gorge et non plus les flancs : l'**effet de coin** est perdu.

**Vrai / faux**
- $F_{max}$ dépend du rayon de la poulie : **faux** ($M=FR$ en dépend, $F$ non).
- $\alpha$ peut être en degrés dans $e^{\mu\alpha}$ : **faux**, radians.
- Le rendement d'une courroie dentée est supérieur à celui d'une plate : **vrai** (99 % contre 97 %).
- Une courroie dentée glisse à la limite de couple : **faux**, elle est synchrone (rupture de dents ou de câblage).
- Dans un limiteur à ressort $C_{lim}$ dépend fortement de $\mu$ : **faux** (moins de 10 % de variation de $\mu=0.1$ à $\infty$ pour 4 spires).
- Le même ressort est embrayage dans un sens et limiteur dans l'autre : **vrai**.
- La contrainte de flexion dans la courroie diminue quand la poulie est plus petite : **faux** ($\sigma_{fl}=Ea/2r$ augmente).
- Avec un galet tendeur, le couple est le même dans les deux sens : **faux**. Sans galet (somme imposée) : **vrai**.

## À mettre sur le formulaire

- Euler : $T_1=T_2e^{\mu\alpha}$ ; $F=T_1-T_2=T_2(e^{\mu\alpha}-1)=T_1\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}}$ ; $M=FR$ ; $\alpha$ en rad, **le plus petit**.
- Pré-tension : brin mou $T_2$ ; brin tendu $T_1$ ; somme $T_0$ : $F=T_0\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}+1}$, $T_2=\dfrac{T_0}{e^{\mu\alpha}+1}$.
- $\mu$ : coton/acier 0.2-0.25 ; soie 0.3 ; polyester-néoprène 0.5-0.6.
- Courroie : $\sigma_{tr}=T_1/(ab)$, $\sigma_{fl}=Ea/2r$, $\sigma_{tot}\le\sigma_{adm}$ (2 ; 3.5 ; 10 ; 200 MPa) ; flexion alternée : $\sigma_{adm}/2$.
- Trapèze : $\mu_{eff}=\mu/\sin(\beta/2)$ (Complément) ; dentée $\eta\to99\,\%$, plate $97\,\%$.
- Embrayage : $C=\dfrac{D^2-D_i^2}{DD_i^2}EI(e^{\mu\alpha}-1)$, $D_i$ **max** ($1+\gamma$).
- Limiteur : $C=\dfrac{D^2-D_i^2}{DD_i^2}EI\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}}$, $D_i$ **min** ($1-\gamma$) ; rendement $\eta=M/(M+C_{lim,max})$.
- $I_{rond}=\pi d^4/64$, $I_{rect}=bh^3/12$ ; $\alpha=2\pi n$.
- $n\ge\dfrac{1}{2\pi\mu}\ln\!\left(\dfrac{SM\,D D_i^2}{(D^2-D_i^2)EI}+1\right)$ ; $D_i=\sqrt{\dfrac{D^2EI}{CD+EI}}$.
- Fil : $M=2\dfrac{D-D_i}{DD_i}EI$ ; $\sigma_{fl}=\dfrac{dM}{2I}$ ou $\dfrac{hM}{2I}$ ; $\sigma_{tr}=\dfrac{2C}{D}\dfrac1{\text{section}}$ ($\pi d^2/4$ ou $bh$) ; $C_{adm}=\sigma_{adm}\cdot\text{section}\cdot D/2$.
- $\sigma_{adm}$ ressort (MPa) : rond 0-0.8 mm : 600 emb. / 1000 lim. ; 0.8-3 mm : 500 / 800 ; rect. 0-0.8 : 500 / 800 ; 0.8-3 : 400 / 600.

> [!warning] Pièges
> - Tension imposée sur **quel** brin : cas 1, 2 ou 3. Un mauvais choix change $F$ d'un facteur 2 à 10.
> - **Quel brin est tendu** dépend du moteur et du sens : l'inverser change le cas si la pré-tension est sur un brin physique.
> - Utiliser $\alpha$ de la grande poulie : prendre le **plus petit** angle.
> - $\alpha$ en degrés dans l'exponentielle.
> - Résultat uniquement numérique : zéro point. Donner d'abord $F=T_0(e^{\mu\alpha}-1)/(e^{\mu\alpha}+1)$.
> - Ressort : $D_i$ maximal pour l'embrayage, **minimal** pour le limiteur (rendement). Pas le même pire cas.
> - Ressort : le couple est le **plus petit** de la limite de frottement et de la limite du fil (12.12 : 3 N m, pas 59.7).
> - Section du fil : $\pi d^2/4$ (rond) et $bh$ (rectangle), pas l'inverse comme sur la slide p. 79.
> - Titres des graphes p. 60 : échangés (brin mou/tendu).
> - Arrondir $n$ au-dessus, et prendre $\mu$ minimal.
> - Coefficient de frottement du tableau : valeurs **min** pour les garanties, **max** pour les contraintes.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 12.10 | Courroie plate, deux poulies ($210^\circ$ et $180^\circ$) | Euler, plus petit angle, $\mu$ min/max, pré-tension sur brin mou puis tendu : $F_{B,min}=50.3$ N, $M_{min}=1$ N m ; cas 2 : 14.3-17.7 N | ⭐ |
| 12.11 | Embrayage à ressort n°1 | $D_i=\sqrt{D^2EI/(CD+EI)}=18.94$ mm ; $\alpha\ge\ln1000/\mu$ ; $\sigma_{max}=583.7$ MPa | normale |
| 12.12 | Embrayage à ressort n°2 | deux limites (frottement 59.5 N m, fil 3 N m), limiteur 31.6 N mm, flexion 189 MPa | ⭐ |
| 12.14 | Hissage de charge avec frottement | corde sur barre fixe ou tournante : 497.3 / 120.9 / 18.4 N | normale |
| TE18 Ex 3 | Convoyeur anti-recul | embrayage vs limiteur, $n\ge5$, $\eta=98.5\,\%$ | ⭐ (examen) |
| TE26 Ex 3 | Courroie sans galet | somme imposée, $F=21.54$ N, $C=0.646$ N m | ⭐ (examen) |

Repères d'auto-contrôle : 12.10 $F_A=66.6$ à $160.3$ N, $F_B=50.3$ à $111.7$ N ; 12.12 $C_{adm}=3$ N m ; 12.14 $T_2=18.4$ N avec $\alpha=11\pi/4$ ; TE26 $T_2=13.75$ N, $F=21.54$ N.

## Liens
- [[20_Transmissions_Rendement_Inertie_Reduite]]
- [[16_Ressorts_Oscillateurs]]
- [[22_Engrenages_Developpante]]
- [[07_Torsion]]
- [[09_Flexion_Pure_Moment_Quadratique]]
- [[_MICRO-200]]
