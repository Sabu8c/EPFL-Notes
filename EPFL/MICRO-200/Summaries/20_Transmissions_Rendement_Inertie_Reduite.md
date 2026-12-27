---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [12, 13]
source: ["Transmissions-EPFL2024.pdf", "SOL_TRA.pdf"]
tags: [transmission, rapport-de-transmission, rendement, couple-reduit, inertie-reduite, masse-reduite, plan-incline, irreversibilite, vis-ecrou, transformation-de-mouvement]
---
# 20 — Transmissions : rapport, rendement, couple et inertie réduits

> [!info] Scope
> Semaines 12-13 (Prof. Henein, Dr Thalmann), `Transmissions-EPFL2024.pdf` **p. 1-40** (partie I : transmission « boîte noire », inertie et couple réduits, irréversibilité) et **p. 80-85** (partie IV : transformation de mouvement). Numéros = **pages du PDF** (le numéro imprimé est décalé de 1).
> Série 12 (`SOL_TRA.pdf`, solutions seules) : Ex 12.1-12.5 et 12.7-12.9. Les Ex 12.6, 12.13, 12.15 (oscillateurs) sont dans [[16_Ressorts_Oscillateurs]] ; les Ex 12.10-12.12, 12.14 et les p. 59-79 (courroies, embrayage à ressort) dans [[21_Courroies_Adherence_Embrayage_Ressort]]. Les engrenages sont dans [[22_Engrenages_Developpante]].
> Prérequis : [[05_Deformation_Axiale_Thermique_Energie]] (énergie), [[07_Torsion]] (couple, $P=M\omega$).
> **Exclu de l'examen** : les accouplements (partie II, p. 41-58), non résumés ici.
> Aucune question « clicker » dans les pages couvertes. Les slides p. 32 et p. 34 sont des **pages manuscrites de Henein** (méthode complète) : elles sont recopiées en recettes numérotées plus bas.

## Intuition

> [!tip] La transmission est une boîte noire qui échange vitesse contre couple (p. 9-17)
> On ne regarde pas l'intérieur (engrenage, courroie, vis). On ne garde que deux nombres : le rapport $i$ (combien la sortie va moins vite que l'entrée) et le rendement $\eta$ (la part de l'énergie qui sort). Puissance : sortie $=\eta\times$ entrée. Si la vitesse est divisée par $i$, le couple est multiplié par $i$ (et par $\eta$ à cause des pertes).

> [!tip] « Réduire » = tout ramener sur l'arbre moteur (p. 17-19)
> Un système à un seul degré de liberté (1 DDL) avec plusieurs arbres, rapports et charges se comporte, vu du moteur, comme **un seul volant d'inertie $J_r$ qui subit un seul couple résistant $M_r$**. La règle : le modèle équivalent doit avoir **le même comportement dynamique** (Spinnler). Après réduction, l'accélération se calcule comme pour un moteur seul avec un volant.

> [!tip] Pourquoi $\eta$ au dénominateur : le moteur doit payer les pertes (p. 22, 26)
> La charge reçoit $\eta\times$ ce que le moteur envoie. Pour que la charge « voie » une certaine énergie, le moteur doit en injecter **plus** : énergie injectée $=$ énergie utile $/\eta$. Donc le moteur « sent » une charge plus lourde : $M_r=M_s/(i\eta)$ et $J_r=J/(\eta i^2)$. Un rendement mauvais rend la charge plus dure à entraîner.

> [!tip] Le carré de $i$ pour l'inertie (p. 27)
> Une inertie est de l'énergie cinétique $\tfrac12J\omega^2$. Si la charge tourne $i$ fois moins vite que le moteur, son énergie en fonction de $\omega_{moteur}$ est divisée par $i^2$. Un réducteur $i=10$ rend une charge 100 fois plus « légère » pour le moteur. Le couple, lui, ne passe que par $i$ (une seule fois).

> [!tip] Plan incliné = vis déroulée (p. 38-40)
> Pousser un bloc sur une pente avec frottement donne $T=P\tan(\theta+\rho)$ à la montée. Une vis-écrou est un plan incliné enroulé en hélice : l'angle $\theta$ est l'angle d'hélice. Si $\theta<\rho$ (frottement plus fort que la pente), la charge ne redescend jamais toute seule : c'est l'**irréversibilité**, payée par un rendement $<50\,\%$.

> [!tip] Un seul algorithme pour tous les exercices (p. 32, 34)
> Henein fournit une recette en 4 étapes (couple réduit, inertie réduite, accélération moteur, accélération des autres organes). Elle marche pour la rotation (couples, inerties) et pour la translation (forces, masses). Les 8 exercices de la série sont tous des cas de cette recette.

## Définitions & formules

### Fonctions d'une transmission (S12, p. 2-8)
Introduction historique (bicyclette : draisienne de Drais 1817, Macmillan 1839, Michaux 1861, Lawson 1876, Hirondelle 1900 à 2 chaînes) : une photo, rien à retenir. Plan du cours : I boîte noire (rapport, rendement, inertie et couple réduits, irréversibilité), II accouplements (exclu), III adhérence tangentielle (courroies, embrayages ressort), IV transformation de mouvement.

**Transmission** : « dispositif mécanique permettant de transmettre un mouvement d'un élément à un autre ». Cinq fonctions :
1. variation de vitesse ;
2. variation de force ou de couple ;
3. transformation de mouvement : rotation $\leftrightarrow$ translation, changement d'axe, continu $\leftrightarrow$ intermittent (voir p. 80-85 plus bas) ;
4. transmission d'un mouvement d'un point à un autre de l'espace : accouplements (exclu) ;
5. réversibilité ou irréversibilité.

### Rapport de transmission $i$ (S12, p. 9-13)
Boîte noire : **entrées** position angulaire $\theta_1$, vitesse angulaire $\omega_1$, travail $W_1$ ; **sorties** $\theta_2$, $\omega_2$, $W_2$ ; pertes énergétiques $Q$. Paramètres : $i$ et $\eta$.

$$\boxed{i=\frac{\omega_1}{\omega_2}=\frac{\theta_1}{\theta_2}}\qquad(1=\text{entrée},\ 2=\text{sortie})$$

| Valeur | Nom (p. 10) |
|---|---|
| $\lvert i\rvert>1$ | réducteur de vitesse ($\omega_2<\omega_1$) |
| $\lvert i\rvert<1$ | multiplicateur de vitesse |
| $\lvert i\rvert=1$ | transmission directe |
| $i<0$ | inverseur de marche |

- **Signe** : $i>0$ si les deux arbres tournent dans le **même sens**, $i<0$ en sens **opposé** (figure p. 10 : flèches $a$, $b$).
- $i$ dépend uniquement de la géométrie.
- **Engrenages** (p. 11) : $i=\dfrac{\omega_1}{\omega_2}=-\dfrac{d_2}{d_1}=-\dfrac{z_2}{z_1}$ ($z$ = nombre de dents, $d$ = diamètre primitif). Le signe $-$ vient de l'engrènement extérieur (sens inversé). Détail dans [[22_Engrenages_Developpante]].
- **Friction** (p. 12-13) : $i=-\dfrac{d_2}{d_1}$ (galets). Seul un couple relativement faible peut être transmis (adhérence). **Variateurs de vitesse à friction** (p. 13) : $i=\dfrac{d_2}{d_1}$ ou $\dfrac{d_2}{d_n}$ avec un diamètre réglable ; la slide omet le signe, qui dépend du montage.
- Référence de la slide : Clavel, *Composants de la Microtechnique* (2010).

### Rendement $\eta$ (S12, p. 14-15)
$$\boxed{\eta=\frac{P_2}{P_1}=\frac{W_2}{W_1}}\qquad Q=W_1-W_2=W_1(1-\eta)$$
- $P_1$ puissance d'entrée, $P_2$ de sortie, $Q$ énergie dissipée (frottement, chaleur). $0<\eta\le1$.
- **Transmissions en série** : le rendement total est le **produit** :
$$\boxed{\eta=\frac{W_n}{W_0}=\frac{W_n}{W_{n-1}}\cdots\frac{W_2}{W_1}\frac{W_1}{W_0}=\eta_n\cdots\eta_2\eta_1}$$
De même $i_{tot}=i_1i_2\cdots i_n$ (les $\omega$ se simplifient en cascade).

### Couple transmis (S12, p. 16-17, 21)
Puissance $P=M\omega$. Avec $P_2=\eta P_1$ :
$$M_2\omega_2=\eta M_1\omega_1\ \Rightarrow\ \boxed{M_2=\eta M_1\frac{\omega_1}{\omega_2}=\eta\,i\,M_1}$$
- $M_1$ : couple d'entrée [N m] ; $M_2$ : couple de sortie. Si $i<0$, $M_2$ est de signe opposé à $M_1$ (sens inversé).
- Réducteur ($i>1$) : le couple est **multiplié** par $i\eta$ ; multiplicateur : divisé.
- Ce $M_2$ est le couple **disponible** en sortie lorsque le flux d'énergie va de 1 vers 2.

### Couple exporté sur le bâti (S12, p. 25)
Le carter (bâti) reprend la différence entre le couple d'entrée et celui de sortie. En valeur absolue, avec $i$ pris positif :

| Cas | Couple sur le bâti ($i$ en valeur absolue) |
|---|---|
| a) $\omega_1$, $\omega_2$ de **sens opposé** : $M_1$ et $M_2$ s'additionnent (couple élevé, à éviter) | $\lvert M_{bâti}\rvert=\lvert M_2+M_1\rvert=\lvert M_1(i\eta+1)\rvert$ |
| b) même sens : ils se soustraient (couple faible, préférable) | $\lvert M_{bâti}\rvert=\lvert M_2-M_1\rvert=\lvert M_1(i\eta-1)\rvert$ |
| c) $i\gg1$ | $M_2\gg M_1$, $M_{bâti}\simeq M_2$ |
| d) $i\ll1$ | $M_2\ll M_1$, $M_{bâti}\simeq M_1$ |

