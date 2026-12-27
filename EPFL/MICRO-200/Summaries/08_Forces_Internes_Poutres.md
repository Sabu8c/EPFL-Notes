---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [6]
source: ["2026_Semaine6a_poutres1_versiionafterclass.pdf", "2026_Semaine6b_poutres2_versionafterclass.pdf", "2026_Series6a_Solutions.pdf"]
tags: [poutres, forces-internes, effort-normal, effort-tranchant, moment-flechissant, methode-des-sections, methode-differentielle, charge-repartie, diagramme-V-M]
---
# 08 — Forces internes dans les poutres : N(x), V(x), M(x)

> [!info] Scope
> Semaine 6 (13.10 et 15.10). Deux decks : **S6a** (p. 1-52, « Semaine 6a », méthode des sections) et **S6b** (p. 1-38, « Semaine 6b », méthode différentielle et forces distribuées). Les numéros sont les **pages du PDF** (le numéro imprimé sur la slide est parfois décalé).
> Série 6a : 6a.1 à 6a.6 (6a.4a et 6a.6 sont marqués OPTIONNEL dans la série). Pas d'examen ni de quiz rattaché à cette note, mais tout le reste du cours sur les poutres (flexion, flèche, hyperstatique, flambage) en dépend : [[09_Flexion_Pure_Moment_Quadratique]], [[11_Fleche_Des_Poutres]], [[13_Poutres_Hyperstatiques]].
> Prérequis : [[01_Statique_Diagrammes_Des_Forces]] (diagramme des forces, réactions), [[02_Contraintes_Deformations_1D]] ($N\to\sigma$), [[07_Torsion]] (même idée de coupe, mais ici **pas de torsion** : S6a p. 7).
> Exclusions : aucune dans ces slides. Hypothèse du chapitre : **la poutre ne se déforme pas** (S6a p. 17, S6b p. 3 et 38). On calcule seulement ce qui se transmet à travers une section.

## Intuition

> [!tip] Couper = remplacer le voisin par ce qu'il transmet
> Imagine que tu scies la poutre en deux. Pour que chaque morceau reste en équilibre, la section sciée doit recevoir de l'autre morceau une **force le long de la poutre** ($N$), une **force transversale** ($V$) et un **moment** ($M$). Ces trois grandeurs sont les forces internes : elles se trouvent avec $\Sigma F=0$ et $\Sigma M=0$ sur **un** morceau (S6a p. 19-20).

> [!tip] Qui fait quoi
> $N$ tire ou comprime (comme une barre, semaine 2). $V$ cisaille la poutre (les deux morceaux glissent l'un sur l'autre). $M$ plie la poutre : il tend les fibres d'un côté et comprime celles de l'autre. $M$ servira à calculer la contrainte $\sigma_x$ (semaine 7) et la flèche $w=\iint M/(EI)$ (semaine 8) : c'est la grandeur qui compte le plus (S6a p. 18, S6b p. 37).

> [!tip] Le diagramme de $V$ « suit » la charge, celui de $M$ « suit » $V$
> $V$ est l'opposé de l'aire sous $q$, $M$ est l'aire sous $V$. Donc : pas de charge $\Rightarrow$ $V$ constant, $M$ affine. Charge uniforme $\Rightarrow$ $V$ affine, $M$ parabolique. Quand $V$ change de signe, $M$ passe par un extremum (sommet de la bosse). Ce réflexe permet de **vérifier** un résultat en 10 secondes et de répondre aux QCM sans calcul.

> [!tip] Une force ponctuelle fait « claquer » V, un couple fait « claquer » M
> Une force ponctuelle de $F$ vers le bas fait chuter $V$ de $F$ (saut) : $M$ reste continu mais change de pente (cassure). Un couple appliqué fait sauter $M$ de sa valeur, sans toucher à $V$. Les appuis sont des forces ponctuelles : ils font sauter $V$ de la réaction (S6b p. 9, 13-14).

> [!tip] Les conditions aux bords sont le contrôle gratuit
> En $x=0$ et $x=L$, $V$ et $M$ doivent redonner exactement les réactions et les couples appliqués (S6a p. 36-37). Si ce n'est pas le cas, il y a une erreur de signe ou de réaction : on la voit avant de rendre la copie.

> [!tip] Couper avant de simplifier
> On peut remplacer une charge répartie par sa résultante pour calculer les **réactions** (système complet), jamais après avoir coupé. Après la coupe, seule la partie de charge qui est sur le morceau isolé compte, avec **son** centre de force (S6b p. 20-23).

## Définitions & formules

### Cadre et hypothèses du chapitre (S6a, p. 1-16)
- Programme semaines 6-10 : forces internes $N,V,M$ (semaine 6), $\varepsilon_x(y)$ et $\sigma_x(y)$ en flexion pure (7), poutres chargées axialement et composites (7), flèche (8), poutres hyperstatiques (9), flambage (9-10) (S6a p. 2, 5-6). Sur la slide p. 6 : guidage flexible, poutre statiquement indéterminée, flambage.
- **Poutre** = élément structurel dont une dimension (la longueur, selon $x$) est bien plus grande que les deux autres. Dimensionnée surtout pour résister en **flexion** (*bending*). Elle subit des forces perpendiculaires, des forces axiales et des moments externes de flexion. La **flèche** (*deflection*) est $w(x)$. Contraintes et déformations $\sigma_x(x,y)$, $\varepsilon_x(x,y)$ (p. 9).
- Cas **2D** seulement. Axe $x$ le long de la poutre, $y$ vers le haut (flèche selon $y$), $z$ sortant de la page : les moments sont portés par $z$ (p. 10). 
- Objectifs de la suite : 1) les contraintes (surtout le maximum, pour savoir si la poutre casse), 2) la flèche.
- **Objectifs d'apprentissage** (S6a p. 18, S6b p. 4 et 19) : savoir calculer $N(x),V(x),M(x)$ en 2D par la méthode des sections ; utiliser les conditions aux supports ou aux bords pour vérifier la cohérence ; maîtriser la méthode différentielle et les constantes d'intégration ; vérifier continuité et discontinuité de $V$ et $M$ ; savoir « couper » avec des forces distribuées. Utilité : prédire la déformation (flèche $=\iint M$) et savoir si la poutre casse (marge de sécurité).
- Fin du chapitre (S6b p. 38) : « ces calculs étaient pour une poutre non déformée » ; comment $\sigma$ et $\varepsilon$ dépendent de $x$ et $y$ : réponse en semaine 7.
- **Pas de torsion** dans les semaines 6-10 (p. 7) : traction/compression et flexion oui, torsion non.
- **Symétrie de la section** (p. 11) : charge selon $y$, section vue dans le plan $yz$. Les sections a) trapèze symétrique et b) profilé en I sont symétriques par rapport à $y$ : on les étudiera. La section c) (rectangle incliné) est **non symétrique par rapport à $y$** : charge et flèche ne sont plus coplanaires. La slide : « nous n'allons étudier pour le moment que les cas a) et b) ».
- Applications citées (une ligne chacune) : construction (poutres d'acier, p. 8, 12), microsystèmes = poutres micro-usinées (pointe AFM, micro-préhenseur, gyroscope, résonateur, oscillateur de montre Zenith, p. 3, 13), robotique (delta, Festo, p. 14), biomécanique (leviers du corps, p. 15-16).
- « Poutres magiques sans masse » : on néglige la masse de la poutre sauf indication (p. 19). On néglige aussi la dépendance en $y$ des forces internes (elle viendra en semaine 7).

### Forces internes en 2D et en 3D (S6a, p. 19-21)
Une coupe virtuelle à l'abscisse $x$ fait apparaître sur chaque face de la coupe :

| Grandeur | Nom | Rôle |
|---|---|---|
| $N(x)$ | force axiale de traction (*normal force*) | le long de $x$, normale à la coupe |
| $V(x)$ | force de cisaillement / effort tranchant (*shear force*) | selon $y$, dans le plan de la coupe |
| $M(x)$ | moment de flexion (*bending moment*), noté $M_z(x)$ | autour de $z$ |

- La coupe laisse **deux faces** : celle du morceau de gauche et celle du morceau de droite. Principe d'**action-réaction** : forces et moments ont la **même norme et des sens opposés** sur les deux faces. Si on recolle les deux morceaux, ils s'annulent (p. 20).
- En 3D (p. 21) : 3 forces ($N$, $V_y$, $V_z$) et 3 moments ($T$, $M_y$, $M_z$). On reste en 2D : $N$, $V=V_y$, $M=M_z$.
- Pourquoi une convention (p. 22) : interpréter facilement ($N>0$ = traction), obtenir le bon signe dans les relations différentielles entre $q$, $V$, $M$, et avoir une méthode systématique.

### Convention de signes des forces internes (S6a, p. 23-25)
Les **réactions** aux appuis se dessinent dans le sens qu'on veut (ou selon l'intuition). Les **forces internes** respectent **toujours** la convention suivante :

1. **$N$** : positif si c'est une traction, c'est-à-dire si la flèche **sort de la face** de chaque coupe.
2. **$V$** : positif s'il crée une rotation **horaire** de l'élément : **vers le bas sur la face du morceau de gauche, vers le haut sur la face du morceau de droite**.
3. **$M$** : positif s'il crée une forme **concave vers le haut** (« sourire »), c'est-à-dire fibres du **bas en traction**, fibres du haut en compression. Sur le morceau de gauche il tourne dans le sens antihoraire, sur celui de droite dans le sens horaire (la slide p. 23 écrit « + à gauche, - à droite » pour ces deux sens).

```
        morceau de GAUCHE        coupe        morceau de DROITE
                                   |
                            M  ↺   |   ↻  M          M > 0 : concave vers le haut
        ───────────────────────────┤├───────────────────────────
                          N →      |      ← N          N > 0 : traction (flèches sortent)
                                   |
                              V ↓  |  ↑ V              V > 0 : bas à gauche, haut à droite
                                   |                          (couple de V = rotation horaire)
```