Raison : l'équilibre du carter donne $\sum M=0$. Le carter reçoit $+M_1$ de l'arbre d'entrée et $-M_2$ de la sortie (la charge freine). Si les arbres tournent dans le même sens, ces deux effets se retranchent. Application : Ex 12.1.

### Inertie et couple réduits : principe (S12, p. 18-19)
- **Grandeur réduite** : grandeur qui, dans le modèle équivalent, donne le **même comportement dynamique** que le système réel (G. Spinnler, *Conception des machines*).
- Cadre : systèmes à **1 degré de liberté**. Un seul paramètre de mouvement (par exemple l'angle moteur) fixe tous les autres par les rapports $i_j$.
- Objectifs : réduire tous les couples à **un couple $M_r$** et toutes les inerties à **une inertie $J_r$**, sur l'arbre moteur ; ensuite calculer l'accélération de l'arbre moteur, celles des autres organes, et le rapport optimal.
- Exemple de la slide p. 18 : moteur ($J_m$, $M_m$) suivi de 3 transmissions ($i_1,\eta_1$), ($i_2,\eta_2$), ($i_3,\eta_3$) portant des organes ($J_1$, $M_1$), ($J_2$, $M_2$), ($J_3$, $M_3$) $\equiv$ moteur ($J_m$, $M_m$) $+$ un volant $J_r$ qui subit $M_r$. Contre-exemple automobile : courroie d'accessoires (p. 17).

### Couple réduit sur un moteur (S12, p. 20-23)
Définition : le **couple que doit fournir le moteur pour vaincre le couple $M_s$ agissant après la transmission**. Flux d'énergie : moteur $\to$ charge.

Bilan de puissance : $M_r\omega_1=\dfrac{M_s\omega_2}{\eta}$, donc
$$\boxed{M_r=\frac{M_s}{i\,\eta}}$$

> [!note] Pourquoi $\eta$ en bas
> Le moteur fournit $M_r\omega_1$. La charge ne reçoit que $\eta M_r\omega_1=M_s\omega_2$. Il faut donc $M_r=M_s\omega_2/(\eta\omega_1)=M_s/(i\eta)$. C'est l'inverse de la formule du couple transmis $M_2=\eta iM_1$ (même relation, lue de la sortie vers l'entrée).

**Chaîne à 1 DDL** (p. 22-23) : les couples $M_k$ agissent sur l'arbre qui suit la transmission $k$ ; il faut traverser $k$ transmissions pour les ramener au moteur :
$$\boxed{M_r=\frac{M_1}{i_1\eta_1}+\frac{M_2}{i_1i_2\,\eta_1\eta_2}+\frac{M_3}{i_1i_2i_3\,\eta_1\eta_2\eta_3}}$$
Chaque couple est divisé par le produit des $i$ et des $\eta$ **entre le moteur et son arbre**. Les signes sont algébriques (un couple moteur-entraînant compte négatif).

### Inertie réduite $J_r$ (S12, p. 26-28)
Définition (p. 25) : « inertie équivalente rapportée sur l'arbre moteur ».

**Idée (p. 26)** : même énergie injectée dans les deux systèmes pour que l'arbre moteur atteigne la vitesse $\omega$ :
- Modèle réduit : $E_{in}=\tfrac12J_r\omega^2$ (énergie cinétique du volant équivalent).
- Système réel : énergie qu'il faut injecter $=\dfrac{E_{cin1}}{\eta_1}+\dfrac{E_{cin2}}{\eta_1\eta_2}+\dfrac{E_{cin3}}{\eta_1\eta_2\eta_3}$.

L'organe $k$ est alimenté à travers $k$ transmissions : l'énergie cinétique qu'il stocke est multipliée par $1/\eta$ de chacune.

**Une transmission** ($J$ après la transmission, tournant à $\omega_1$ quand le moteur tourne à $\omega$ ; p. 27-28) :
$$E_{cin}=\tfrac12J\omega_1^2,\quad E_{in}=\frac{E_{cin}}{\eta}=\frac1\eta\,\frac12J\omega_1^2=\tfrac12J_r\omega^2$$
$$J_r=\frac1\eta J\left(\frac{\omega_1}{\omega}\right)^2\ \Rightarrow\ \boxed{J_r=\frac{J}{\eta\,i^2}}$$
(ici, par définition de la slide, $\omega$ = arbre moteur et $\omega_1$ = arbre de sortie : la variable $i$ vaut $\omega/\omega_1$.)

> [!note] Notation de la slide
> p. 28 : arbre moteur $\omega$, sortie $\omega_1$, $i=\omega/\omega_1$ (même définition que partout : entrée/sortie). Ne pas confondre avec l'indice 1 = entrée de la p. 10.

**Chaîne** (résultat recalculé, p. 26 pour 3 étages) :
$$J_r=\frac{J_1}{\eta_1i_1^2}+\frac{J_2}{\eta_1\eta_2\,i_1^2i_2^2}+\frac{J_3}{\eta_1\eta_2\eta_3\,i_1^2i_2^2i_3^2}$$

**Remarque (p. 28)** : si la transmission a sa propre inertie $J_T$, **on l'ajoute** : $J_r=J_T+\dfrac{J}{\eta i^2}$ (où $J_T$ est comptée côté entrée, sur l'arbre moteur).

**Inerties usuelles (p. 29)**

| Corps | $J$ |
|---|---|
| Cylindre plein (axe) de masse $m$, rayon $r$ | $\tfrac12mr^2$ |
| Anneau de faible épaisseur | $\simeq mr^2$ |
| Barre mince ($l\gg r$) tournant autour de son **extrémité** | $\simeq\dfrac{ml^2}{3}$ |

(Complément) Barre autour de son centre : $ml^2/12$ ; théorème de Huygens : $J_A=J_G+md^2$. Masse ponctuelle à distance $L$ : $mL^2$.

### Dynamique de l'arbre moteur et accélération (S12, p. 30)
Dynamique de rotation : $\sum_jM_j=\sum_iJ_i\dot\omega_i$. Sur le système réduit (moteur + volant) :
$$\boxed{M_m-M_r=(J_m+J_r)\,\dot\omega\ \Rightarrow\ \dot\omega=\frac{M_m-M_r}{J_m+J_r}}$$
- $M_m$ : couple moteur ; $M_r$ : couple réduit (charge statique) ; $J_m$ : inertie du moteur ; $J_r$ : inertie réduite (charge dynamique).
- **Attention (slide)** : « le moteur doit également entraîner sa propre inertie » : ne pas oublier $J_m$.
- $M_m-M_r$ est le couple disponible pour accélérer ; si $M_m=M_r$, vitesse constante.
- **Autres organes** : avec $i_j=\dfrac{\omega}{\omega_j}=\dfrac{\dot\omega}{\dot\omega_j}$ (rapport entre l'arbre moteur et l'organe $j$), on a $\boxed{\dot\omega_j=\dfrac{\dot\omega}{i_j}}$ ; de même pour les vitesses et les angles (cinématiquement liés).

### Rapport de transmission optimal (S12, p. 31)
Énoncé : « si le rendement est de 100 %, le rapport qui **maximise l'accélération de la charge** est celui qui donne une inertie de charge réduite sur l'arbre moteur **égale à l'inertie propre du moteur** » (démonstration : Ex 12.7).
$$\boxed{J_m=J_r=\frac{J}{i_{opt}^2}\ \Rightarrow\ i_{opt}=\sqrt{\frac{J}{J_m}}}$$
Pourquoi : trop petit $i$, le moteur est trop lent à tourner la charge (charge « lourde » vue du moteur) ; trop grand $i$, le moteur gaspille son couple à accélérer sa propre inertie. Le meilleur compromis égalise les deux inerties (adaptation d'inertie). Démonstration en méthode 4.

(Complément) Avec $\eta<1$ et sans couple résistant : $i_{opt}=\sqrt{J/(\eta J_m)}$, soit encore $J_r=J_m$ sur l'arbre moteur (vérifié avec sympy).

### Analogie rotation / translation (S12, p. 32-34)

| Rotation | Translation |
|---|---|
| Couple réduit $M_r$ | Force réduite $F_r$ |
| Inertie réduite $J_r$ | Masse réduite $m_r$ |
| Énergie cinétique $\tfrac12J_r\omega^2$ | $\tfrac12m_rv^2$ |
| $\sum_jM_j=\sum_iJ_i\dot\omega_i$ | $\sum_jF_j=\sum_im_i\dot v_i$ |

Pour une translation : $F_m-F_r=(m_m+m_r)\dot v$, avec $m_m$ masse du moteur (ou de l'organe moteur). Les vitesses se relient aux vitesses de rotation par la géométrie ($v=\omega\,\text{rayon}$, $v=\omega p/2\pi$ pour une vis de pas $p$...).

### Recette de Henein : rotation (S12, p. 32, manuscrit « S. Henein, nov 2012 »)
Voir [[Transmissions-EPFL2024.pdf#page=32|slide p. 32]]. Résumé dans l'encadré : « couple disponible pour accélérer $=M_m-M_r$, inertie totale $=J_m+J_r$, accélération $\dot\omega$ de l'arbre moteur ». La recette en 4 étapes figure dans la méthode 1 ci-dessous.

### Recette de Henein : translation (S12, p. 34, manuscrit « S. Henein, 13.3.13 »)
Voir [[Transmissions-EPFL2024.pdf#page=34|slide p. 34]]. Encadré : $F_m-F_r=(m_m+m_r)\dot v$. Recette en méthode 2. Exemple traité sur la slide : deux barres de longueurs $l$, $l'$ (levier), voir « Exemples ».

### Irréversibilité (S12, p. 37)
- Un système est **irréversible** si l'énergie ne peut y circuler que dans **un seul sens**.
- Les systèmes **vis-écrou lisses** (a) ou **vis tangente et couronne** (roue et vis sans fin) (b) peuvent présenter cette propriété (photo : vis sans fin en laiton, p. 36).
- Un mécanisme irréversible **fondé sur le frottement** a un rendement **inférieur à 0.5 dans son sens normal d'utilisation** et il est en **arc-boutement** (blocage) dans le sens opposé.

### Plan incliné : force de traction et rendement (S12, p. 38-40)
Bloc de poids $P$ sur un plan incliné d'angle $\theta$ (horizontale = référence), force de traction **horizontale** $T$ (cas $\beta=0$), frottement de Coulomb $\mu$. **Angle de frottement** $\rho=\arctan\mu$ : la réaction $R$ du plan est inclinée de $\rho$ par rapport à la normale (p. 38, $\rho_0=\arctan\mu_0$ pour le frottement statique, c'est-à-dire pour le blocage).

**Équilibre de 3 forces concourantes** $P$ (verticale), $T$ (horizontale), $R$ : $R$ fait avec la verticale l'angle $\theta+\rho$ à la montée (le frottement s'oppose au mouvement, donc incline $R$ du côté qui augmente l'angle) et $\theta-\rho$ à la descente. Le triangle des forces donne :
$$\boxed{T=P\tan(\theta+\rho)\ \text{(montée)}\qquad T=P\tan(\theta-\rho)\ \text{(descente, force de retenue)}}$$

**Rendement** (travail utile / travail fourni, sur un déplacement $s$ le long du plan ; potentiel $Ps\sin\theta$, travail de $T$ : $Ts\cos\theta$) :
$$\boxed{\eta_{mont}=\frac{\tan\theta}{\tan(\theta+\rho)}\qquad \eta_{desc}=\frac{\tan(\theta-\rho)}{\tan\theta}}$$
- Montée : l'utile est l'énergie potentielle $Ps\sin\theta$, le fourni est $Ts\cos\theta$.
- Descente : c'est la pesanteur qui fournit $Ps\sin\theta$ ; $T$ retient et le travail « utile » est celui absorbé par $T$ : $Ts\cos\theta$.
- Sans frottement ($\rho=0$) : $\eta=1$.

**Limites de réversibilité** (p. 39, manuscrit) :
$$\rho<\theta<90^\circ-\rho\quad\text{: domaine réversible}$$

```
 eta
 100%|          _ _ _ eta_max   (montee: trait plein, descente: pointille)
     |        .-'''-.
 50% |      /   |     \
     |    /     |       \
     |  /       |         \
     +--+-------+--------+---+--> theta
      0 rho  45-rho/2  90-rho 90
       irrev.  REVERSIBLE   irrev.
       bloque a la          bloque a la
       descente             montee
```

| Plage de $\theta$ | Montée | Descente | Conséquence |
|---|---|---|---|
| $\theta<\rho$ | $\eta\le\tfrac12(1-\mu^2)\le50\,\%$ | $\eta=0$ (le bloc ne descend pas seul) | irréversible, **bloque à la descente** |
| $\rho<\theta<90^\circ-\rho$ | $\eta>0$ | $\eta>0$ | **réversible** |
| $\theta>90^\circ-\rho$ | $\eta=0$ (blocage à la montée, $\theta+\rho>90^\circ$, $T\to\infty$) | $\eta\le\tfrac12(1-\mu^2)\le50\,\%$ | irréversible, **bloque à la montée** |

**Valeurs aux bornes** (recalculées avec sympy) : à $\theta=\rho$, $\eta_{mont}=\dfrac{\tan\rho}{\tan2\rho}=\dfrac{1-\mu^2}{2}=\dfrac12-\dfrac12\mu^2$ (avec $\tan2\rho=\dfrac{2\mu}{1-\mu^2}$). Pareil à $\theta=90^\circ-\rho$ en descente. Donc **à la limite de l'irréversibilité, $\eta<50\,\%$ toujours**, et d'autant plus petit que $\mu$ est grand.

**Rendement maximal** (recalculé) : en $\theta=45^\circ-\dfrac\rho2$ (pente de la courbe nulle),
$$\eta_{max}=\tan^2\!\left(45^\circ-\frac\rho2\right)=\frac{1-\sin\rho}{1+\sin\rho}$$

| $\rho$ | $\mu=\tan\rho$ | $\theta_{opt}$ | $\eta_{max}$ | $\eta(\theta=\rho)$ |
|---|---|---|---|---|
| $2^\circ$ | 0.035 | $44^\circ$ | 0.933 | 0.499 |
| $4^\circ$ | 0.070 | $43^\circ$ | 0.870 | 0.498 |
| $6^\circ$ | 0.105 | $42^\circ$ | 0.811 | 0.494 |
| $8^\circ$ | 0.141 | $41^\circ$ | 0.756 | 0.490 |
| $10^\circ$ | 0.176 | $40^\circ$ | 0.704 | 0.484 |
| $15^\circ$ | 0.268 | $37.5^\circ$ | 0.589 | 0.464 |
| $20^\circ$ | 0.364 | $35^\circ$ | 0.490 | 0.434 |
| $30^\circ$ | 0.577 | $30^\circ$ | 0.333 | 0.333 |
| $45^\circ$ | 1 | $22.5^\circ$ | 0.172 | 0 |

(Abaque de la p. 40 : courbes $\eta(\theta)$ montée pour $\rho=2$, 4, 6, 8, 10, 15, 20, 30, $45^\circ$, avec $\mu=0.03$ ; 0.07 ; 0.1 ; 0.14 ; 0.18 ; 0.27 ; 0.36 ; 0.58 ; 1. Zone grisée $\theta<\rho$ : domaine irréversible. Titre de la slide : $\eta=\dfrac{\operatorname{tg}\theta}{\operatorname{tg}(\theta+\rho)}$.) Les $\mu$ sont arrondis ($\tan2^\circ=0.035$ est écrit 0.03).

> [!note] Pourquoi un mécanisme irréversible a $\eta<50\,\%$ (Complément, p. 37)
> Raisonnement : à la montée, on fournit $W_1$, la charge gagne $W_2=\eta W_1$, les pertes valent $Q=W_1-W_2$. À la descente par le même chemin, la charge rend au plus $W_2$ et perd à nouveau environ $Q$ en frottement, donc l'énergie récupérée vaut $\approx W_2-Q=W_2(2-1/\eta)$. Elle est positive (la charge peut redescendre seule) si et seulement si $\eta>1/2$. **Si $\eta<1/2$ le frottement mange plus que la charge ne rend : blocage.** C'est approximatif (exact seulement pour des pertes identiques dans les deux sens) : sur le plan incliné $\theta=20^\circ$, $\rho=5^\circ$ donne $\eta_{desc}=0.736$ contre $2-1/\eta_{mont}=0.719$. La limite exacte reste $\theta=\rho$, où $\eta_{mont}=\tfrac12(1-\mu^2)$.

**Lien avec les vis (Complément)** : filet de vis = plan incliné enroulé, $\tan\theta=\dfrac{p}{\pi d_m}$ ($p$ pas, $d_m$ diamètre moyen). Le couple pour monter une charge axiale $F$ est $M=F\dfrac{d_m}{2}\tan(\theta+\rho)$, d'où $\eta=\dfrac{Fp}{2\pi M}=\dfrac{\tan\theta}{\tan(\theta+\rho)}$ : la même formule. Vis auto-bloquante (pas de retour sous charge) si $\theta<\rho$, donc $\eta<50\,\%$ ; une vis à billes ($\rho$ très petit) est réversible avec $\eta$ élevé (Ex 12.3, 12.4 : $M_{vis}\,2\pi=Fp/\eta_2$). Pour un filet à flancs inclinés, on remplace $\mu$ par $\mu/\cos\alpha_{flanc}$.

### Transformation de mouvement (S13, p. 80-85)
Rappel du plan (p. 2) : IV. Trois familles :

**a) Translation $\leftrightarrow$ rotation** (p. 80-83)
| Mécanisme | Fonction, propriété |
|---|---|
| **Bielle-manivelle** (p. 80) : manivelle de rayon $r$, bielle de longueur $l$, piston ; moteur à pistons (vilebrequin) | rotation continue $\leftrightarrow$ translation alternée ; course $=2r$ |
| **Came** (p. 80, 85) : profil quelconque poussant un poussoir | loi de déplacement arbitraire du poussoir |
| **Pignon-crémaillère** (p. 81) | $v=\omega\,r_{primitif}$, translation $\leftrightarrow$ rotation, réversible |
| **Vis de mouvement** (p. 81) : vis-écrou | $v=\omega p/2\pi$ ; irréversible si $\theta<\rho$ |
| **Mécanisme de Robert** (p. 82) : $A_0A=AP=PB=BB_0$, $A_0B_0=2AB$ | trajectoire de $P$ **approximativement droite** |
| **Mécanisme de Watt** (p. 82) : barres $L_1$, $L_2$, $L_3$ | trajectoire de $P$ en forme de 8 allongé, avec un tronçon quasi rectiligne |
| **Mécanisme de Scott-Russell** (p. 83) : $A_0A=AB=AP$ | le mouvement de $P$ est **parfaitement rectiligne** |

**b) Changement d'axe** (p. 83-84) : courroie avec renvoi d'angle, courroie semi-croisée (p. 83) ; engrenages (p. 84) : i. conique, ii. cylindrique gauche à denture hélicoïdale, iii. à roue et vis sans fin, iv. hypoïde ; transmission conique par friction.

**c) Mouvement continu $\leftrightarrow$ intermittent** (p. 85) : **came** ; **croix de Malte** (*Geneva drive*) : $\theta$ continu à l'entrée, $\theta'$ en marches d'escalier à la sortie (vitesse $\dot\theta'$ : impulsions séparées par des temps d'arrêt). Le graphe de la slide montre un palier tous les $2\pi/\dot\theta$. (Complément) Croix à $n$ fentes (ici $n=6$) : une rotation du doigt fait avancer la croix de $360^\circ/n$ ; le doigt est engagé pendant $180^\circ-360^\circ/n$ de la rotation d'entrée ($120^\circ$ pour $n=6$) et la croix est bloquée le reste ($240^\circ$).

(Complément) Course d'une bielle-manivelle : $x=r\cos\theta+\sqrt{l^2-r^2\sin^2\theta}$ ; deux points morts ($\theta=0,\pi$) où la vitesse du piston s'annule.

## Méthodes

> [!abstract] 1. Recette de Henein, ROTATION (p. 32) : accélérer un moteur avec charges et inerties
> Données : moteur ($J_m$, $M_m$), chaîne de transmissions ($i_k$, $\eta_k$), organes ($J_k$, $M_k$ ou masses $m$ en translation).
> 1. **Couple réduit** $M_r$ sur l'arbre moteur. Chaque charge est divisée par le produit des $i_k\eta_k$ qui la séparent du moteur.
>    Exemple de la slide : $M_r=\dfrac{M_1}{i_1\eta_1}+\dfrac{m\,g\,r}{i_1i_2\,\eta_1\eta_2}$ (charge statique : couple ou poids de la masse).
> 2. **Inertie réduite** $J_r$ sur l'arbre moteur :
>    a. $E_{cin}$ : énergie cinétique totale de **tous les organes massifs sauf le moteur** ;
>    b. $E_{in}$ : énergie que le moteur doit injecter pour atteindre $E_{cin}$ (on divise par les $\eta$ traversés) ;
>    c. relations de vitesse entre l'arbre moteur $\omega$ et les organes massifs ($\omega_j$, $v_j$) ;
>    d. définition : $\tfrac12J_r\omega^2=E_{in}$.
>    Exemple (slide) : $E_{in}=\tfrac12J_1\omega_1^2\dfrac1{\eta_1}+\tfrac12mv^2\dfrac1{\eta_1\eta_2}$ avec $\omega_1=\dfrac\omega{i_1}$, $v=\omega_2r=\dfrac{\omega}{i_1i_2}r$, d'où $J_r=\dfrac{J_1}{i_1^2\eta_1}+\dfrac{mr^2}{i_1^2i_2^2\,\eta_1\eta_2}$ (charge dynamique).
> 3. **Accélération du moteur** : $\dot\omega=\dfrac{M_m-M_r}{J_m+J_r}$ (ne pas oublier $J_m$).
> 4. **Accélération des autres organes** avec les relations du point 2c : $\dot\omega_1=\dot\omega/i_1$, $\dot v=\dot\omega\,r/(i_1i_2)$.
> Utilisée dans : Ex 12.2 (couple réduit), 12.4, 12.5, 12.8, exemple p. 35-36.

> [!abstract] 2. Recette de Henein, TRANSLATION (p. 34)
> Même schéma avec des forces et des masses ([[Transmissions-EPFL2024.pdf#page=34|slide p. 34]]) :
> 1. **Force réduite** $F_r$ sur le moteur (équilibre : $\sum M=0$ ou $\sum F=0$).
> 2. **Masse réduite** $m_r$ sur le moteur :
>    a. $E_{cin}$ du système (tous les organes sauf le moteur) ;
>    b. prendre en compte les pertes : $E_{in}$ que le moteur doit injecter pour atteindre $E_{cin}$ (dans l'exemple, $E_{in}=E_{cin}$ car rendement 100 %) ;
>    c. relations de vitesse entre le moteur et les autres organes ;
>    d. définition : $\tfrac12m_rv^2=E_{in}$.
> 3. **Accélération du moteur** : $F_m-F_r=(m_m+m_r)\dot v$.
> 4. **Accélération des autres organes** avec les relations de 2c.
> Exemple de la slide (levier) : voir « Exemples ». Utilisée dans : Ex 12.4 (chariot), 12.9 (yo-yo, système ramené à une masse).

> [!abstract] 3. Couple, couple exporté et rendement d'une chaîne (Ex 12.1, 12.2, 12.3)
> 1. Poser le sens du flux d'énergie (moteur $\to$ charge).
> 2. $i=\omega_1/\omega_2$ (**signe** : $+$ si même sens), $\eta_{tot}=\prod\eta_k$.
> 3. Charge : $M_2=\eta iM_1$ (avancer) ou $M_r=M_s/(i\eta)$ (reculer vers le moteur).
> 4. Bâti : $M_{bâti}=M_2-M_1$ (même sens) ou $M_2+M_1$ (sens opposés), en valeur absolue.
> 5. Pour un mécanisme qui convertit une rotation en translation (vis, pignon-crémaillère) : égaler le **travail sur un tour** : $M_{vis}2\pi=Fp/\eta$.

> [!abstract] 4. Rapport de transmission optimal (Ex 12.7)
> 1. Réduire le système sur l'**arbre mené B** (au lieu de A) : $J_{eq}=J+J_mi^2$, $M_{eq}=M_mi$.
> 2. Accélération de B : $a=\dfrac{M_{eq}}{J_{eq}}=\dfrac{M_mi}{J+J_mi^2}$.
> 3. Dériver : $\dfrac{da}{di}=M_m\dfrac{J-J_mi^2}{(J+J_mi^2)^2}=0\ \Rightarrow\ \boxed{i_{opt}=\sqrt{J/J_m}}$.
> 4. Remarque : sur l'arbre moteur, $J_r=J/i_{opt}^2=J_m$.
> Variante : réduire sur l'arbre moteur, $\ddot\theta_{charge}=\dot\omega/i$ ; même résultat.

> [!abstract] 5. Plan incliné, vis, irréversibilité (p. 38-40)
> 1. $\rho=\arctan\mu$ ; $\theta$ = pente (ou angle d'hélice $\tan\theta=p/\pi d_m$).
> 2. Montée : $T=P\tan(\theta+\rho)$, $\eta=\dfrac{\tan\theta}{\tan(\theta+\rho)}$ ; descente : $T=P\tan(\theta-\rho)$, $\eta=\dfrac{\tan(\theta-\rho)}{\tan\theta}$.
> 3. Réversible si $\rho<\theta<90^\circ-\rho$. Irréversible si $\theta<\rho$ (bloque à la descente, $\eta_{mont}\le\tfrac12(1-\mu^2)<50\%$).
> 4. $\eta_{max}=\dfrac{1-\sin\rho}{1+\sin\rho}$ en $\theta=45^\circ-\rho/2$.
> 5. Test « irréversible ? » : comparer $\theta$ et $\rho$, ou vérifier $\eta<0.5$.

> [!abstract] 6. Charge qui entraîne le moteur : flux inversé (Complément)
> Les slides ne traitent que le flux moteur $\to$ charge. Si la **charge** est motrice (descente d'un poids, freinage) : l'énergie traverse la transmission de 2 vers 1 et les pertes **diminuent** ce qui arrive au moteur : $\eta$ passe **au numérateur**.
> - Couple retrouvé sur l'arbre moteur : $M_r'=\dfrac{\eta M_s}{i}$ (le moteur freine avec ce couple ; $M_r'<M_s/i$).
> - Inertie : l'énergie cinétique de la charge arrive au moteur multipliée par $\eta$ : $J_r'=\dfrac{\eta J}{i^2}$ (décélération).
> - Si $\eta<50\,\%$ (système irréversible), le couple de descente est insuffisant : il faut que le moteur entraîne aussi à la descente.

## Exemples

> [!example] Exemple 1 (p. 35-36) : couple et inertie réduits sur l'arbre 1, $\eta=100\,\%$
> Énoncé : arbre moteur 1 ($\omega$), réducteur $i$, $\eta=1$ ; sur l'arbre de sortie, une roue ($J_{roue}$, rayon $r$, vitesse $\omega_{roue}$) enroule un câble qui soulève une masse $m$ à la vitesse $v$. Calculer $M_r$ et $J_r$ sur l'arbre 1.
> Solution (recette p. 32, voir [[Transmissions-EPFL2024.pdf#page=35|p. 35]] pour la figure) :
> 1. Couple statique de la charge : $M_{roue}=mgr$ ; $M_r=\dfrac{mgr}{i\eta}=\dfrac{mgr}{i}$.
> 2. $E_{cin}=\tfrac12J_{roue}\omega_{roue}^2+\tfrac12mv^2$ ; $E_{in}=E_{cin}$ ($\eta=1$) ; $\omega_{roue}=\omega/i$, $v=\omega_{roue}r=\omega r/i$.
>    $\tfrac12J_r\omega^2=\tfrac12\dfrac{\omega^2}{i^2}(J_{roue}+mr^2)\ \Rightarrow\ J_r=\dfrac{J_{roue}+mr^2}{i^2}$.
> 3. $\dot\omega=\dfrac{M_m-mgr/i}{J_m+J_r}$, puis $\dot v=\dot\omega\,r/i$.
> Remarque : $J_r$ est la somme d'une inertie réelle et d'une inertie « équivalente » à la masse ($mr^2$, masse ponctuelle au rayon $r$).

> [!example] Exemple 2 (p. 34) : translation, levier et deux masses ($\eta=100\,\%$)
> Énoncé : barres de longueurs $l$, $l'$ ; masse $m$ à la vitesse $v$ côté moteur, masse $m'$ à $v'$, deux barres d'inertie $J$ tournant à $\omega$. Un poids $P$ s'exerce à la distance $l'$. Calculer $F_r$ et $m_r$.
> Solution :
> 1. Équilibre des moments : $P\,l'=F_r\,l\ \Rightarrow\ F_r=P\,\dfrac{l'}{l}$ (charge statique).
> 2. $E_{cin}=\tfrac12mv^2+\tfrac12m'v'^2+2\cdot\tfrac12J\omega^2$ ; $E_{in}=E_{cin}$ ; $v=\omega l\Rightarrow\omega=v/l$ ; $v'=\omega l'\Rightarrow v'=v\,l'/l$ :
>    $$\boxed{m_r=m+m'\left(\frac{l'}{l}\right)^2+2J\left(\frac1l\right)^2}$$
>    (recalculé avec sympy : $m_r=m+m'l'^2/l^2+2J/l^2$.)
> 3. $\dot v=\dfrac{F_m-F_r}{m_m+m_r}$.
> 4. $\dot v'=\dot v\,\dfrac{l'}{l}$, $\dot\omega=\dot v/l$.

> [!example] Exemple 3 (Complément) : monte-charge avec réducteur, chiffré
> Données (inventées pour s'entraîner) : $i=20$, $\eta=0.9$, tambour $J_d=2\cdot10^{-3}\,\mathrm{kg\,m^2}$, rayon $r=0.04\,\mathrm m$, masse $m=5\,\mathrm{kg}$, moteur $J_m=3\cdot10^{-5}\,\mathrm{kg\,m^2}$, $M_m=0.15\,\mathrm{N\,m}$.
> Analytique : $M_r=\dfrac{mgr}{i\eta}$, $J_r=\dfrac{J_d+mr^2}{\eta i^2}$, $\dot\omega=\dfrac{M_m-M_r}{J_m+J_r}$, $a=\dfrac{\dot\omega\,r}{i}$.
> Numérique (calculé par script) : $M_r=0.109\,\mathrm{N\,m}$ ; $J_r=2.78\cdot10^{-5}\,\mathrm{kg\,m^2}$ ; $\dot\omega=710\,\mathrm{rad/s^2}$ ; $a=1.42\,\mathrm{m/s^2}$. Si on oubliait $J_m$ : $\dot\omega=1476$, soit +108 % d'erreur. En descente (flux inversé) : le poids retient avec $\eta mgr/i=0.088\,\mathrm{N\,m}$.

> [!example] Ex 12.1 : moment sur le bâti d'un réducteur
> Énoncé (données reconstituées) : $M_1=0.1\,\mathrm{N\,m}$, $\omega_1=500$, $\omega_2=100$ (même unité), $\eta=0.95$ ; $M_{bâti}$ si les arbres tournent dans le même sens, puis en sens opposé.
> Analytique : $i=\omega_1/\omega_2$ ; $M_2=M_1i\eta$ ; $M_{bâti}=M_2-M_1=M_1(i\eta-1)$ (même sens), $M_2+M_1=M_1(i\eta+1)$ (sens opposés).
> Numérique : $i=5$ ; $M_2=0.1\cdot5\cdot0.95=0.475\,\mathrm{N\,m}$ ; $M_{bâti}=0.375\,\mathrm{N\,m}$ ; opposés : $0.575\,\mathrm{N\,m}$. (recalculé)

> [!example] Ex 12.2 : couple réduit d'un bras oscillant
> Énoncé (reconstitué) : masse $m$ au bout d'un bras de longueur $L$ (arbre de sortie d'un réducteur $i$, $\eta$) ; $M_r$ sur le moteur.
> Solution : la masse produit sur l'arbre de sortie un couple résistant $M=mgL$ (bras de masse négligée). Le moteur doit vaincre ce couple :
> $$M_r=\frac{M}{i\eta}=\frac{m\,g\,L}{i\,\eta}$$

> [!example] Ex 12.3 : couple réduit via une vis à billes
> Énoncé (reconstitué) : moteur $\to$ réducteur ($i$, $\eta_1$) $\to$ vis à billes de pas $p$ ($\eta_2$) qui pousse une charge axiale $F$ ; trouver $M_r$.
> Solution : travail de la vis sur un tour $=$ travail de $F$ sur un pas, avec les pertes de la vis : $M_{vis}\cdot2\pi=\dfrac{Fp}{\eta_2}$.
> $$M_{vis}=\frac{Fp}{2\pi\eta_2}\ ,\qquad \boxed{M_r=\frac{M_{vis}}{i\,\eta_1}=\frac{F\,p}{2\pi\,i\,\eta_1\eta_2}}$$
> Dimension : $Fp$ en N m, $2\pi$ sans unité, donc $M_r$ en N m : cohérent.

> [!example] Ex 12.4 : accélération d'un chariot entraîné par une vis à billes
> Énoncé (reconstitué) : moteur ($J_m$, $M_m$, $\omega$) $\to$ réducteur ($i$, $\eta_1$) $\to$ vis (masse $m_1$, rayon $r$, cylindre plein, $\omega_1=\omega/i$) $\to$ chariot de masse $m_2$ à la vitesse $v$ (pas $p$, $\eta_2$), force résistante $F$.
> Solution :
> 1. $M_r=\dfrac{F\,p}{2\pi\,i\,\eta_1\eta_2}$.
> 2. $E_{cin}=\tfrac12\dfrac{m_1r^2}{2}\omega_1^2+\tfrac12m_2v^2$ ; $E_{inj}=\dfrac{1}{\eta_1}\tfrac12\dfrac{m_1r^2}{2}\omega_1^2+\dfrac{1}{\eta_1\eta_2}\tfrac12m_2v^2$ ; $\omega_1=\omega/i$ ; $v=\dfrac{\omega_1p}{2\pi}=\dfrac{\omega p}{2\pi i}$ (« temps pour 1 tour = temps pour 1 pas »).
>    $$J_r=\frac{m_1r^2}{2\,\eta_1\,i^2}+\frac{m_2\,p^2}{4\pi^2\,i^2\,\eta_1\eta_2}$$
>    (recalculé avec sympy : $(2\pi^2\eta_2m_1r^2+m_2p^2)/(4\pi^2\eta_1\eta_2i^2)$.)
> 3. $\dot\omega=\dfrac{M_m-M_r}{J_m+J_r}$ et $\boxed{\dot v=\dfrac{M_m-M_r}{J_m+J_r}\cdot\dfrac{p}{2\pi i}}$.
> Attention : la masse $m_1$ de la vis n'est derrière que $\eta_1$, le chariot derrière $\eta_1\eta_2$.

> [!example] Ex 12.5 : accélération d'un bras oscillant
> Énoncé (reconstitué) : bras de masse $m_{bras}$ et longueur $L$ (barre mince autour de son extrémité), masse $m$ à son extrémité, réducteur ($i$, $\eta$) ; moteur $J_m$, $M_m$ ; accélération linéaire $\dot v$ de la masse.
> Solution :
> 1. Couple en sortie : $M=mgL+m_{bras}g\dfrac L2$ (poids du bras en son centre) ; $M_r=\dfrac{M}{i\eta}=\dfrac{gL}{i\eta}\left(m+\dfrac{m_{bras}}2\right)$.
> 2. Inertie en sortie : $J=\tfrac13m_{bras}L^2+mL^2$ ; $\tfrac12J_r\omega^2=\tfrac12J\omega_1^2\dfrac1\eta$ avec $\omega_1=\omega/i$ : $J_r=\dfrac{J}{\eta i^2}$.
> 3. $M_m-M_r=(J_m+J_r)\dot\omega$ ; $\dot v=\dot\omega_1L=\dfrac{\dot\omega}{i}L\ \Rightarrow\ \dot\omega=\dfrac{\dot v\,i}{L}$ :
>    $$M_m=(J_m+J_r)\frac{i}{L}\dot v+M_r$$
> Numérique : le corrigé donne $M_r=0.26\,\mathrm{N\,m}$, $J_r=4.52\cdot10^{-4}\,\mathrm{kg\,m^2}$, $M_m=0.75\,\mathrm{N\,m}$ ; les données ne sont pas reconstituables sans énoncé.

> [!example] Ex 12.7 : rapport de transmission optimal
> Énoncé (reconstitué) : moteur ($J_m$, $M_m$) $\to$ réducteur $i$ ($\eta=100\,\%$) $\to$ charge $J$. Trouver $i_{opt}$ qui maximise l'accélération de la charge.
> Solution : voir méthode 4. $a=\dfrac{M_mi}{J+J_mi^2}$, $\dfrac{da}{di}=0\ \Rightarrow\ i_{opt}=\sqrt{J/J_m}$ (recalculé avec sympy). Donc $J_r=J/i_{opt}^2=J_m$.
> Accélération maximale (Complément) : $a_{max}=\dfrac{M_m}{2\sqrt{JJ_m}}$.

> [!example] Ex 12.8 : accélération d'un cycliste
> Énoncé (reconstitué) : cycliste de masse $m$ montant une pente $\alpha$, roues de rayon $r$ et d'inertie $J$ (2 roues), rapport pédalier $\to$ roue $i$, rendement $\eta$ ; couple $M_m$ aux pédales ($J_m\approx0$).
> Solution :
> 1. Travail sur un tour de pédale $=$ travail à vaincre sur le chemin parcouru : $M_r\cdot2\pi=\dfrac1\eta\left(mg\sin\alpha\cdot\dfrac{2\pi}{i}r\right)\ \Rightarrow\ \boxed{M_r=\dfrac{mg\sin\alpha\,r}{i\,\eta}}$.
> 2. $E_{cin}=\tfrac12mv^2+2\cdot\tfrac12J\omega_{roue}^2$ ; $E_{inj}=E_{cin}/\eta$ ; $\omega_{roue}=\omega/i$ ; $v=\omega_{roue}r=\omega r/i$ :
>    $$\boxed{J_r=\frac{1}{\eta i^2}\left(mr^2+2J\right)}$$
> 3. $\dot\omega=\dfrac{M_m-M_r}{J_r}$ ; $a=\dot v=\dfrac{\dot\omega r}{i}=\dfrac{(M_m-M_r)\,r}{J_r\,i}$.
> Numérique (corrigé) : $M_r=40.37\,\mathrm{N\,m}$, $J_r=23.93\,\mathrm{kg\,m^2}$, $a=0.201\,\mathrm{m/s^2}$ ; données non reconstituables.

> [!example] Ex 12.9 : yo-yo et masse réduite (priorité)
> Énoncé (reconstitué) : yo-yo de masse $m$, inertie $J$, rayon d'enroulement $r$, rendement $\eta$ ; chute retenue par son fil sur la hauteur $h$ puis remontée.
> 1. **Accélération retenue** : on le ramène à une masse $m_r$ en translation qui aurait la même énergie : $\tfrac12m_rv^2=\dfrac1\eta\left(\tfrac12mv^2+\tfrac12J\omega^2\right)$ avec $\omega=v/r$ :
>    $$\boxed{m_r=\frac1\eta\left(m+\frac J{r^2}\right)},\qquad a=\frac{P}{m_r}=\frac{m\,g\,\eta}{m+J/r^2}$$
>    Corrigé : $m_r=3.667\,\mathrm{kg}$, $a=0.4013\,\mathrm{m/s^2}$.
> 2. **Durée de chute** : retenu $t_h=\sqrt{2h/a}$ ; libre $t_{hl}=\sqrt{2h/g}$ ; rapport $t_h/t_{hl}=\sqrt{g/a}=4.94\approx5$. Corrigé : $t_h=2.232\,\mathrm s$, $t_{hl}=0.452\,\mathrm s$ ("5 fois" plus long).
>    Données déduites des résultats (recalculées) : $h\approx1.0\,\mathrm m$ ; $m=a\,m_r/g\approx0.15\,\mathrm{kg}$ ; $\eta$ et $J$ ne sont pas séparables : $J/r^2=3.667\,\eta-0.15$.
> 3. **Hauteur de remontée** : à la descente $E_{cin}=\eta\,mgh$ ; à la remontée, avec le même rendement, $\eta E_{cin}=mgh_1$ :
>    $$\boxed{h_1=h\,\eta^2},\qquad h_i=h\,\eta^{2i}\ (i\text{-ème alternance})$$

> [!example] Table des transformations de mouvement (p. 80-85)
> Voir le tableau dans « Transformation de mouvement ». À savoir pour l'examen : bielle-manivelle, came, croix de Malte, Robert (rectiligne approché), Scott-Russell (rectiligne exact), pignon-crémaillère, vis de mouvement.

## Réflexes QCM

| Si... | alors... |
|---|---|
| $i\times2$ (réducteur) | $M_2\times2$, $\omega_2/2$, $J_r\div4$, $M_r\div2$ |
| $\eta$ baisse (pertes) | $M_2$ baisse, mais $M_r$ et $J_r$ **augmentent** (le moteur doit payer les pertes) |
| 2 étages en série | $i=i_1i_2$, $\eta=\eta_1\eta_2$, $J_r$ : $\eta$ des deux, $i^2$ des deux |
| Même sens des arbres | $i>0$, $M_{bâti}=\lvert M_2-M_1\rvert$ (faible) |
| Sens opposés | $i<0$, $M_{bâti}=M_2+M_1$ (élevé) |
| Charge $J$ à l'arbre de sortie | $J_r=J/(\eta i^2)$ |
| Charge $M_s$ à l'arbre de sortie | $M_r=M_s/(i\eta)$ |
| Masse $m$ à vitesse $v$, arbre moteur $\omega$ | $J_{r,m}=\dfrac{m}{\eta}\left(\dfrac v\omega\right)^2$ |
| Rendement série | produit, jamais somme |
| $\eta_{mont}$ plan incliné | $\dfrac{\tan\theta}{\tan(\theta+\rho)}$ (< 1) |

> [!question] Quel est le couple de sortie ?
> $i=\omega_1/\omega_2$, $\eta$, couple d'entrée $M_1$. **Réponse** : $M_2=\eta\,i\,M_1$ (puissance : $M_2\omega_2=\eta M_1\omega_1$).

> [!question] Un réducteur de rendement $\eta<1$ : le moteur doit-il fournir plus ou moins que $M_s/i$ ?
> **Plus** : $M_r=M_s/(i\eta)>M_s/i$. Une partie du couple est perdue en frottement.

> [!question] Rapport qui maximise l'accélération de la charge (rendement 100 %) ?
> $i_{opt}=\sqrt{J/J_m}$, c'est-à-dire $J_r=J_m$.

> [!question] Un mécanisme est irréversible. Son rendement dans le sens normal est-il supérieur ou inférieur à 50 % ?
> **Inférieur** (p. 37). À $\theta=\rho$, $\eta=\tfrac12(1-\mu^2)$.

> [!question] Quand une vis-écrou à filet de frottement $\mu$ est-elle auto-bloquante ?
> Si l'angle d'hélice est inférieur à l'angle de frottement : $\theta<\rho=\arctan\mu$.

**Vrai / faux**
- $i<0$ signifie que les arbres tournent en sens opposé : vrai ; $\lvert i\rvert<1$ : réducteur : **faux** (multiplicateur).
- $\eta$ total d'une chaîne est la somme des $\eta_k$ : **faux** (produit).
- $J_r=J/(\eta i^2)$ : vrai ; $M_r=M_s/(i\eta)$ : vrai.
- $\dot\omega=(M_m-M_r)/J_r$ : **faux**, il faut $J_m+J_r$.
- $\eta_{mont}$ et $\eta_{desc}$ du plan incliné sont toujours égaux : **faux**.
- Un mécanisme irréversible peut avoir $\eta=80\,\%$ : **faux** (frottement : $<50\,\%$).
- La croix de Malte transforme un mouvement continu en intermittent : vrai.
- Le mécanisme de Scott-Russell donne une trajectoire parfaitement rectiligne, Robert une trajectoire approchée : vrai.

## À mettre sur le formulaire

- $i=\dfrac{\omega_1}{\omega_2}$ ($>0$ même sens) ; engrenage $i=-\dfrac{z_2}{z_1}$ ; série : $\eta=\prod\eta_k$, $i=\prod i_k$
- $\eta=\dfrac{P_2}{P_1}=\dfrac{W_2}{W_1}$ ; $Q=W_1(1-\eta)$
- $M_2=\eta\,i\,M_1$ ; $M_{bâti}=M_2\mp M_1$ (même sens $-$, opposé $+$)
- $M_r=\dfrac{M_s}{i\eta}$ ; chaîne : $M_r=\sum_k\dfrac{M_k}{\prod_{j\le k}i_j\eta_j}$
- $J_r=\dfrac{J}{\eta i^2}$ ; chaîne : $J_r=\sum_k\dfrac{J_k}{\prod_{j\le k}\eta_ji_j^2}$ ; $E_{in}=E_{cin}/\eta=\tfrac12J_r\omega^2$
- $\dot\omega=\dfrac{M_m-M_r}{J_m+J_r}$ ; $\dot\omega_j=\dot\omega/i_j$
- Translation : $m_r$ de $\tfrac12m_rv^2=E_{in}$ ; $\dot v=\dfrac{F_m-F_r}{m_m+m_r}$
- Vis : $M_{vis}2\pi=Fp/\eta$
- $i_{opt}=\sqrt{J/J_m}$ ($J_r=J_m$)
- $J_{cyl}=\tfrac12mr^2$ ; anneau $mr^2$ ; barre/extrémité $ml^2/3$
- Plan incliné : $\rho=\arctan\mu$ ; $T=P\tan(\theta\pm\rho)$ ; $\eta_{mont}=\dfrac{\tan\theta}{\tan(\theta+\rho)}$ ; $\eta_{desc}=\dfrac{\tan(\theta-\rho)}{\tan\theta}$ ; réversible si $\rho<\theta<90^\circ-\rho$ ; $\eta_{max}=\dfrac{1-\sin\rho}{1+\sin\rho}$

> [!warning] Pièges
> - **Oublier $J_m$** dans $\dot\omega=(M_m-M_r)/(J_m+J_r)$ (slide p. 30 le souligne).
> - **$i^2$ pour l'inertie, $i$ pour le couple** ; mettre $\eta$ **en bas** (flux moteur $\to$ charge).
> - **Définition de $i$** : entrée/sortie ($\omega_1/\omega_2$). Sur la p. 28, $\omega$ = moteur et $\omega_1$ = sortie, donc $i=\omega/\omega_1$ : même idée, indices décalés. Écrire clairement quel arbre est quoi.
> - Les énergies cinétiques sont divisées par **tous les $\eta$ entre le moteur et l'organe** (pas par le seul $\eta$ de la dernière transmission).
> - Le $\eta$ de la **vis** s'applique à la partie translation, pas au réducteur (Ex 12.4).
> - Signe de $i$ : en sens opposé, $i<0$ ; le bâti additionne alors $M_1$ et $M_2$.
> - Plan incliné : le rendement à la descente n'est pas celui à la montée ; $\eta_{desc}=0$ si $\theta<\rho$ (pas négatif).
> - Corrigé Ex 12.9 : il écrit $E_{cin}=\tfrac12m_rv^2=\dfrac1\eta(\dots)$ : c'est l'**énergie injectée**, pas l'énergie cinétique réelle (étiquette ambiguë dans le corrigé).
> - Les accouplements (p. 41-58) ne sont **pas** à l'examen.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 12.1 | Moment sur le bâti d'un réducteur | $i$, $M_2=\eta iM_1$, bâti : même sens $0.375\,\mathrm{N\,m}$, opposé $0.575\,\mathrm{N\,m}$ | normale |
| 12.2 | Moment réduit d'un bras oscillant | $M_r=mgL/(i\eta)$ | normale |
| 12.3 | Moment réduit via vis à billes | $M_r=Fp/(2\pi i\eta_1\eta_2)$, travail sur un tour | normale |
| 12.4 | Accélération d'un chariot avec vis à billes | $J_r$ à 2 rendements, $\dot v=\dfrac{M_m-M_r}{J_m+J_r}\dfrac p{2\pi i}$ | ⭐ |
| 12.5 | Accélération d'un bras oscillant | recette complète rotation, $J=\tfrac13m_{bras}L^2+mL^2$ | normale |
| 12.7 | Rapport de transmission optimal | $i_{opt}=\sqrt{J/J_m}$ par dérivée | normale |
| 12.8 | Accélération d'un cycliste | $M_r=\dfrac{mg\sin\alpha\,r}{i\eta}$, $J_r=\dfrac{mr^2+2J}{\eta i^2}$ | normale |
| 12.9 | Yo-yo, masse réduite | $m_r=(m+J/r^2)/\eta$, $h_1=h\eta^2$ | ⭐ |

Remarque : les solutions n'ont pas d'énoncé ; ceux ci-dessus sont reconstitués. Les Ex 12.6, 12.13, 12.15 sont dans [[16_Ressorts_Oscillateurs]], les Ex 12.10-12.12 et 12.14 dans [[21_Courroies_Adherence_Embrayage_Ressort]].

## Liens
- [[16_Ressorts_Oscillateurs]] (masse réduite et raideur équivalente : Ex 12.6, 12.13, 12.15)
- [[21_Courroies_Adherence_Embrayage_Ressort]] (courroies, embrayage à ressort, p. 59-79)
- [[22_Engrenages_Developpante]] (le rapport $i=-z_2/z_1$ en détail)
- [[07_Torsion]] ($P=M\omega$, arbres)
- [[_MICRO-200]]