- Moyen mnémotechnique pour $M$ : une poutre qui fait le « sourire » a les fibres du bas allongées $\Rightarrow$ $M>0$. Un moment positif sur la face de **gauche** (antihoraire) tire le bas vers la droite, hors du morceau (traction en bas).
- Si la réponse sort **négative**, la force réelle est de sens opposé à celui dessiné : ce n'est pas une erreur.
- Choisir le sens des forces internes **une fois** et le garder pour tous les morceaux de **gauche** ; les morceaux de **droite** reçoivent le sens opposé (S6a série, p. 3).
- Quand on choisit une direction pour une force sur un côté de la coupe, on n'a plus le choix de l'autre côté (action-réaction, p. 23).

### Valeurs de $V$, $M$, $N$ aux extrémités et aux appuis (S6a, p. 23-25, 36-37)
Lecture directe sur un morceau de **gauche** (équilibre du morceau $[0,x]$, forces vers le haut $>0$, $M_{ccw}$ = couple extérieur antihoraire) :

$$\boxed{N(x)=-\sum F_x},\qquad \boxed{V(x)=\sum F_{y,\uparrow}},\qquad \boxed{M(x)=\sum F_{y,\uparrow}\,(x-x_i)-\sum M_{ccw}}$$

Sur un morceau de **droite** (équilibre du morceau $[x,L]$) :

$$N(x)=+\sum F_x,\qquad V(x)=-\sum F_{y,\uparrow},\qquad M(x)=\sum F_{y,\uparrow}\,(x_i-x)+\sum M_{ccw}$$

(Une charge répartie $q$ vers le bas sur le morceau compte comme $F_{y,\uparrow}=-q\,du$ en $x_i=u$.) Ces formules sont de la **statique** : elles redonnent tous les exemples de la note (vérifié sur 6 kN/9 kN·m : $V_2=5-6=-1$ kN, $M_2=5x-6(x-3)=18-x$).

Conséquences aux **bords** de la poutre (extrémité libre de charge, ou avec appui) :

| Extrémité | Gauche ($x=0^+$) | Droite ($x=L^-$) |
|---|---|---|
| Libre, sans charge | $V=0$, $M=0$, $N=0$ | $V=0$, $M=0$, $N=0$ |
| Force ponctuelle appliquée $F_\uparrow$ au bout | $V(0^+)=+F_\uparrow$, $M(0^+)=0$ | $V(L^-)=-F_\uparrow$, $M(L^-)=0$ |
| Couple appliqué antihoraire $M_e$ au bout | $M(0^+)=-M_e$ | $M(L^-)=+M_e$ |
| Pivot ou appui simple (réaction $R_\uparrow$, pas de couple) | $V(0^+)=R_\uparrow$, $M(0)=0$ | $V(L^-)=-R_\uparrow$, $M(L)=0$ |
| Encastrement (réaction $R_\uparrow$, couple $M_A$ antihoraire) | $V(0^+)=R_\uparrow$, $M(0^+)=-M_A$ | $V(L^-)=-R_\uparrow$, $M(L^-)=+M_A$ |

- $N(0^+)=-A_x$ ($A_x$ dirigé vers $+x$), $N(L^-)=+B_x$.
- Sur l'exemple de la slide : $V_1(0)=A_y$, $V_2(9)=-D_y$, $M_1(0)=0$, $M_2(9)=M_D=9$ kN·m (S6a p. 37).
- Sur un **appui intérieur** : $V$ saute de $+R_\uparrow$, $M$ reste continu et vaut ce qu'il vaut (pas forcément zéro).

> [!warning] Nuance sur la slide « conditions aux bords » (S6b, p. 13)
> La slide dit : « poutre simplement supportée : $M$ nul à chaque extrémité » ; « poutre encastrée : $M$ nul à l'extrémité libre et maximum à l'encastrement ». Le premier point est faux s'il y a un couple appliqué au bout (voir tableau ci-dessus), le second s'entend en **valeur absolue** pour les cas usuels. (Complément) Contre-exemple : console encastrée en $x=0$ avec $2F$ vers le haut en $a/2$ et $F$ vers le bas en $a$. Alors $V=-F$ sur $[0,a/2]$ puis $V=+F$ sur $[a/2,a]$, et $M=-Fx$, puis $M=-Fa+Fx$ : $M(0)=0$ à l'encastrement, mais $M(a/2)=-Fa/2$ est le **plus grand $\lvert M\rvert$**, à l'intérieur (vérifié par script). Toujours chercher les extrema aux points où $V$ change de signe.

### Où couper, combien de coupes (S6a, p. 31, 40-45, 49-52)
But : obtenir un jeu d'équations $N,V,M$ **valable sur une zone bien définie**.
- **Ne JAMAIS couper au point d'application d'une force ponctuelle.** (Ni là où il y a un changement brusque de forces.) (p. 40)
- Couper **entre** les forces pour les forces ponctuelles ; couper dans une zone où la charge répartie change de façon continue (sans changement abrupt).
- **Couper le moins possible** : chaque coupe donne un jeu d'inconnues à calculer. Ne couper que si la coupe change le diagramme des forces.
- Il y a **une zone** (donc un jeu $N_i,V_i,M_i$) **par intervalle** entre deux discontinuités de charge : force ponctuelle, appui, couple appliqué, début ou fin d'une charge répartie, changement de loi de charge. La zone est repérée par $0<x<\dots$ et le résultat n'est valable que là (S6a p. 32 : « résultats valables que pour $0<x<3$ »).
- **Nombre de coupes = nombre de zones.** Exemple p. 31 : F à 3 m, couple à 9 m : 2 zones $\to$ $N_1,V_1,M_1$ (entre A et B) et $N_2,V_2,M_2$ (entre B et D).
- Une **seule coordonnée $x$** pour toutes les zones, mesurée depuis la même origine (S6a série p. 3).

### Méthode des sections : 6 étapes (S6a, p. 26-28)
Deux méthodes valables (p. 26) ; dans les deux cas, d'abord : diagramme des forces du système **complet**, puis calcul des **réactions**.

1. Dessiner le diagramme des forces du système **complet**.
2. Calculer les **réactions** aux appuis.
3. Faire les **coupes virtuelles** pour faire apparaître les forces et moments internes. (I) une coupe **par zone** de forces externes constantes ; (II) ne pas couper sur une force ponctuelle.
4. Introduire les forces et moments externes aux sous-systèmes : force de traction $N$, force de cisaillement $V$, moment de flexion $M$ (**avec la convention de signes**).
5. Pour chaque section, appliquer $\Sigma F=0$ et $\Sigma M=0$. Choisir le sous-système (gauche ou droite) le **plus facile**. Répéter pour chaque zone.
6. **Représenter et interpréter** (tracer $N(x)$, $V(x)$, $M(x)$, vérifier les conditions aux bords).

- Le moment s'écrit autour d'un point libre (le point de la coupe, ou un appui) : « libre choix du point où vous calculez le moment (un seul par dessin) » (p. 33).
- La méthode donne $N(x)$, $V(x)$ **et** $M(x)$ (p. 27).

### Méthode différentielle : 5 étapes (S6b, p. 5-8)
Attention : elle **ne donne pas $N(x)$** (p. 5).

1. Dessiner le diagramme des forces du système **complet**, en indiquant les charges $q(x)$.
2. Calculer les **réactions** (pour connaître les conditions aux bords).
3. Calculer $V(x)$ puis $M(x)$ par **intégration** des charges $q(x)$.
4. Trouver les **constantes d'intégration** de $V$ et $M$ grâce aux conditions aux bords et par **continuité**.
5. Représenter et interpréter.

Relations (S6b p. 6), avec $q>0$ **vers le bas** (axe $y$ vers le haut, donc $q<0$ dans le repère) :

$$\boxed{V'(x)=\frac{dV}{dx}=-q(x)},\qquad \boxed{M'(x)=\frac{dM}{dx}=V(x)},\qquad \boxed{M''(x)=-q(x)}$$

$$V(x)=-\int q\,dx,\qquad M(x)=\iint -q\,dx\,dx=\int V\,dx\qquad\text{(sans bornes d'intégration, p. 7)}$$

- Si $q$ est défini positif **vers le haut**, les relations deviennent $V'=+q$, $M'=V$, $M''=+q$ (encadré en bas de la slide p. 6). Dans tout le cours (et ici) : $q>0$ vers le bas.
- $q(x)$ regroupe toutes les forces externes **perpendiculaires** à la poutre. Pas de $N$ : il faudrait les forces axiales.
- Dimensions : $[q]=\mathrm{N/m}$, $[V]=\mathrm{N}$, $[M]=\mathrm{N\,m}$ (chaque intégration multiplie par une longueur).

### Constantes d'intégration, continuité et sauts (S6b, p. 7-9, 13-14)
- **Une région** = un intervalle où $q$ est une seule fonction (p. 8 : trois régions, $N_i,V_i,M_i$ chacune avec ses équations $V_i'=-q_i$, $M_i'=V_i$).
- Pour $V(x)$ : **une constante d'intégration par région**. Pour $M(x)$ : **deux constantes par région**, dont une est la même que pour $V$ (la constante de $V$ réapparaît dans $M$ par l'intégration, la seconde est nouvelle) : au total deux inconnues par région.
- Comment les trouver (p. 7) : 1) **conditions aux bords** : $M(x)$ et $V(x)$ doivent correspondre aux forces de réaction aux appuis ; 2) **continuité** de $M(x)$ s'il n'y a pas de moment externe, et continuité de $V$ s'il n'y a pas de force ponctuelle.
- Il faut **autant d'équations que de constantes** : si $n$ régions, $2n$ constantes pour $(V,M)$ ; les conditions aux bords et la continuité en donnent autant.

| Événement en $x=a$ | $V$ | $M$ |
|---|---|---|
| Force ponctuelle (appui, charge) vers le haut de $F$ | **saut** de $+F$ | continu, **cassure** (la pente $M'=V$ saute de $+F$) |
| Force ponctuelle vers le bas de $F$ | **saut** de $-F$ | continu, cassure |
| Couple externe antihoraire $M_0$ | continu | **saut** de $-M_0$ |
| Couple externe horaire $M_0$ | continu | **saut** de $+M_0$ |
| Rien de ponctuel | continu | continu (et $M'$ continue) |

- Résumé de la slide p. 9 : « force ponctuelle $\to$ saut de $V$ » ; « $M(x)$ est continu (sauf si couple externe) » ; « $V(x)$ est discontinu aux charges ponctuelles ».
- Résumé p. 13 : $V$ est discontinu lorsqu'il y a une charge ponctuelle ; $M$ est discontinu quand il y a un moment externe, sinon continu. Slide p. 14 : « $M_1(d)=M_2(d)$, $M_2(2d)=M_3(2d)$ » comme équations de raccord ; « $M(x)$ est continu (sauf si moment externe) » ; la slide oppose un tuyau coudé (coché) à une pièce pliée à angle vif (croix).
- Un saut de $M$ vérifié : poutre sur appuis, couple antihoraire $M_0$ en $a$ : $M(a^-)=M_0a/(a+b)$ et $M(a^+)=-M_0b/(a+b)$, écart $-M_0$ (vérifié sympy).

### Table « charge $\to$ $V\to M$ » et extrema de $M$ (S6b, p. 6-9, 12)

| Charge sur la zone ($q>0$ bas) | $V(x)$ | $M(x)$ |
|---|---|---|
| Aucune ($q=0$) | constante | affine (pente $=V$) |
| Uniforme $q_0$ | affine, pente $-q_0$ | parabole, concave vers le bas ($\cap$) |
| Linéaire $q=kx$ | parabole | cubique |
| Puissance $q=q_0(x/L)^n$ | degré $n+1$ | degré $n+2$ |
| Force ponctuelle $F\downarrow$ | **saut** $-F$ | cassure (changement de pente de $-F$) |
| Couple ponctuel antihoraire $M_0$ | pas de saut | **saut** $-M_0$ |

Si $q$ est vers le haut, tous les signes de $V$ et de la concavité s'inversent.

**Où est le maximum de $M$ ?** Puisque $M'=V$ :
- $M$ est extrême où $V=0$ (si $V$ change de signe, c'est un vrai extremum ; $M''=-q$ donne la nature : $q>0$ $\Rightarrow$ maximum) ;
- ou en un point où $V$ **saute en changeant de signe** (cassure en pointe, par exemple sous une force ponctuelle), ou en un point où $M$ **saute** (couple appliqué) ;
- ou à une extrémité.
Toujours comparer **toutes** ces valeurs candidates, en valeur absolue, pour le dimensionnement (semaine 7 : $\sigma_{max}\propto\lvert M\rvert_{max}$).

### Forces distribuées : comment couper (S6b, p. 20-23)
Pour l'**analyse statique du système complet** (réactions), deux façons équivalentes (p. 20) : concentrer la charge en son centre de force, ou calculer avec la charge distribuée.

**Mais attention quand on coupe :**
- **Toujours couper avec les forces distribuées** (puis, si on le souhaite, remplacer les « morceaux » de forces distribuées par leurs résultantes).
- **Ne pas « couper » après avoir remplacé les forces distribuées par leur résultante** : ça donne un dessin faux (p. 21-22, 27).

```
   JUSTE                                          FAUX (danger)
   coupe à x dans la charge,                      résultante F_p placée au centre de force C
   on garde seulement le morceau [0, x] de        de TOUTE la poutre, puis on coupe : la
   charge, son N, V, M à la coupe                 résultante n'est plus sur le morceau isolé
```

Deux façons valables **après la coupe** (p. 23) pour chaque section :
1. **Remplacer** les forces distribuées par des forces ponctuelles : pour chaque force distribuée, calculer la **résultante** et le **centre de force**, puis utiliser $\Sigma F=0$, $\Sigma M=0$ sans faire d'intégrales (souvent plus facile pour une masse distribuée).
2. **Garder** les forces distribuées : $\Sigma F=0$ et $\Sigma M=0$ deviennent des **intégrales** $\int F=0$, $\int M=0$ (« attention à cette intégrale ! »).
On n'échappe jamais aux intégrales : pour une charge non constante, la résultante et le centre sont eux-mêmes des intégrales.

### Résultante et centre de force (S6b, p. 25)
Pour $q(x)$ sur $[0,L]$ :
$$\boxed{F_{P,tot}=\int_0^L q(x)\,dx},\qquad \boxed{x_C=\frac{1}{F_{P,tot}}\int_0^L q(x)\,x\,dx}\quad\bigl(\overrightarrow{OC}=\tfrac{\sum F_i\overrightarrow{OC_i}}{\sum F_i}\bigr)$$
Pour $q=kx$ : $F_{P,tot}=kL^2/2$, $x_C=2L/3$ (mesuré depuis A). Un triangle a donc sa résultante au **tiers** de sa base, côté où il est le plus chargé.
(Complément) Loi de puissance $q=q_0(x/L)^n$ : $F=q_0L/(n+1)$, $x_C=L(n+1)/(n+2)$. Pour $n=1/2$ : $F=\tfrac23q_0L$ en $x_C=\tfrac35L$ (vérifié).

### Méthodes côte à côte (S6a, p. 26-27 ; S6b, p. 5-7)

| | Méthode des sections | Méthode différentielle |
|---|---|---|
| Principe | couper, $\Sigma F=0$ et $\Sigma M=0$ sur un morceau | intégrer $V'=-q$, $M'=V$ |
| Donne | $N$, $V$ **et** $M$ | $V$ et $M$ seulement (pas $N$) |
| Constantes | aucune (chaque zone se résout seule) | 1 pour $V$, 2 pour $M$ par région : bords + continuité |
| Charge répartie | intégrale sur le morceau isolé (couper **avec**) | simple : $q(x)$ entre directement |
| Contrôle | bords, relations différentielles | bords, continuité, sections |
| À préférer si | il y a des forces axiales ; peu de zones ; une seule valeur de $M$ ou $V$ demandée | $q(x)$ non uniforme ; il faut le diagramme complet vite ; vérifier une méthode par l'autre |

- On peut **combiner** (S6a p. 27) : trouver $V(x)$ par sections, puis $M(x)$ par intégration de $V$. Ou utiliser l'une pour **vérifier** l'autre (série 6a.2 et 6a.3 le montrent : « on retrouve le même résultat avec les deux méthodes »).
- Dans les deux cas : diagramme des forces du système **complet** et **réactions** d'abord.
- La méthode différentielle exige de connaître **toutes** les charges, donc les réactions (S6b p. 7).

## Méthodes

> [!abstract] 1. Diagramme $V$, $M$ complet par la méthode des sections (S6a p. 28 ; série 6a.1, 6a.2, 6a.3 ; exemples 1, 7, 11, 12, 13)
> 1. **Diagramme des forces complet** et **réactions** : $\Sigma F_x=0$, $\Sigma F_y=0$, $\Sigma M_{\text{un point}}=0$. Remplacer une charge répartie par sa résultante est permis ici (avant de couper).
> 2. **Repérer les zones** : un nouvel intervalle à chaque force ponctuelle, appui, couple, début/fin de charge, changement de loi de charge. Une seule origine $x$.
> 3. Pour chaque zone, **un seul dessin** : tracer le morceau de gauche (ou de droite si plus simple) avec ses **charges réelles** (charge répartie **non** remplacée si elle est coupée), et $N$, $V$, $M$ dans la **convention** (face de gauche : $N\to$, $V\downarrow$, $M\circlearrowleft$).
> 4. Écrire $\Sigma F_x=0\to N$, $\Sigma F_y=0\to V$, $\Sigma M_{\text{coupe}}=0\to M$. Lire les formules de la section « Valeurs aux extrémités » pour aller vite.
> 5. **Contrôler** : $V$ et $M$ aux bords $=$ réactions ; continuité de $M$ (sauf couple), saut de $V$ égal à la force ; $V'=-q$ et $M'=V$ dans chaque zone.
> 6. Tracer en repère $x$ : $V$ puis $M$ **sous** $V$, mêmes abscisses.

> [!abstract] 2. Diagramme $V$, $M$ par la méthode différentielle (S6b p. 5-8 ; série 6a.2 et 6a.3 (méthode 2), 6a.4, 6a.5, 6a.6 ; exemples 2, 3, 5, 12-16)
> 1. Diagramme des forces complet, réactions.
> 2. Définir les régions et $q_i(x)$ ($q>0$ vers le bas).
> 3. Intégrer **sans bornes** : $V_i=-\int q_i\,dx+C_i$, puis $M_i=\int V_i\,dx+D_i$.
> 4. Constantes : **bords** (extrémité libre : $V=M=0$ ; appui : $V$ et $M$ valent les réactions, selon le tableau) puis **continuité** de $M$ à chaque raccord sans couple, et de $V$ à chaque raccord sans force ponctuelle ; aux raccords avec **couple** ou **force**, écrire le saut au lieu de la continuité.
> 5. Vérifier avec les sections à un point (ou la valeur de $V$ à l'autre bout), puis tracer.
> Astuce : une région **sans** discontinuité aux deux bouts se résout par une seule intégrale depuis l'extrémité libre (6a.4, 6a.6).

> [!abstract] 3. Charge répartie, deux voies (S6b p. 23-30 ; exemples 3 et 6)
> - **Voie « intégrales »** : après coupe, $V(x)=F_A-\int_0^xq(u)\,du$ et $M(x)=F_Ax-\int_0^xq(u)\,(x-u)\,du$ ($u$ = variable muette, $x$ fixe car on a coupé en $x$).
> - **Voie « centre de force »** : résultante locale $F_p(x)=\int_0^xq(w)\,dw$ et son bras $x-AD(x)$ avec $AD(x)=\frac1{F_p(x)}\int_0^x w\,q(w)\,dw$ ; puis $V=F_A-F_p$ et $M=F_Ax-F_p(x)\,(x-AD)$.
> - Les deux donnent **le même résultat**. Contrôle : $M(0)=M(L)=0$ sur appuis simples.
> - Variable : **une nouvelle variable d'intégration** ($u$ ou $w$) pour la charge ; $x$ est une **constante** (position de la coupe).

> [!abstract] 4. Lire un diagramme : retrouver la charge, $M$ ou $V$ (série 6a.5 ; QCM S6a p. 38, S6b p. 16)
> - À partir de $V(x)$ : $q=-dV/dx$. Pente négative de $V$ $\Rightarrow$ charge vers le bas. $V$ constant $\Rightarrow$ $q=0$. **Saut** de $V$ de $\Delta V$ en $a$ $\Rightarrow$ force ponctuelle de $-\Delta V$ vers le bas (donc $+\Delta V$ vers le haut).
> - $M$ s'obtient par intégration ; les 2 constantes viennent de $M=0$ aux extrémités libres ou articulées, puis de la continuité de $M$.
> - À partir de $M(x)$ : $V=dM/dx$ (pente de $M$), $q=-d^2M/dx^2$.
> - En QCM, éliminer d'abord les dessins qui violent une règle (continuité, saut dans le mauvais objet, bords).

> [!abstract] 5. Où couper : combien de zones (S6a p. 40-52)
> 1. Souligner toutes les discontinuités de charge sur le dessin (force ponctuelle, couple, appui, début/fin ou changement de $q$).
> 2. Une zone entre deux discontinuités consécutives : le **nombre de coupes** est le nombre de zones.
> 3. Pour chaque coupe, la coupe doit se faire **entre** deux forces ponctuelles, jamais **sur** une.
> 4. Pour dessiner les sous-systèmes : « tronçons simultanés » (tout coupé d'un coup, p. 51 : $\alpha,\beta,\gamma,\delta$ avec leurs $N_i,V_i,M_i$ dessinés des deux côtés, le sens est opposé) ou « tronçons séquentiels » (on coupe morceau par morceau, p. 52) : les deux sont valables (propagation d'erreurs, dessin le plus simple).

## Exemples

> [!example] 1. Force, couple d'un moteur, poutre sur 2 appuis (S6a p. 29-37)
> **Énoncé.** Poutre AD, appui articulé en A ($x=0$), appui simple en D ($x=9$ m). Force $F=6$ kN vers le bas en B ($x=3$ m) et couple de moteur $M_D=9$ kN·m (antihoraire) en D. Masse négligée. Calculer $N,V,M$.
>
> **Réactions** (p. 30). $\Sigma F_x=0\Rightarrow D_x=0$. $\Sigma M_D=0$ : $M_D+6F-9A_y=0$.
> $$A_y=\frac{M_D+6F}{9}=\frac23F+\frac{M_D}9=5\ \mathrm{kN},\qquad D_y=F-A_y=\frac13F-\frac{M_D}9=1\ \mathrm{kN}$$
> (le bras de $F$ par rapport à D est $9-3=6$ m ; formules vérifiées.) Remarque de la slide : $M_D$ n'est **pas** une réaction, c'est un couple appliqué par un moteur.
>
> **Zones** (p. 31) : 2 coupes, $0<x<3$ et $3<x<9$.
> **Zone 1** (morceau de gauche, p. 33) : $N_1=0$, $V_1=A_y$, $M_1=A_yx$ :
> $$V_1=5\ \mathrm{kN},\qquad M_1=5x\ \mathrm{kN\,m}$$
> **Zone 2** (morceau de **droite** : le plus simple, p. 34) : $N_2=0$, $V_2=-D_y$, $M_2=M_D+(9-x)D_y$ :
> $$V_2=-1\ \mathrm{kN},\qquad M_2=9+(9-x)=18-x\ \mathrm{kN\,m}$$
> (même résultat à gauche : $V_2=A_y-F=-1$, $M_2=5x-6(x-3)=18-x$).
> **Contrôles** (p. 36-37) : $M_1(0)=0$, $M_2(9)=M_D=9$ kN·m, $V_1(0)=A_y=5$ kN, $V_2(9)=-D_y=-1$ kN. $M$ est continu en $x=3$ ($15$ kN·m des deux côtés), maximum **sous la force** ($M=15$ kN·m), $V$ saute de $-6$ kN en B (5 $\to$ $-1$).
> **Remarque** : les « 3 inconnues, 3 équations » de la slide p. 30 sont $D_x$, $A_y$, $D_y$.

> [!example] 2. Poutre simplement supportée : charge uniforme et force au milieu (S6b p. 9)
> **Charge uniforme $q=W/L$** (poids total $W$) : $V(x)=-\dfrac{W}{L}x+A$, $M(x)=-\dfrac{W}{2L}x^2+Ax+B$ ; $V(0)=W/2$ (réaction), $M(0)=0$ :
> $$V=\frac W2-\frac{W}{L}x,\qquad M=\frac W2x-\frac{W}{2L}x^2,\qquad M_{max}=M\!\left(\frac L2\right)=\frac{WL}{8}$$
> $V=0$ au milieu. **Force $W$ au milieu** ($q=0$ ailleurs) : deux zones.
> $$[0,\tfrac L2]:\ V=\frac W2,\ M=\frac W2x\qquad [\tfrac L2,L]:\ V=-\frac W2,\ M=\frac{WL}{2}-\frac W2x,\qquad M_{max}=\frac{WL}4$$
> Sur la slide : $V=A$ puis $A-W$ (saut de $-W$) ; $M=Ax+B$ puis $(A-W)x+C$, **continuité** en $L/2$ qui donne $C=WL/2$ (vérifié). Même poids total, $M_{max}$ est **deux fois plus grand** pour une force concentrée que pour la charge répartie.

> [!example] 3. Charge triangulaire $q=kx$ sur appuis simples (S6b p. 10-13, 24-30)
> **Énoncé.** Poutre $EF$ (ou $AB$), longueur $L$, appui articulé en $x=0$, appui simple en $x=L$, charge $q(x)=kx$ vers le bas.
> **Réactions** (p. 25-26) : $F_{p,tot}=\int_0^Lkx\,dx=\dfrac{kL^2}2$ en $x_C=\dfrac{2L}3$ ; $\Sigma M_A=0\Rightarrow F_B=\dfrac{kL^2}3$ ; $F_A=\dfrac{kL^2}6$. Par intégrales : $LF_B=\int_0^Lkx\cdot x\,dx=kL^3/3$, même résultat (p. 26).
> **Méthode différentielle** (p. 10-12), une seule région : $V=-\int kx\,dx=A-\dfrac{kx^2}2$. Condition au bord $V(0)=F_A=\dfrac{kL^2}6\Rightarrow A=\dfrac{kL^2}6$ :
> $$V(x)=\frac{kL^2}{6}-\frac{kx^2}{2}\ ,\qquad V(L)=-\frac{kL^2}3=-F_B\ \checkmark$$
> $M=\int V\,dx=\dfrac{kL^2}6x-\dfrac{kx^3}6+B$, $M(0)=0\Rightarrow B=0$ :
> $$M(x)=\frac{kL^2}{6}x-\frac{kx^3}{6},\qquad M(L)=0\ \checkmark$$
> $V=0$ en $x_0=L/\sqrt3\approx0.577L$ (la slide l'indique) : $\boxed{M_{max}=\dfrac{kL^3}{9\sqrt3}=\dfrac{\sqrt3}{27}kL^3\approx0.0642\,kL^3}$.
> **Méthode des sections** (p. 27-30). On coupe **avec** la charge : le morceau $[0,x]$ porte la charge $kx$-triangulaire de hauteur $kx$ et de base $x$. Résultante locale $F_p(x)=kx^2/2$ au centre de force $AD(x)=\tfrac{2x}3$ :
> $$V=F_A-\frac{kx^2}{2},\qquad M=F_Ax-F_p(x)\,\bigl(x-\tfrac{2x}3\bigr)=\frac{kL^2}6x-\frac{kx^2}2\cdot\frac x3=\frac{kL^2}6x-\frac{kx^3}6$$
> Option 1 (intégrales) : $M=F_Ax-\int_0^xku\,(x-u)\,du$ avec $\int_0^xku(x-u)du=kx^3/6$. Même résultat. Contrôle : $M(0)=M(L)=0$.
>
> > [!warning] Signe sur la slide (S6b p. 30)
> > L'option 1 écrit la ligne $M(x)=\frac{kL^2}{6}x+\int_0^x ku[x-u]\,du$ avec un **plus** : avec cette ligne $M(L)=kL^3/3\ne0$. Il faut un **moins** (la ligne suivante, $M=\frac{kL^2}6x-\frac{kx^3}6$, est juste). Même remarque à la slide p. 11 (voir pièges) : $V(x=L)=kL^2/3$ dans la case « conditions au bord », corrigé en $-kL^2/3$ à la p. 12.

> [!example] 4. Piège : couper après avoir remplacé la charge par sa résultante (S6b p. 21-22, 27)
> Pour $q=kx$, si on place la résultante $F_P=kL^2/2$ en $x_C=2L/3$ **sur la poutre entière** puis on coupe, on obtient un diagramme **faux** (la résultante est supposée « entièrement à gauche » ou « entièrement à droite » de la coupe selon $x<2L/3$ ou $x>2L/3$). Résultat faux :
> $x<\tfrac{2L}3$ : $V=\tfrac{kL^2}6$, $M=\tfrac{kL^2}6x$ ; $x>\tfrac{2L}3$ : $V=-\tfrac{kL^2}3$, $M=\tfrac{kL^3}3-\tfrac{kL^2}3x$.
> Erreur en $x=L/3$ : $V_{vrai}=kL^2/9$ contre $kL^2/6$ (faux, facteur $3/2$) ; $M_{vrai}=4kL^3/81$ contre $kL^3/18$ (faux, facteur $9/8$). En $x=2L/3$ : $M_{vrai}=5kL^3/81$ contre $kL^3/9$ (facteur $9/5$). Le dessin faux a une cassure à $2L/3$ au lieu d'un arc de parabole sans cassure (valeurs vérifiées sympy).

> [!example] 5. Trois régions : appui roulant, pivot et force (S6b p. 8, 14 ; solution complément)
> **Énoncé (slide p. 14).** Poutre de longueur $2d+e$ : charge uniforme $p$ (en N/m) sur $[0,d]$, appui roulant en A ($x=0$), pivot B en $x=2d$, force $Q$ vers le bas à l'extrémité C ($x=2d+e$). Régions 1 : $0<x<d$, 2 : $d<x<2d$, 3 : $2d<x<2d+e$. Les raccords : $M_1(d)=M_2(d)$ et $M_2(2d)=M_3(2d)$.
> (Complément, calculé ici, la slide ne donne pas la solution.) **Réactions** : $\Sigma M_B=0$ : $A=\dfrac{3dp}4-\dfrac{Qe}{2d}$ ; $B=Q+\dfrac{Qe}{2d}+\dfrac{dp}4$.
> $$\begin{aligned}
> 0<x<d&:\ V_1=A-px,&M_1&=Ax-\tfrac p2x^2\\
> d<x<2d&:\ V_2=A-pd=-\tfrac{Qe}{2d}-\tfrac{dp}4,&M_2&=-\tfrac{Qe}{2d}x+\tfrac{pd^2}2-\tfrac{dp}4x\\
> 2d<x<2d+e&:\ V_3=Q,&M_3&=Q\,(x-2d-e)
> \end{aligned}$$
> Contrôles : $M_3(2d+e)=0$ (bout libre), $M_2(2d)=M_3(2d)=-Qe$, $V$ saute de $+B$ en $x=2d$, $M_1(d)=M_2(d)=\tfrac{pd^2}4-\tfrac{Qe}2$. Remarquer que $M_3<0$ : le porte-à-faux chargé tend les fibres du **haut**.

> [!example] 6. Console avec deux forces : quel est le bon $M(x)$ ? (S6b p. 15-17, QCM)
> **Énoncé.** Console encastrée en $x=0$, longueur $a$ ; $F_2$ vers le bas en $a/2$, $F_1$ vers le bas en $a$, avec $F_1>F_2$. Négliger la masse.
> Réaction : $R_A=F_1+F_2$, $M_A=-(F_1a+F_2a/2)$ (moment d'encastrement). $V(0)=R_A=F_1+F_2$, $M(0)=M_A$, $M(a)=0$ (bout libre).
> $$0<x<\tfrac a2:\ V=F_1+F_2,\ M=-F_1a-\tfrac{F_2a}2+(F_1+F_2)x;\qquad \tfrac a2<x<a:\ V=F_1,\ M=-F_1a+F_1x$$
> $M(a/2)=-F_1a/2$ (continu), pente $F_1+F_2$ puis $F_1$ : $M$ est **négatif et croissant**, avec une cassure à $a/2$ où la pente **diminue** sans changer de signe, et $M(a)=0$. Réponse du QCM : **D** (voir la section QCM).

> [!example] 7. Charge répartie + force ponctuelle + couple externe (S6b p. 31-37)
> **Énoncé.** Poutre de longueur $L$ (appui A articulé en $x=0$, appui B roulant en $x=L/2$), charge uniforme $q_0$ sur toute la longueur, masse $m$ suspendue en $x=L/4$ (force $mg=P$), couple externe $M_0$ **antihoraire** en $x=3L/4$.
> **Réactions** (avant de couper on peut remplacer $q_0$ par $q_0L$ au centre, p. 32) :
> $$R_A=\frac{mg}{2}+\frac{2M_0}{L},\qquad R_B=\frac{mg}2-\frac{2M_0}L+q_0L$$
> **4 coupes** (p. 33), toutes avec le morceau de **gauche**, charge **coupée** ($q_0x$ au centre $x/2$) :
>
> | Zone | $V(x)$ | $M(x)$ |
> |---|---|---|
> | $0\le x<\tfrac L4$ | $R_A-q_0x$ | $R_Ax-\tfrac{q_0x^2}2$ |
> | $\tfrac L4\le x<\tfrac L2$ | $R_A-mg-q_0x$ | $R_Ax-mg\bigl(x-\tfrac L4\bigr)-\tfrac{q_0x^2}2=\tfrac{mgL}4+\bigl(\tfrac{2M_0}L-\tfrac{mg}2\bigr)x-\tfrac{q_0x^2}2$ |
> | $\tfrac L2\le x<\tfrac{3L}4$ | $q_0(L-x)$ | $M_0-\tfrac{q_0}2(L-x)^2$ |
> | $\tfrac{3L}4\le x\le L$ | $q_0(L-x)$ | $-\tfrac{q_0}2(L-x)^2$ |
>
> (Les zones 3 et 4 : plus simple avec le morceau de **droite**, comme l'indique la slide p. 36 pour la 4e coupe : $V_4=q_0(L-x)$, $M_4=-\tfrac{q_0}2(x-L)^2$, une charge $q_0(L-x)$ au centre à $(L-x)/2$.)
> **Lecture du diagramme** (p. 37) : $V$ saute de $-mg$ en $L/4$, de $+R_B$ en $L/2$ ; $V(L)=0$ (bout libre) ; $V$ a pente $-q_0$ partout. $M$ est continu en $L/4$ et $L/2$, **saute** de $-M_0$ en $3L/4$ (couple antihoraire), et vaut $0$ en $0$ et $L$.
> **Application numérique** ($q_0=100$ N/m, $L=4$ m, $mg=100$ N, $M_0=200$ N·m, recalculé) : $R_A=150$ N, $R_B=350$ N ; $V(L/4^-)=50$, $V(L/4^+)=-50$, $V(L/2^-)=-150$, $V(L/2^+)=200$ N ; $M(L/4)=100$, $M(L/2)=0$, $M(3L/4^-)=150$, $M(3L/4^+)=-50$ N·m. $V$ ne s'annule dans aucune zone (zéro de $V_1$ en $1.5$ m, hors de la zone) : le **maximum $M=150$ N·m est au saut du couple** ($3L/4^-$), pas à un zéro de $V$.

> [!example] 8. Où couper : quatre poutres (S6a p. 41-45)
> | Poutre | Charges | Zones / coupes |
> |---|---|---|
> | 1 | console, charge triangulaire (0 à l'extrémité libre, 6 kN/m à l'encastrement, 3 m) | **1** zone : $0<x<3$ |
> | 2 | 200 / 300 / 200 lb/ft, deux appuis A et B | **3** zones (3 charges différentes, les appuis tombent aux changements de charge) |
> | 3 | charge en V (maximum $w_0$ aux extrémités, nulle au centre), appuis A, B | **4** zones (4 séries d'équations, p. 44) : le centre (où la loi de charge change) est une frontière de zone, comme les appuis |
> | 4 | 2 kN/m, triangle, couple 6 kN·m, câble de 5 kN | **2** zones (p. 45) |
>
> (Complément, vérifié par script, valeurs reconstituées.) Poutre 1 : $q=2x$ kN/m ($x$ depuis l'extrémité libre), $V=-x^2$ kN, $M=-x^3/3$ kN·m ; à l'encastrement $V=-9$ kN, $M=-9$ kN·m. Poutre 2 (les appuis de la slide en $x=4$ et $12$ ft, $x$ depuis le bout F) : $V_1=-200x$, $M_1=-100x^2$ ; $V_2=-300(x-8)$, $M_2=-150x^2+2400x-8800$ ; $V_3=-200(x-16)$, $M_3=-100x^2+3200x-25600$ (lb et lb·ft) ; $M(4)=-1600$, $M(8)=800$ lb·ft. Poutre 3 : quatre zones, $M$ au centre $=\tfrac{Lw_0(3a-2L)}{24}$.
> Poutre 4 (câble de 5 kN incliné 3-4-5 au bout C, appui B en $x=3$ m où agit aussi le couple de 6 kN·m) : composante horizontale 4 kN, donc $N=4$ kN (traction) sur les deux zones ; $V_1=-2x-3$, $M_1=-x^2-3x$ ($M(3^-)=-18$), saut de $M$ de $+6$ en B (couple horaire), $M(3^+)=-12$ kN·m, $V$ saute de $+R_B=15$ kN ($-9\to6$), $V(C)=3$ kN et $M(C)=0$. C'est le cas avec $N\ne0$ : seule la méthode des sections donne $N$.

> [!example] 9. Barre BG d'une grue : combien de coupes (S6a p. 46-48, QCM)
> **Énoncé.** Barre BG d'une grue de 750 lb (câble sur poulies). Question : où couper pour trouver $N,V,M$ ? Indice : diagramme des forces de la barre BG seule (réactions en B, en F, poulies, câble en G).
> Les efforts appliqués à BG sont : l'articulation B, la bielle EF en F, les deux poulies (brins de câble qui portent la charge) et le câble en G. Cinq **forces ponctuelles** $\Rightarrow$ 4 zones entre elles, donc 4 coupes (une par zone).
> **Réponse : dessin 3** (quatre coupes entre les forces), voir QCM. (Complément, valeurs reconstituées.) Avec $P=750$ lb, $x$ depuis B, appui en $F$ à $x=4$ ft, poulies en $9\mp s$ ft, tension de câble $T=P/2$ au bout G ($x=12$ ft, 1 ft au-dessus de l'axe) :
>
> | Zone | $N$ | $V$ | $M$ |
> |---|---|---|---|
> | $0<x<4$ | $\tfrac73P=1750$ | $-\tfrac98P=-843.75$ | $-\tfrac98Px$ |
> | $4<x<9-s$ | $-\tfrac P2=-375$ | $P=750$ | $Px-\tfrac{17}2P$ |
> | $9-s<x<9+s$ | $-\tfrac P2$ | $\tfrac P2=375$ | $\tfrac P2x-\tfrac{Ps}2-4P$ |
> | $9+s<x<12$ | $-\tfrac P2$ | $0$ | $\tfrac P2=375$ lb·ft |
>
> (lb et lb·ft). Les valeurs montrent que $N$ change aussi de signe et que $V=0$ sur la dernière zone ($M$ constant, dû au câble excentré de 1 ft).

> [!example] 10. « Saucissonner » la poutre : 3 coupes (S6a p. 49-52)
> **Poutre** F-A-C-B-E, charges 200 / 300 / 200 lb/ft sur $4+4+4+4$ ft, appuis A et B.
> **3 coupes** à faire. Deux façons de dessiner les sous-systèmes, toutes deux valables (propagation d'erreurs, dessin le plus simple) :
> 1. **Tronçons simultanés** (p. 51) : on découpe la poutre d'un coup en 4 tronçons $\alpha,\beta,\gamma,\delta$. Chaque coupe a ses $N_i,V_i,M_i$, dessinés dans le sens opposé de part et d'autre (action-réaction). Les réactions $R_A$, $R_B$ restent sur les tronçons $\beta$ et $\gamma$.
> 2. **Tronçons séquentiels** (p. 52) : on coupe une première fois (petit tronçon de gauche et reste), puis on recoupe le reste, et ainsi de suite, en redessinant le sous-système à chaque fois.
> Les deux jeux d'équations $N_i,V_i,M_i$ sont valables sur leurs zones respectives.

> [!example] 11. Série 6a.1 : diagrammes des forces pour la méthode des sections (S6a série p. 1-4)
> **Énoncé.** Pour 4 poutres A, B, C, D : a) dessiner la poutre isolée ; b) dessiner les réactions possibles (y compris celles qui seraient nulles) ; c) indiquer où couper ; d) dessiner les sous-systèmes nécessaires pour calculer $M(x)$. **Pas de calcul.** Exemple résolu : la poutre en V de la slide (4 coupes, p. 2).
> Commentaires de la correction (p. 3) : 1) la convention de $V$ et $M$ est celle du cours, mais on peut choisir le sens de ses forces ; la seule contrainte : deux sous-systèmes liés ont des efforts opposés. 2) On pose les efforts internes **toujours dans le même sens** pour les morceaux de gauche, et dans le sens opposé pour les morceaux de droite ; un signe négatif dans le résultat indique le sens réel opposé à celui dessiné. 3) Une seule coordonnée $x$ pour tous les sous-systèmes.
>
> | Poutre | Géométrie | Coupes (correction) |
> |---|---|---|
> | A | console encastrée en A, charge 300 N/m sur 6 m, câble B-C-D à 45° | 2 coupes (avant et après D) |
> | B | appuis A (articulé) et B (roulant), 2 kN/m sur 5 m, 10 kN à 8 m | 3 coupes |
> | C | 300 lb/ft puis charge triangulaire décroissante, appuis A, B, force 600 lb et couple 450 lb·ft au bout | 3 coupes |
> | D | console, $w_0$ sur $L/2$ puis triangle décroissant jusqu'à 0 | 2 coupes |
>
> (Complément : résultats chiffrés vérifiés par script, données reconstituées.) A : câble de tension $T$, $\Sigma M_A=0\Rightarrow T=664.9$ N, $A_x=-470.2$ N, $A_y=664.9$ N ; $V_1=664.9-300x$, $M_1=-150x^2+664.9x$, $N_1=470.2$ N ; $N_2=0$, $V_2=1135.1-300x$ pour $3<x<6$. B : $A_y=9.5$, $B_y=10.5$ kN ; $V_1=9.5-2x$, $M_1=9.5x-x^2$ ($M_{max}=22.56$ kN·m en $x=4.75$ m), $M(5)=22.5$, $M(8)=21$ kN·m. C : $R_A=900$, $R_B=1050$ lb ; $M(3)=-1350$, $M(6)=-2250$, $M(9)=-450$ lb·ft. D : $R_A=\tfrac34w_0L$, $M_A=\tfrac7{24}w_0L^2$ (antihoraire, donc $M(0^+)=-M_A$), $M(L/2)=-\tfrac{w_0L^2}{24}$.

> [!example] 12. Série 6a.2 : P=2 kN, charge 100 N/m, deux appuis (S6a série p. 5-8) ⭐
> **Énoncé.** $P=2$ kN vers le bas en $x=0$, appui articulé A en $x=5$ m, charge $w=100$ N/m sur $[11,25]$ (14 m), appui simple B en $x=25$ m. Masse négligeable. a) réactions ; b) $M(x)$ par la méthode des sections.
> **Réactions** : $A_x=0$ ; $\Sigma M_A=0$ : $5P-13\cdot14\,w+20B_y=0\Rightarrow B_y=410$ N ; $\Sigma F_y=0\Rightarrow A_y=P+14w-B_y=2990$ N.
> Forme analytique générale ($a=5$, $b=6$, $c=14$ m ; $w$ en N/m) : $A_y=\dfrac{P(a+b+c)+c^2w/2}{b+c}$ et $B_y=\dfrac{-Pa+bcw+c^2w/2}{b+c}$ (vérifiées : $2990$ et $410$ N).
> **Trois zones** (méthode des sections, morceau de **gauche** pour $0<x<11$, de **droite** pour $11<x<25$ car la charge y est entière à droite de la coupe) :
> $$\begin{aligned}
> 0<x<5&:\ V_1=-2000\ \mathrm N,&M_1&=-2000x\\
> 5<x<11&:\ V_2=990\ \mathrm N,&M_2&=990x-14950\\
> 11<x<25&:\ V_3=-100x+2090,&M_3&=-50x^2+2090x-21000
> \end{aligned}$$
> Pour la zone 3, côté droite : $\Sigma M=0\Rightarrow -M_3+(25-x)B_y-\int_x^{25}w(u-x)\,du=0$ donne $M_3=410(25-x)-50(25-x)^2=-50x^2+2090x-21000$.
> **Valeurs clés** : $M(5)=-10\,000$ N·m (minimum, sous l'appui A), $M(11)=-4060$ N·m, $M(25)=0$ ✓. $V_3=0$ en $x=20.9$ m ($9.9$ m après le début de la charge) : **$M_{max}=840.5$ N·m**, positif. $M=0$ en $x=16.8$ et $25$ m.
> **Méthode différentielle** (la correction la fait aussi, p. 7-8) : $q_1=q_2=0$, $q_3=100$ ; $V_1=C_1$, $V_2=C_2$, $V_3=-100x+C_3$ ; bords $V_1(0)=-2000\Rightarrow C_1=-2000$, $V_3(25)=-410\Rightarrow C_3=2090$ ; continuité de $V$ en $x=11$ (pas de force ponctuelle) $\Rightarrow C_2=990$. Puis $M=\int V$ : $M_1=-2000x+C_4$, $M_2=990x+C_5$, $M_3=-50x^2+2090x+C_6$ ; $M_1(0)=0$, $M_3(25)=0$, continuité en $x=5$ ($C_5=-14950$ car $-10000=4950+C_5$). Même résultat.
> Notes : le saut de $V$ en $x=5$ vaut $2990$ N (la réaction), le saut de $V$ en $x=25$ vaut $410$ N. Sur la figure de la correction (6a.2.6), les valeurs de $M$ sont notées « N/m » : il faut lire N·m.

> [!example] 13. Série 6a.3 : charge répartie et couple pur en D (S6a série p. 9-12) ⭐
> **Énoncé.** Poutre de longueur $4L$ : pivot en A ($x=0$), pivot glissant en B ($x=4L$). Force $2P$ vers le bas en C ($x=L$), couple de valeur $4PL$ appliqué en D ($x=2L$), charge répartie $P/L$ entre D et B. a) diagramme des forces et valeurs ; b) $M(u)$ le long de la poutre.
> **Réactions** : $A_x=0$ ; $\Sigma M_A=0$ : $-2P\cdot L+4PL-\int_{2L}^{4L}\tfrac PLu\,du+B_y\cdot4L=0\Rightarrow B_y=P$ ; $\Sigma F_y=0\Rightarrow A_y=3P$ : la charge répartie totale vaut $2L\cdot\tfrac PL=2P$, donc $A_y=2P+2P-B_y=3P$ (vérifié). (Le calcul de $B_y$ : $\int_{2L}^{4L}\tfrac PLu\,du=3PL$, donc $4L\,B_y=2PL-4PL+3PL=PL$.)
> Le couple $4PL$ est **antihoraire** (il apparaît avec $+4PL$ dans $\Sigma M_A$).
> **Méthode différentielle** : $V_1=C_1=3P$ ; $V_2=P$ (saut de $-2P$ en C) ; $V_3=-\tfrac PLx+3P$ (continu en D : le couple ne fait pas sauter $V$) ; $V_3(4L)=-P=-B_y$ ✓.
> $$\begin{aligned}
> 0<x<L&:\ M_1=3Px,\\
> L<x<2L&:\ M_2=Px+2PL,\\
> 2L<x<4L&:\ M_3=-\frac{P}{2L}x^2+3Px-4PL.
> \end{aligned}$$
> Constantes : $M_1(0)=0$, $M_3(4L)=0\Rightarrow C_6=-4PL$ ; continuité en $x=L$ : $C_5=2PL$ ; **pas** de continuité en $2L$ (couple externe) : $M_2(2L^-)=4PL$, $M_3(2L^+)=0$, **saut de $-4PL$** (couple antihoraire).
> $M(L)=3PL$, $M(2L^-)=4PL$, $M(2L^+)=0$, $V_3=0$ en $x=3L$ où $M_3=\dfrac{PL}2$ (maximum local **positif** : la parabole est concave vers le bas car $q>0$).
> **Méthode des sections** (zone 3 : morceau de droite) : $M_3=-(4L-x)B_y+\int_x^{4L}\tfrac PL(u-x)\,du=-\dfrac P{2L}x^2+3Px-4PL$ (valeurs égales).
>
> > [!warning] Figure 6a.3.6 (S6a série p. 12)
> > La correction dessine, sur la zone $2L<x<4L$, un arc **sous** l'axe avec l'annotation « $-0.5\,PL$ ». Or $M_3(3L)=+\tfrac{PL}2>0$ (formule (38), vérifiée par sympy) : l'arc est **au-dessus** de l'axe, annotation $+0.5\,PL$. Les formules de la correction sont justes.

> [!example] 14. Série 6a.4 : charge non linéaire sur console (S6a série p. 13-15) (a) OPTIONNEL, (b) principal
> **Énoncé.** Console encastrée en B ($x=L$), libre en A ($x=0$), charge $q(x)=q_0\,\dfrac xL$ (a) puis $q(x)=q_0\sqrt{\dfrac xL}$ (b) ; $V(x)$ et $M(x)$.
> **Méthode différentielle** (zone unique, bord libre en $x=0$ : $V(0)=0$, $M(0)=0$). Pour $q=q_0(x/L)^n$ :
> $$V=-\frac{q_0\,x^{n+1}}{(n+1)L^n},\qquad M=-\frac{q_0\,x^{n+2}}{(n+1)(n+2)L^n}$$
> **(a)** $n=1$ : $V=-\dfrac{q_0x^2}{2L}$, $M=-\dfrac{q_0x^3}{6L}$ ; en $x=L$ : $V=-\tfrac{q_0L}2$, $M=-\tfrac{q_0L^2}6$.
> **(b)** $n=\tfrac12$ : $V=-\dfrac{2q_0}{3\sqrt L}x^{3/2}$, $M=-\dfrac{4q_0}{15\sqrt L}x^{5/2}$ ; en $x=L$ : $V=-\tfrac23q_0L$, $M=-\tfrac4{15}q_0L^2$.
> **Réactions** (calculs de contrôle de la correction) : (a) $Y_B=\tfrac{q_0L}2$, $M_B=-\tfrac{q_0L^2}6$ ; (b) $Y_B=\tfrac23q_0L$, $M_B=-\tfrac4{15}q_0L^2$. Les efforts internes en B égalent les efforts de réaction : $V(L)=-Y_B$, $M(L)=M_B$ (la correction : « les efforts internes au point B correspondent aux efforts de réaction »).
> (Complément) Centre de force de (b) : à $3L/5$ de A ; $M_{max}$ en valeur absolue à l'encastrement ($V<0$ partout, $M$ décroît de $0$ vers le bas).

> [!example] 15. Série 6a.5 : retrouver la charge à partir de $V(x)$ (S6a série p. 16-17) ⭐
> **Énoncé.** On donne le diagramme de $V(x)$ (kN), puis : a) trouver la charge $q(x)$ ; b) calculer $M(x)$ par intégration en supposant qu'il n'y a **pas de moment externe**.
> **Lecture de $V$** : $V_1=5-5x$ ($0\le x\le1$), $V_2=-5+5x$ ($1\le x\le2$), $V_3=5$ ($2\le x\le3$), $V_4=-10$ ($3\le x\le4$), (kN, m).
> **a)** $q=-V'$ : $q_1=+5$, $q_2=-5$, $q_3=q_4=0$ kN/m. **Saut** de $V$ en $x=3$ : $-15$ kN, donc une **force ponctuelle** de **15 kN vers le bas** en $x=3$ (la slide : « the point load at this point is $+15$ kN », valeur positive $=$ vers le bas). Charge répartie vers le bas sur $[0,1]$, vers le **haut** sur $[1,2]$.
> **b)** $M=\int V$ avec constantes :
> $$M_1=-\tfrac52x^2+5x+C_1,\ M_2=\tfrac52x^2-5x+C_2,\ M_3=5x+C_3,\ M_4=-10x+C_4$$
> Bords : $M_1(0)=0\Rightarrow C_1=0$ ; $M_4(4)=0\Rightarrow C_4=40$. Continuité : $M_1(1)=M_2(1)=2.5$ kN·m $\Rightarrow C_2=5$ ; $M_4(3)=M_3(3)=10$ kN·m $\Rightarrow C_3=-5$ ($M_2(2)=M_3(2)=5$ ✓) :
> $$M=-\tfrac52x^2+5x,\ \ \tfrac52x^2-5x+5,\ \ 5x-5,\ \ -10x+40$$
> Valeurs : $M(0)=0$, $M(1)=2.5$, $M(2)=5$, $M(3)=10$ (maximum), $M(4)=0$ kN·m (aires de $V$ : $2.5$, $2.5$, $5$, $-10$ ✓). Le dessin de $M$ est une succession de morceaux d'abord paraboliques, puis affines, avec une cassure en $x=3$ (force ponctuelle).
> (Complément) Statiquement : appui en $x=0$ avec $R_A=5$ kN, appui en $x=4$ avec $R_B=10$ kN vers le haut ($5-5+15=15$ ✓).

> [!example] 16. Série 6a.6 (OPTIONNEL) : encastrement glissant et appui simple (S6a série p. 18-19)
> **Énoncé.** Poutre de longueur $L$ avec charge uniforme $w_0$ ; l'appui en A (mur) **n'a aucune force de réaction verticale** (encastrement avec glissement vertical possible : il bloque la rotation et la translation horizontale seulement) ; appui simple en B ($x=L$). a) diagramme des forces ; b) $M(x)$ et $V(x)$ **par la méthode intégrale**.
> **Réactions** : $B_y=w_0L$ ; $A_x=0$ ; $\Sigma M_A=0$ : $M_A-\int_0^Lw_0x\,dx+B_yL=0\Rightarrow M_A=-\tfrac{w_0L^2}2$ (le couple d'encastrement est **horaire**, de valeur $w_0L^2/2$). Sur le dessin de la correction la flèche horizontale en A est étiquetée $A_y$ : c'est $A_x$ (nulle).
> **Intégrales** : $V=\int-w_0\,dx=-w_0x+C_1$, bord libre côté A : $V(0)=0$ (pas de réaction verticale) $\Rightarrow C_1=0$ : $V=-w_0x$. $M=-\tfrac{w_0x^2}2+C_2$, bord $M(L)=0$ (appui simple) $\Rightarrow C_2=\tfrac{w_0L^2}2$ :
> $$V(x)=-w_0x,\qquad M(x)=\frac{w_0}{2}\bigl(L^2-x^2\bigr)$$
> $M(0)=\tfrac{w_0L^2}2$ (positif : $=-M_A$), $V(L)=-w_0L=-B_y$ ✓, saut de $V$ de $+w_0L$ en B jusqu'à $0$ (bord libre à droite).

## Réflexes QCM

### Proportionnalités (valeurs maximales)

| Situation | $V_{max}$ | $M_{max}$ | Si ... alors |
|---|---|---|---|
| Appuis simples, charge uniforme $q$ (poids $W=qL$) | $qL/2$ | $qL^2/8$ | $L\times2\to M\times4$, $V\times2$ ; $q\times2\to$ tout $\times2$ |
| Appuis simples, force $F$ au milieu | $F/2$ | $FL/4$ | $L\times2\to M\times2$, $V$ inchangé |
| Console, force $F$ au bout | $F$ | $FL$ (à l'encastrement) | $L\times2\to M\times2$ |
| Console, charge uniforme $q$ | $qL$ | $qL^2/2$ | $L\times2\to M\times4$, $V\times2$ |
| Appuis simples, $q=kx$ | $kL^2/3$ | $\sqrt3\,kL^3/27$ | $L\times2\to M\times8$ |

- Même charge totale, force concentrée au milieu $\to$ $M_{max}$ **×2** par rapport à la charge uniforme ($WL/4$ contre $WL/8$).
- Une charge $q$ vers le haut au lieu de vers le bas : $V$ et $M$ changent de signe.
- $V$ et $M$ ne dépendent **pas** du matériau ni de la section (pas de $E$, $I$) : ils dépendent seulement des charges et de la géométrie des appuis.

### Questions des slides

> [!question] Poutres en biomécanique : pied et bras (S6a p. 15-16)
> Deux schémas de leviers : **1** (charge entre l'appui et l'effort), **2** (effort entre l'appui et la charge). Lequel correspond au pied humain et au bras humain ? A. 1 pour les deux ; B. 2 pour les deux ; **C. 1 pour le pied, 2 pour le bras.**
> **Réponse : C.** Pied : le point d'appui est la plante, le poids du corps est la charge entre l'appui (orteils) et l'effort (mollet/tendon d'Achille) $\to$ schéma 1. Bras : l'appui est le coude, le biceps tire entre le coude et la main, la charge est à la main $\to$ schéma 2.

> [!question] Quel dessin est juste pour $V(x)$ avec nos conventions ? (S6a p. 38-39)
> Poutre sur deux appuis simples, **avec porte-à-faux de chaque côté**, force vers le bas entre les appuis. Choix A, B, C, D.
> **Réponse : A.** Sur les porte-à-faux sans charge, $V=0$. À l'appui gauche, $V$ **saute vers le haut** de la réaction $R_A$ (force vers le haut $\Rightarrow$ saut positif). À la charge, $V$ saute vers le **bas** de $F$ et change de signe. À l'appui droit, $V$ **remonte** de $R_B$ jusqu'à $0$. Valeurs (force à distance $a$ de l'appui gauche et $b$ de l'appui droit) : $V=\dfrac{Fb}{a+b}$ entre l'appui gauche et la force, puis $-\dfrac{Fa}{a+b}$ (vérifié). Éliminer D (pentes alors qu'il n'y a pas de charge répartie), puis B et C (sauts dans le mauvais sens ou $V\ne0$ sur un porte-à-faux).

> [!question] Où couper la barre BG ? (S6a p. 46-48)
> Barre BG d'une grue (charge 750 lb) : quatre dessins de coupes 1, 2, 3, 4, ou « autre ». Il faut le bon **nombre** et le bon **placement** des coupes.
> **Réponse : dessin 3** (4 coupes, une par zone). Les forces ponctuelles de la barre sont : l'articulation B, l'appui en F, les deux poulies, le câble en G ; on coupe **entre** elles, jamais dessus. Dessin 1 : une coupe passe **sur** la force en F, et aucune entre les deux poulies. Dessin 2 : une coupe passe **sur** la poulie de gauche. Dessin 4 (choisi par 57 % de la classe) : 3 coupes seulement, il manque la zone **entre les deux poulies**.

> [!question] Quel dessin est juste pour $M(x)$ ? (S6b p. 15-17)
> Console encastrée en $x=0$, longueur $a$, $F_2$ en $a/2$ et $F_1$ en $a$ (les deux vers le bas), $F_1>F_2$ (énoncé). Dessins A, B, C, D.
> **Réponse : D.** $V(0)=R_A=F_1+F_2$ ; $M(0)=M_A$ (**négatif**) ; $M(a)=0$ ; $M'=V>0$ partout $\Rightarrow$ $M$ **croissant** ; pente $F_1+F_2$ sur $[0,a/2]$ puis $F_1$ sur $[a/2,a]$ : une cassure avec pente **plus faible** (les deux sont positives). Autres dessins : A est une seule droite (pas de cassure en $a/2$) ; B est constant par morceaux avec un saut (il faudrait un couple externe) ; C est un morceau affine puis horizontal et ne vaut pas $0$ en $x=a$ (bout libre non respecté). Note de correction de la slide : « $M(x=0)=M_A$, $M(x=a)=0$, pente positive ».

> [!question] Vrai ou faux (Complément : réflexes à tester soi-même)
> - « $V$ saute quand il y a un couple externe » : **faux** ($M$ saute).
> - « $M$ saute quand il y a une force ponctuelle » : **faux** ($V$ saute, $M$ a une cassure).
> - « Il faut couper sur la force ponctuelle » : **faux** (S6a p. 40).
> - « La méthode différentielle donne $N$ » : **faux** (S6b p. 5).
> - « Les forces internes à gauche et à droite d'une coupe ont le même sens » : **faux**, même norme, sens opposé (action-réaction).
> - « $M(x)=0$ aux deux extrémités d'une poutre simplement supportée » : vrai, sauf si un couple est appliqué à une extrémité.
> - « Pour calculer les réactions, on peut remplacer la charge répartie par sa résultante » : **vrai** (avant de couper).
> - « Pour calculer $V(x)$ en un point, on peut remplacer la charge répartie par sa résultante **après** la coupe » : **faux**, sauf si on prend la résultante de la partie du morceau isolé seulement.

### Vrai / faux, contrôles rapides
- $V$ **constante** sur une zone sans charge ; $M$ **affine** (pente $=V$).
- Si $V=0$ sur une zone : $M$ est **constant** (flexion « pure » par morceaux).
- Si $V>0$, $M$ **croît** ; si $V<0$, $M$ **décroît**.
- Aire sous $V$ entre deux points $=\Delta M$. Aire sous $q$ $=-\Delta V$.
- $M$ s'annule aux **appuis simples/pivots en bout**, et au **bout libre** d'une console.
- (Complément) À une articulation interne (rotule) : $M=0$.
- En un appui intérieur : $V$ saute de $R$, $M$ **continu**.
- Un saut de $M$ (couple) se lit sur le diagramme comme un **trait vertical** de $M$, sans changement de $V$.
- Si le diagramme de $V$ finit sur une valeur non nulle à un bout **libre** : erreur.
- Contrôle par les réactions : $V(0^+)=R_{A,y}$, $V(L^-)=-R_{B,y}$ ; somme des sauts de $V$ $=$ charge totale (en valeur algébrique).

## À mettre sur le formulaire

- Convention : $N>0$ traction ; $V>0$ : bas à gauche, haut à droite (rotation horaire) ; $M>0$ : concave vers le haut (bas tendu) ; $q>0$ vers le bas.
- Morceau de gauche : $N=-\sum F_x$ ; $V=\sum F_{y,\uparrow}$ ; $M=\sum F_{y,\uparrow}(x-x_i)-\sum M_{ccw}$. Morceau de droite : $V=-\sum F_{y,\uparrow}$ ; $M=\sum F_{y,\uparrow}(x_i-x)+\sum M_{ccw}$.
- $V'=-q$ ; $M'=V$ ; $M''=-q$ ; $V=-\int q$ ; $M=\int V$ (sans bornes).
- Constantes : 1 par région pour $V$, 2 pour $M$ ; bords $V(0^+)=R_A$, $V(L^-)=-R_B$, $M=$ couples appliqués ; continuité de $M$ sauf couple ; saut de $V$ $=$ force vers le haut.
- Saut de $M$ : $-M_0$ pour un couple antihoraire $M_0$ ; $+M_0$ pour un horaire.
- Résultante $F=\int q\,dx$ ; centre $x_C=\frac1F\int xq\,dx$ ; triangle $q=kx$ : $F=kL^2/2$ en $2L/3$.
- Appuis simples : $q$ uniforme $\to M_{max}=qL^2/8$ ; force $F$ au milieu $\to FL/4$. Console : force au bout $\to FL$ ; $q$ uniforme $\to qL^2/2$.
- $q=kx$ sur appuis simples : $V=\frac{kL^2}6-\frac{kx^2}2$, $M=\frac{kL^2x}6-\frac{kx^3}6$, $M_{max}=\frac{\sqrt3}{27}kL^3$ en $L/\sqrt3$.
- Loi de puissance $q_0(x/L)^n$ depuis un bord libre : $V=-\frac{q_0x^{n+1}}{(n+1)L^n}$, $M=-\frac{q_0x^{n+2}}{(n+1)(n+2)L^n}$.
- Où couper : jamais sur une force ponctuelle ; une zone par intervalle ; couper **avec** la charge répartie.

> [!warning] Pièges
> - **Résultante avant la coupe** : on peut l'utiliser pour les réactions, jamais pour $V(x)$ et $M(x)$ en coupant (le résultat est faux de 12 % à 80 %, ou même de signe, selon le point : exemple 4).
> - **Variable muette** : dans $\int_0^x q(u)(x-u)\,du$, $x$ est la **position de la coupe** (constante), $u$ la variable d'intégration.
> - **Mauvais sens de $V$ ou $M$ sur le morceau de droite** : à droite, $V$ est vers le **haut** et $M$ **horaire** (positifs). Une erreur de convention donne un diagramme symétrique.
> - **Sens du saut de $M$** : un couple **antihoraire** fait **baisser** $M$ (avec cette convention) ; horaire, le fait monter. Vérifier avec les valeurs d'un morceau de gauche.
> - **Un seul $x$** : mesurer tous les tronçons depuis la même origine, sinon les raccords de continuité sont faux.
> - **Oublier une zone** : à chaque force ponctuelle, couple, appui ou changement de $q$ correspond une nouvelle zone (QCM de la barre BG : 4 zones).
> - **$M$ nul à l'extrémité d'une poutre simplement supportée** : vrai seulement sans couple appliqué à cette extrémité ; $M(L)=M_e$ sinon.
> - **Extrema** : le maximum de $M$ n'est pas toujours à un zéro de $V$ (il peut être au saut d'un couple, exemple 7, ou sous une force ponctuelle) et pas toujours à l'encastrement.
> - **Charge $q$ vers le haut ou vers le bas** : le cours prend $q>0$ vers le bas, d'où $V'=-q$ ; avec un repère $y$ vers le haut, $q_y=-q$.
> - **Erreurs de la source** (détaillées ci-dessus) : S6b p. 11 ($V(L)=+kL^2/3$ au lieu de $-kL^2/3$), S6b p. 30 (signe $+$ devant l'intégrale), S6a série p. 12 (annotation $-0.5PL$ au lieu de $+0.5PL$), S6a série p. 7 (unités N/m au lieu de N·m), S6a série p. 18 (flèche horizontale étiquetée $A_y$ et deux fois « (a) »).

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 6a.1 | Dessiner les diagrammes des forces et les coupes de 4 poutres (A à D) | Où couper, combien de zones, diagrammes des forces, sens des forces internes (pas de calcul) | normale |
| 6a.2 | Appuis A en $x=5$, B en $x=25$, force 2 kN à gauche, charge 100 N/m sur 14 m | Réactions ($A_y=2990$, $B_y=410$ N), $M(x)$ par sections et par différentielle, $M_{max}=840.5$ N·m | normale |
| 6a.3 | Poutre $4L$, force $2P$, couple $4PL$ en D, charge $P/L$ | Saut de $M$ au couple, constantes d'intégration ; $A_y=3P$, $B_y=P$, $M(2L^\pm)=4PL\to0$, $M_{max}$ local $PL/2$ | ⭐ |
| 6a.4 | Console, $q=q_0x/L$ (a, *optionnel*) et $q=q_0\sqrt{x/L}$ (b, principal) | Intégration de charges non linéaires ; $M(L)=-\tfrac{q_0L^2}6$ et $-\tfrac4{15}q_0L^2$ | normale (4a : *optionnel*) |
| 6a.5 | Retrouver $q$ et $M$ à partir de $V$ (diagramme donné) | Lire un diagramme, saut $\leftrightarrow$ force ponctuelle ; $M(3)=10$ kN·m max, $15$ kN en $x=3$ | normale |
| 6a.6 | Encastrement glissant en A, appui B, charge $w_0$ | Méthode intégrale, conditions aux bords particulières ; $M=\tfrac{w_0}2(L^2-x^2)$ | *optionnel* (marqué OPTIONNEL dans la série) |

## Liens
- [[01_Statique_Diagrammes_Des_Forces]] : réactions, équilibre, diagramme des forces du système complet.
- [[02_Contraintes_Deformations_1D]] : $N\to\sigma=N/A$.
- [[07_Torsion]] : même méthode de coupe (couple interne), mais ici il n'y a pas de torsion.
- [[09_Flexion_Pure_Moment_Quadratique]] : $M(x)\to\sigma_x(y)$.
- [[11_Fleche_Des_Poutres]] : $w''=M/(EI)$ à partir de $M(x)$.
- [[13_Poutres_Hyperstatiques]] : réactions en plus, mêmes diagrammes $V$, $M$.
- [[_MICRO-200]]
