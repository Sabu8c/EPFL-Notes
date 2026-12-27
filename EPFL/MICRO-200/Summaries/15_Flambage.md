---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [9, 10]
source: ["2026_Semaine9b_poutre_energie_def_afterclass.pdf", "2026_Semaine10a_flambage_afterclass.pdf", "2026_Series9c_Solutions.pdf", "CdM 2022_solution Q1 et Q2 1.pdf", "2025Questions_Solutions_Karampinos.pdf"]
tags: [flambage, euler, longueur-effective, rayon-de-giration, elancement, charge-excentrique, formule-secante, bistabilite, methode-energetique, flambage-thermique, coque-mince]
---
# 15 — Flambage

> [!info] Scope
> Semaine 9b partie 2 (S9b, p. 22-44) et semaine 10a (S10a, p. 1-39). Numéros = **pages du PDF** (pastille rouge `pN`).
> Instabilité d'une poutre comprimée, modèle d'Euler, modes, plan de flambage, longueur effective, contrainte critique, rupture vs flambage, coques minces, méthode énergétique, bistabilité, flambage thermique, poutres peu élancées, charges excentriques (formule sécante).
> Série 9c: 9c.1 à 9c.4, **9c.5 optionnelle**. Examens: Karampinos 2022 Q1 (a-c) et 2025 Q1 (a-d). Le flambage est la **question 1 des deux examens**, avec toujours le même squelette: $I$ des deux axes d'une section creuse, $F_{cr}$ dans les deux plans avec le bon $L_{eff}$ et le bon $n$, comparaison des plans, comparaison avec la rupture matériau pour trouver une longueur, puis une question conceptuelle sur la température (2025 seulement).
> Prérequis: [[09_Flexion_Pure_Moment_Quadratique]] ($I_{z,y_0}$, $I_{y,z_0}$, Steiner), [[11_Fleche_Des_Poutres]] ($w''=M_z/EI$), [[13_Poutres_Hyperstatiques]] (appuis), [[05_Deformation_Axiale_Thermique_Energie]] ($\varepsilon_{th}=\alpha\Delta T$), [[06_Transformation_Mohr_Defaillance]] (coefficient de sécurité).
> Exclus de cet examen (autres notes): Castigliano (S9b p. 21, « pas à l'examen »). Le reste de S9b p. 22-44 et S10a est au programme. Les photos (S9b p. 25-26, 40-41; S10a p. 20-22, 27) sont résumées en une ligne.

## Intuition

> [!tip] Une règle en plastique qu'on comprime (S9b, p. 23-24, 27)
> Pousse sur le bout d'une règle posée debout: elle ne s'écrase pas, elle **plie d'un coup**, bien avant que le matériau ne cède. Le flambage est une **instabilité de structure**, pas une rupture de matériau: $\sigma_{flambage}\ll\sigma_{max,mat}$. Une fois pliée, la flèche grandit vite, les contraintes de flexion explosent et la pièce se plastifie ou casse. La flexion se fait **perpendiculairement** à la charge.

> [!tip] La raideur latérale tombe à zéro (S9b, p. 28)
> Sous compression, la poutre résiste de moins en moins à une poussée latérale: $k=\mathrm dF/\mathrm dw$ diminue et vaut **0 à $F_{cr}$**. À $F_{cr}$ n'importe quelle petite perturbation suffit à la faire plier. Dans le langage de l'énergie: le fond de la cuvette $U(w)$ s'aplatit puis devient une bosse (S10a, p. 17).

> [!tip] Elle plie du côté facile (S9b, p. 34)
> Une règle plie dans le sens de sa **plus petite épaisseur**. Donc dans chaque plan on calcule $F_{cr}$ avec le $I$ de ce plan, et on garde le **plus petit**. Mais attention: un appui intermédiaire peut empêcher la poutre de plier dans un plan (il force $n=2$), et alors le plan « facile » n'est plus forcément celui de plus petit $I$. **On compare les $F_{cr}$, pas seulement les $I$.**

> [!tip] Les modes sont des bosses (S9b, p. 32)
> Mode $n$ = $n$ demi-ondes de sinus. Le mode 1 (une bosse) demande le moins de force. On ne peut atteindre $n=2$ que si un appui bloque le milieu: c'est lui qui « force » la deuxième forme.

> [!tip] La longueur effective = la longueur d'une arche (S9b, p. 42)
> $L_{eff}$ est la longueur d'un demi-sinus qui épouse la déformée. Pivot-pivot: $L_{eff}=L$. Encastré-libre: la poutre est une moitié d'arche, $L_{eff}=2L$ (4 fois moins de charge). Encastré-encastré: $L_{eff}=L/2$ (4 fois plus). Une longueur effective courte = poutre plus raide.

> [!tip] Trois régimes (S10a, p. 5, 38)
> Court ($L/r$ faible): on **rompt** à $\sigma_y$, $F=\sigma_yA$ ne dépend pas de $L$. Long ($L/r$ grand): on **flambe** élastiquement, $F_{cr}\propto1/L^2$. Entre les deux: flambage plastique. Le coin entre les deux courbes se trouve à $L_{eff}/r=\pi\sqrt{E/\sigma_y}$.

## Définitions & formules

### Qu'est-ce que le flambage (S9b, p. 22-28)
- **Objectifs** (p. 22): définir le flambage et ses conséquences; calculer $F_{cr}$ selon les supports.
- **Flambage** (*buckling*): instabilité qui apparaît quand une poutre subit une grande déformation, soudaine, sous charge compressive bien plus petite que celle qui atteindrait la contrainte maximale du matériau. Déflexion dans une direction **perpendiculaire** à la charge (p. 23). Exemple: canette écrasée par une presse (p. 23, 26).
- Il mène à la **défaillance de la structure** (elle ne soutient plus la charge), à de grandes contraintes et donc à une rupture ou une déformation plastique (p. 24). Exemple catastrophique: château d'eau sur colonnes élancées, conçu pour une charge verticale (p. 25).
- Flambage **sans** défaillance (p. 26): peau d'un avion (la structure sous-jacente tient); lames de verre à guidages flexibles où le flambage est **bistable** et « enlève la charge ».
- Deux régimes (p. 27): $F<F_{cr}$: la poutre reste droite, $\sigma=F/A$, $\varepsilon=F/EA$ (raccourcissement seul). $F>F_{cr}$: elle devient instable, toute perturbation la fait plier; déformation grande, contraintes qui dépassent vite les seuils; cas (bi)stable: la poutre flambe avec une course limitée.
- Courbes (p. 28): flèche à mi-hauteur $w(L/2)$ en fonction de $F$: $w=0$ jusqu'à $F_{cr}$, puis branche qui monte (la branche pointillée est la solution symétrique, $w<0$). Raideur latérale $k$: constante puis qui s'**effondre à 0** en $F_{cr}$, puis remonte sur la branche déformée.

### Modèle d'Euler, poutre pivot-pivot (S9b, p. 29-31)
Hypothèses: poutre droite, matériau élastique linéaire, $F$ **centrée** (passe par le centroïde), appuis pivot-pivot (le haut peut glisser), **petites déformations** ($\kappa\approx w''$, $w'\ll1$).

Méthode des sections: on coupe la poutre à l'abscisse $x$; l'effort normal est $N=-F$ et la force $F$ (appliquée en A, où $w=0$) a un bras de levier $w(x)$. Donc le moment dépend de la flèche:
$$M_z(x)=-F\,w(x)\qquad\text{(attention: } M(x)\text{ dépend de }w(x)\text{)}$$
Avec $EI\,w''=M_z$:
$$\frac{\mathrm d^2w}{\mathrm dx^2}+\frac{F}{EI}\,w=0\;\Rightarrow\; w(x)=C_1\sin\!\Big(\sqrt{\tfrac{F}{EI}}\,x\Big)+C_2\cos\!\Big(\sqrt{\tfrac{F}{EI}}\,x\Big)$$
Conditions aux limites (p. 30):
1. $w(0)=0\Rightarrow C_2=0$.
2. $w(L)=0\Rightarrow C_1\sin\!\big(\sqrt{F/EI}\,L\big)=0$. Deux cas:
   - $C_1=0$: la poutre **reste droite** ($w\equiv0$), toujours solution.
   - $\sqrt{F/EI}\,L=n\pi$, $n=1,2,3,\dots$: la poutre peut être déformée, $w=C_1\sin(n\pi x/L)$.

$$\boxed{F_{cr}=\Big(\frac{n\pi}{L}\Big)^2EI}\qquad\boxed{\sigma_{cr}=\frac{F_{cr}}{A}=\Big(\frac{n\pi}{L}\Big)^2\frac{EI}{A}}$$
$E$ [Pa], $I$ [$\mathrm m^4$], $L$ [m], $F_{cr}$ [N]. Contrôle dimensionnel: $\mathrm{Pa\cdot m^4/m^2}=\mathrm N$. Pour $F<F_{cr}$: seule $C_1=0$ est possible, poutre droite. Pour $F=F_{cr}$: une forme déformée est possible, mais **$C_1$ est inconnu**. Pour $F>F_{cr}$, la slide met « ??? »: dans ce modèle linéaire il n'y a pas de solution déformée; la poutre est instable (p. 31).

### Pourquoi $C_1$ reste indéterminé (S9b, p. 31, 37)
- L'équation $w''+\frac F{EI}w=0$ est **linéaire et homogène**: si $w$ est solution, $\lambda w$ l'est aussi. Elle fixe donc la **forme** et la **charge** ($F_{cr}$ = valeur propre), jamais l'**amplitude**. $C_1$ peut même être négatif (la poutre plie de l'autre côté).
- La cause: on a utilisé $\kappa\approx w''$ (petits déplacements). Avec la courbure exacte
$$\kappa=\frac1\rho=\frac{\mathrm d\theta}{\mathrm ds}=\frac{w''}{\big[1+(w')^2\big]^{3/2}}$$
l'amplitude est déterminée (p. 37). Trois courbes $F(w)$:
  - **cas idéal simplifié**: palier horizontal à $F_{cr}$ (une infinité de $w$ possibles);
  - **cas idéal sans approximation** (élastica): après $F_{cr}$ la courbe monte très lentement;
  - **poutre non idéale** (défauts, excentricité): courbe continue, qui s'approche de $F_{cr}$ par en dessous.
- (Complément) Dans l'élastica pivot-pivot, $F/F_{cr}=(2K(k)/\pi)^2$ et $w_{max}/L=k/K(k)$ ($K$: intégrale elliptique, $k=\sin(\theta_0/2)$). Pour $F$ juste au-dessus de $F_{cr}$:
$$\frac{w_{max}}{L}\approx\frac{2\sqrt2}{\pi}\sqrt{\frac F{F_{cr}}-1}\approx0.90\sqrt{\frac F{F_{cr}}-1}$$
  Vérifié: 1 % au-dessus de $F_{cr}$ la flèche est déjà $0.09\,L$ (exact $0.089\,L$). **Conséquence pratique:** $F_{cr}$ est la limite de service, on ne peut pas compter sur une réserve après.

### Modes de flambage et supports intermédiaires (S9b, p. 32-33)
L'équation différentielle a une infinité de solutions: modes $n=1,2,3,\dots$ avec $F_n=n^2F_1$ ($F_1<F_2=4F_1<F_3=9F_1<F_4=16F_1$). **On n'atteint $n>1$ que si des supports bloquent les modes inférieurs** (p. 32).

Exemple (p. 33, = série 9c.2): poutre encastrée avec un **support fixe** (barre rouge) au milieu qui bloque le déplacement selon $y$.
- Dans le plan $x$-$y$ (déflexion selon $y$, **$I_z$**): le support bloque $n=1$, donc $n=2$ possible.
- Dans le plan $x$-$z$ (déflexion selon $z$, **$I_y$**): le support ne bloque rien, $n=1$ permis.

> [!warning] Quand la formule « $n$ et $L_{eff}$ » est-elle exacte ? (Complément, vérifié par éléments finis)
> La forme $\big(\frac{n\pi}{L_{eff}}\big)^2EI$ est **exacte** pour un pivot-pivot avec appui intermédiaire à $L/2$ (deux travées pivot-pivot de $L/2$): $n=2$, $L_{eff}=L$, $F=4\pi^2EI/L^2$ (série 9c.4, examen 2025). Pour les autres appuis c'est une **approximation du cours**, non conservative:
>
> | Poutre + appui intermédiaire en $L/2$ | exact $F_{cr}L^2/EI$ | formule du cours ($n=2$, $L_{eff}$ du tableau) | écart |
> |---|---|---|---|
> | pivot-pivot | $4\pi^2=39.48$ | $39.48$ | 0 (exact) |
> | encastré-libre (9c.2) | $6.27\;(=0.635\pi^2)$ | $\pi^2=9.87$ | $+57\,\%$ |
> | encastré-pivot | $51.1$ | $80.8$ | $+58\,\%$ |
> | encastré-encastré | $80.8$ | $157.9$ | $+96\,\%$ |
>
> Pour 9c.2 la formule du cours ($n=2$, $L_{eff}=2L$) donne $F=\pi^2EI_z/L^2$; la valeur exacte est $6.27\,EI_z/L^2$. **À l'examen on utilise la formule du cours** (corrigé officiel), mais sachez que la conclusion « quel plan flambe » peut changer (voir exemple 9c.2).

### Quel plan de flambage ? (S9b, p. 33-36)
Une poutre de section non circulaire plie autour de l'axe de plus petit $I$ (p. 34, 38). Convention (cours et corrigés):

| Plan | Déflexion | Axe neutre | Moment quadratique |
|---|---|---|---|
| $x$-$y$ | selon $y$ | $z$ | $I_{z,y_0}=\int(y-y_0)^2\mathrm dA$ |
| $x$-$z$ | selon $z$ | $y$ | $I_{y,z_0}=\int(z-z_0)^2\mathrm dA$ |

$$F_{cr,xy}=\Big(\frac{n_{xy}\pi}{L_{eff,xy}}\Big)^2EI_{z,y_0},\qquad F_{cr,xz}=\Big(\frac{n_{xz}\pi}{L_{eff,xz}}\Big)^2EI_{y,z_0},\qquad F_{cr}=\min(F_{cr,xy},F_{cr,xz})$$
Le plan de flambage est celui du **minimum**. Lame mince (p. 34): $I_z\ll I_y$, flèche en $y$ (dessin: « flèche en $y$, donc $I_z$; flèche en $z$, donc $I_y$ »). Les quiz de la slide p. 35-36: à même aire $A$ et même longueur, le tube qui flambe en dernier est celui de plus grand diamètre (voir Réflexes QCM).

### Contrainte critique, rayon de giration, élancement (S9b, p. 38-39)
$$\boxed{F_{cr}=\Big(\frac{n\pi}{L}\Big)^2EI}\;\to\;\boxed{\sigma_{cr}=\pi^2E\Big(\frac{nr}{L}\Big)^2},\qquad \boxed{r^2=\frac IA}$$
- $r=\sqrt{I/A}$ [m]: **rayon de giration** (*radius of gyration*). Il mesure « l'épaisseur de la poutre dans le sens du mouvement » (p. 39). Même $\sigma_{cr}$ si même $r$, quelle que soit l'aire.
- $L/r$ (avec $L_{eff}$ dans le cas général): **coefficient d'élancement** (*slenderness ratio*), sans unité. $\sigma_{cr}=\pi^2E/(L_{eff}/r)^2$: grand $L/r$, petit $\sigma_{cr}$.
- Prendre $I_y$ ou $I_z$ du **bon axe**. Section rectangle ($a$ selon $z$, $b$ selon $y$ comme sur la slide p. 39): $I_z=\dfrac{ab^3}{12},\ r_z=\dfrac b{2\sqrt3}$ et $I_y=\dfrac{ba^3}{12},\ r_y=\dfrac a{2\sqrt3}$; $\dfrac Lr=\dfrac{2\sqrt3L}b$ si flambage selon $y$, $\dfrac{2\sqrt3L}a$ si selon $z$.
- Autres rayons (recalculés): disque plein de rayon $R$: $r=R/2$. Tube mince ($t\ll R$): $r=R/\sqrt2$. Tube épais: $r^2=(R_{ext}^2+R_{int}^2)/4$. Rectangle: $r=b/(2\sqrt3)=0.289\,b$.

### Longueur effective (S9b, p. 41-44)
Pour d'autres appuis, on garde la formule d'Euler avec la **longueur effective** $L_{eff}$ (p. 42):
$$\boxed{F_{cr}=\Big(\frac{\pi}{L_{eff}}\Big)^2EI}\qquad\boxed{\sigma_{cr}=\pi^2E\Big(\frac r{L_{eff}}\Big)^2}$$

| Appuis (*Pinned* = pivot, *Fixed* = encastrement, *Free* = libre) | $L_{eff}$ | $F_{cr}$ | $F_{cr}$ relatif |
|---|---|---|---|
| Pivot-pivot (a) | $L$ | $\pi^2EI/L^2$ | 1 |
| Encastré-libre (b) | $2L$ | $\pi^2EI/(4L^2)$ | 1/4 |
| Encastré-encastré (c) | $0.5\,L$ | $4\pi^2EI/L^2$ | 4 |
| Encastré-pivot (d) | $0.699\,L$ | $2.046\,\pi^2EI/L^2$ | 2.046 |

- Vérifié (éléments finis et racines): $L_{eff}/L=2.000,\ 0.500,\ 0.6992$. Pour encastré-pivot, $\tan(kL)=kL$ donne $kL=4.4934$, $L_{eff}/L=\pi/4.4934=0.699$. La table de la série 9c écrit $0.707$ (approximation, facteur $1/0.707^2=2.0$ au lieu de 2.046).
- (Complément) $L_{eff}$ = distance entre deux **points d'inflexion** ($M=0$) de la déformée: c'est la longueur de l'arche d'un pivot-pivot équivalent.
- (Complément) Autres cas, vérifiés: encastré-glissant ($L_{eff}=L$), glissant-pivot ($2L$). Les cas « Free-Free », « Pinned-Free », « Guided-Free », « Guided-Guided » de la table de la série 9c (valeurs 1.0 ou 2.0) sont des **mécanismes** sans raideur latérale: ne pas les utiliser.
- Expérience (p. 41): quatre colonnes identiques avec appuis différents chargées de masses; celle encastrée-libre cède en premier.
- Photos (p. 40): grue, piles de pont: colonnes dimensionnées au flambage.

### Rupture du matériau ou flambage ? (S10a, p. 3-5)
Sous une charge, une poutre cède de deux façons:
1. **Rupture** (propriété du matériau): $\sigma=F/A$ atteint $\sigma_{rupture}$; ne dépend **pas de $L$**, dépend de $A$.
2. **Flambage** (structurel): $\sigma_{flambage}=\Big(\dfrac{n\pi}L\Big)^2\dfrac{EI}A\sim\pi^2E\big(\dfrac rL\big)^2$ (dépend de $L$ et $I$).

Avec coefficient de sécurité $SF$ (p. 7, 9, 10):
$$F_{max,mat}=\frac{\sigma_yA}{SF},\qquad F_{max,flamb}=\frac{F_{cr}}{SF},\qquad F_{adm}=\min(F_{max,mat},F_{max,flamb})$$
La plus petite des deux gouverne.

**Longueur de croisement** (même $F$ pour les deux défaillances, $SF$ s'élimine): $\sigma_{cr}=\sigma_y$,
$$\boxed{\Big(\frac{L_{eff}}r\Big)^*=\pi\sqrt{\frac E{\sigma_y}}}$$
Acier $E=200$ GPa, $\sigma_y=250$ MPa: $(L_{eff}/r)^*=88.9$. Pour $L_{eff}/r>88.9$, flambage; pour $L_{eff}/r<88.9$, rupture (c'est le coin entre le palier $\sigma_y$ et la courbe d'Euler, slides p. 4-5, où il est lu « vers 90-100 »).

Valeurs d'Euler (acier, MPa): $L_{eff}/r=100:\ 197.4$; $150:\ 87.7$; $200:\ 49.3$; $250:\ 31.6$. À $L_{eff}/r=50$ et $75$, Euler donne 790 et 351 MPa, au-dessus de $\sigma_y$: c'est la rupture qui gouverne.

### Parois minces et flambage de coque (S10a, p. 13-14)
- Une paroi mince donne un grand $I$ pour une petite section, donc une grande résistance au flambage (S9b p. 35-36 et S10a p. 13). À aire égale, un tube de rayon $kR$ comparé au disque plein de rayon $R$: $I_{tube}/I_{plein}=2k^2-1$, soit 1, 7, 17 pour $k=1,2,3$ (tubes de diamètre $D$, $2D$, $3D$ quand l'aire est celle du plein de diamètre $D$). Tube mince $R_t$: $I=\pi R_t^3t$, $r=R_t/\sqrt2$.
- Mais en réalité le flambage devient **local** (plissement de la paroi).
- **Flambage de coque** (*shell buckling*, p. 14): cylindre mince en compression axiale, motifs en anneaux ou en damier:
$$\sigma_{crit,shell}=\frac{E}{\sqrt{3(1-\nu^2)}}\,\frac tR$$
$t$: épaisseur, $R$: rayon, $\nu$: Poisson. Pour $\nu=0.3$: $\sigma_{crit,shell}=0.605\,E\,t/R$. En pratique de **petits défauts réduisent beaucoup** la contrainte critique: le rapport mesuré/prédit descend à 0.2-0.8, et la règle empirique de conception (Seide 1960) est $1-0.893\big(1-e^{-\sqrt{R/t}/16}\big)$: $0.585$ ($R/t=100$), $0.476$ (200), $0.363$ (400), $0.231$ (1000).
- Exemple (F2, p. 10-12): tube creux, deux critères, voir Exemples.

### Calcul par l'énergie (S10a, p. 16-17)
Énergie totale d'une poutre qui a flambé:
$$U_{tot}=U_{méc}+U_{charge}=\frac12\int_0^LEI\,w''(x)^2\,\mathrm dx\;-\;F\,\delta$$
$\delta$: **raccourcissement** de la poutre, $\delta=\tfrac12\int_0^Lw'^2\,\mathrm dx\ge0$. Pour une petite charge la position stable est $w=0$, $\delta=0$. Quand $F$ augmente, $w=0$ devient un **maximum local** d'énergie et des solutions stables avec $\delta>0$ apparaissent (modes flambés). On calcule $U_{tot}$, on cherche ses minima et maxima: cela donne aussi les flèches après flambage.

> [!warning] Signe de $F\delta$
> La slide p. 16 écrit $+F\delta$ avec « $\delta$: déplacement selon $x$ du point B ». Avec $x$ vers le haut et $F$ vers le bas, $\delta$ ainsi défini est **négatif** quand la poutre se raccourcit, ce qui rend $F\delta$ négatif. Écrit avec le raccourcissement positif, c'est $-F\delta$. La slide dit aussi « stables avec $\delta>0$ »: c'est le raccourcissement en valeur absolue.

Illustration (Complément, recalculée): essai $w=a\sin(\pi x/L)$.
$$U_{méc}=\frac{\pi^4EI\,a^2}{4L^3},\quad\delta=\frac{\pi^2a^2}{4L},\quad U_{tot}=\frac{\pi^2a^2}{4L^3}\big(\pi^2EI-FL^2\big)$$
Le coefficient de $a^2$ change de signe à $F=\pi^2EI/L^2=F_{cr}$: on retrouve Euler. Pour $F<F_{cr}$ c'est une cuvette (stable), pour $F>F_{cr}$ une bosse en $w=0$. Les termes d'ordre 4 en $a$ (courbure et raccourcissement exacts) ajoutent un $+B\,a^4$ qui crée deux minima, d'amplitude $\propto\sqrt{F-F_{cr}}$ (voir $0.9\sqrt{F/F_{cr}-1}$ plus haut).

Les quatre cuvettes de la slide p. 17 ($U$ vs $w(L/2)$), pour $F_1<F_2<F_3<F_4$: $F_1\sim0$ cuvette étroite; $F_2$ plus large; $F_3$ plate au fond ($F_3=F_{cr}$); $F_4$ **double puits** avec bosse en $w=0$.

### Poutres bistables (S10a, p. 15, 18-21)
Quand $F>F_{cr}$ le profil d'énergie a deux minima ($\pm w$, positions **stables**) séparés par une bosse en $w=0$ (position **instable**), p. 18. Force et raideur du système: $F_{sys}=-\mathrm dU/\mathrm dw$ et $k_{sys}=\mathrm dF/\mathrm dw$ (la slide les note ainsi); $k$ est positif au fond d'un puits, **nul** quand le fond est plat ($F=F_{cr}$), **négatif** sur la bosse.
- Paysage d'énergie p. 19: plusieurs vallées stables, barrière d'énergie $\Delta U$ à fournir pour passer d'une vallée à l'autre. Exemple: épingles à cheveux.
- Applications (une ligne chacune): outil médical en verre pour percer une veine rétinienne et injecter (labos S. Henein, Y. Bellouard, p. 20); échappement à force constante en horlogerie (lame de silicium bistable qui accumule l'énergie jusqu'à un seuil proche de l'instabilité et la transmet toujours identique, p. 21).
- Canette écrasée (p. 26): après flambage, déformation plastique; la position $w=0$ est instable.

### Flambage thermique (S10a, p. 22-25)
Pourquoi: si la poutre est **bloquée axialement aux deux bouts**, la dilatation libre $\alpha\Delta T$ est empêchée et crée une compression $\sigma=E\alpha\Delta T$ (si $\alpha\Delta T>0$). Si elle atteint $\sigma_{cr}$, la poutre flambe (exemple: rails en été, p. 22).
$$\boxed{\sigma_{cr,th}=\alpha\,\Delta T\,E=\pi^2E\Big(\frac r{L_{eff}}\Big)^2}\;\Rightarrow\;\boxed{\Delta T_{flamb}=\frac{\pi^2}\alpha\Big(\frac r{L_{eff}}\Big)^2}$$
$\Delta T$ pour flambage **ne dépend pas de $E$** (il se simplifie). Il diminue comme $1/L_{eff}^2$.

> [!warning] Condition indispensable
> Le flambage thermique n'existe que si **les deux extrémités sont bloquées axialement**. Un appui qui laisse glisser (rouleau, articulation mobile) ne crée aucune contrainte: la barre s'allonge librement et ne flambera **jamais**, quelle que soit $\Delta T$. C'est la réponse de 9c.1 et de l'examen 2025 Q1d (appuis B et C sans contrainte axiale).

### Flambage plastique et poutres peu élancées (S10a, p. 26-28, 38)
- Pour $L/r$ pas $\gg1$ (poutre trapue, p. 27): contrainte dans une poutre pliée sous $F$ axial, avec $M(x)=-Fw(x)$:
$$\sigma_{courbure}(x,y)=\frac{F\,w(x)}{I}(y-y_0),\qquad \sigma_{comp,max,courbure}=\frac{F\,t}{2I}\,w(x)$$
$t$: épaisseur dans le sens de flexion ($c=t/2$). S'ajoute à $-F/A$. Si $t/L$ est grand, la contrainte due à la courbure est forte même pour de petites flèches: **défaillance par déformation plastique** (p. 28).
- Résumé (p. 38): longues poutres, $L/r$ grand: flambage à faible contrainte. Courtes, $L/r$ faible: rupture du matériau. Intermédiaires: **flambage plastique**. Le cours ne donne pas de formule pour le régime intermédiaire.

### Charge excentrique, formule sécante (S10a, p. 29-37)
Jusqu'ici $F$ passe par le centroïde. En pratique elle est décalée de $e$ (excentricité). On modélise par **$F$ centrée + moment $M_0=F\,e$** aux appuis (p. 30; tout ensemble de forces se réduit à une résultante et un moment, mais le moment dépend du point choisi).

La poutre se déforme dès les petites charges (moment non nul). Moment de flexion et équation (p. 31):
$$M_z(x)=F\,e-F\,w(x),\qquad EI\,w''=M_z\;\Rightarrow\;w''+\frac F{EI}\,w=\frac F{EI}\,e$$
Équation **inhomogène**; solution $w=C_1\sin\beta x+C_2\cos\beta x+e$, $\beta=\sqrt{F/EI}$. Conditions $w(0)=w(L)=0$ (p. 32):
$$w(x)=-e\Big[\tan\!\Big(\beta\frac L2\Big)\sin\beta x+\cos\beta x-1\Big]$$
Si $e=0$ on retombe sur $w=C_1\sin\beta x$ ou $w=0$. Ici les constantes **sont** déterminées (pas d'indétermination de $C_1$).

Flèche maximale (à mi-longueur, avant le flambage, p. 33; $\sec=1/\cos$):
$$\boxed{\lvert w\rvert_{max}=e\left[\sec\!\Big(\sqrt{\tfrac F{EI}}\,\tfrac L2\Big)-1\right]=e\left[\sec\!\Big(\frac\pi2\sqrt{\tfrac F{F_{cr}}}\Big)-1\right]}$$
$\sec\theta\to\infty$ pour $\theta=\pi/2$, donc pour $\sqrt{F_{cr}/EI}\,L/2=\pi/2$ (p. 34):
$$F_{crit}=\pi^2\frac{EI}{L^2}$$
**Le même $F_{cr}$ que sans excentricité**, mais la déflexion commence dès $F>0$ (courbes $P$ vs $w(L/2)$ qui montent asymptotiquement vers $P_{cr}$ pour $e_2>e_1>0$).

Contrainte maximale (p. 35): $M_{max}=F\,e+F\lvert w\rvert_{max}=F\,e\,\sec\!\big(\frac\pi2\sqrt{F/F_{cr}}\big)$. La contrainte maximale est **compressive**, côté concave:
$$\sigma_{max}=-\frac FA-\frac{M_{max}\,c}{I}=-\frac FA\left(1+\frac{A\,e\,c}{I}\sec(\cdot)\right)$$
et avec $r^2=I/A$ (p. 36):
$$\boxed{\sigma_{max}=-\frac FA\left[1+\frac{e\,c}{r^2}\,\sec\!\Big(\frac L{2r}\sqrt{\frac F{EA}}\Big)\right]}$$
Vérification: $\frac L{2r}\sqrt{\frac F{EA}}=\frac L2\sqrt{\frac F{EAr^2}}=\frac L2\sqrt{\frac F{EI}}$. $c$: distance maximale à l'axe neutre; $ec/r^2$: rapport d'excentricité, typiquement 0 à 3, souvent $<1$. $\lvert\sigma_{max,compression}\rvert>\lvert\sigma_{max,traction}\rvert$ car la force axiale est compressive.

Lecture du graphe $F/A$ vs $L/r$ pour $\sigma_{fail}=250$ MPa, $E=200$ GPa (p. 36), courbes de $\sigma_{max}=\sigma_{fail}$ pour $ec/r^2$ de 0 à 1.5 (recalculé):

| $ec/r^2$ | $L/r\to0$ | 50 | 100 | 150 | 200 |
|---|---|---|---|---|---|
| 0 (Euler) | 250 | 250 | 197 | 88 | 49 |
| 0.2 | 208 | 195 | 139 | 78 | 47 |
| 0.6 | 156 | 142 | 103 | 65 | 42 |
| 1.0 | 125 | 113 | 85 | 57 | 39 |

$F/A$ en MPa. $F$ doit rester **sous la courbe** (« ligne rouge »). L'excentricité a un effet relatif plus fort sur les poutres peu élancées. La contrainte maximale admissible $F/A$ diminue quand $L/r$ augmente. À $L/r\to0$: $F/A=\sigma_{fail}/(1+ec/r^2)$.

(Complément) Approximation usuelle $\sec\big(\frac\pi2\sqrt f\big)\approx1/(1-f)$ avec $f=F/F_{cr}$ (non donnée dans le cours): $f=0.25$: 1.414 contre 1.333; $0.5$: 2.25 contre 2.0; $0.9$: 12.4 contre 10. Pour $f$ petit: $\lvert w\rvert_{max}\approx\frac{\pi^2}8\,e\,\frac F{F_{cr}}=1.23\,e\,f$.

## Méthodes

> [!abstract] 1. Charge critique d'une poutre à section creuse (examen 2022 Q1a-b, 2025 Q1a-b; 9c.2, 9c.4)
> 1. **Axes neutres**: par symétrie $y_0=z_0=0$ (centre du rectangle), sinon calcul du centroïde.
> 2. **$I_{y,z_0}$ et $I_{z,y_0}$**: rectangle plein moins le trou ($I=wh^3/12$, $w$ la largeur, $h$ la hauteur **dans la direction de $y$ ou $z$ concernée**). Trou décalé de $d$: Steiner $I_{trou}=I_{c}+A_{trou}d^2$, où $d$ est la distance **selon la coordonnée au carré** ($z$ pour $I_y$, $y$ pour $I_z$).
> 3. **Appuis par plan**: pour $x$-$y$ et $x$-$z$ séparément, écrire $L_{eff}$ (tableau) et $n$ (un appui intermédiaire bloquant la déflexion dans ce plan donne $n=2$).
> 4. **$F_{cr}$ par plan**: $F_{cr,xy}=(n\pi/L_{eff})^2EI_{z,y_0}$; $F_{cr,xz}=(n\pi/L_{eff})^2EI_{y,z_0}$.
> 5. **Minimum**: le plan de flambage est celui de plus petite charge. Nommer le plan et le mode.
> 6. Garder le **résultat symbolique** (aucun point pour un résultat uniquement numérique).

> [!abstract] 2. Rupture ou flambage, longueur $L_1$ de croisement (examens 2022 Q1c, 2025 Q1c; F1, F2; 9c.2c)
> 1. $F_{mat}=\sigma_yA$ (avec $A$ **de la section creuse**, trou déduit).
> 2. $F_{flamb}=F_{cr}$ du plan trouvé en 1.
> 3. Égaler, isoler $L$: $L_1=\dfrac{n\pi}{L_{eff}/L}\sqrt{\dfrac{EI}{A\sigma_y}}$.
> 4. Interprétation: $L>L_1$ flambage, $L<L_1$ rupture. Avec $SF$: appliquer le même $SF$ aux deux (le croisement ne change pas); pour une longueur donnée, comparer $\sigma_y A/SF$ et $F_{cr}/SF$.
> 5. Contrôle: $L_{eff}/r=\pi\sqrt{E/\sigma_y}$.

> [!abstract] 3. Flambage thermique, question conceptuelle (clicker, 9c.1, 2025 Q1d)
> 1. Les **deux** extrémités sont-elles bloquées axialement ? Sinon, **non**, jamais.
> 2. Si oui: $\Delta T_{flamb}=\dfrac{\pi^2}\alpha\Big(\dfrac r{L_{eff}}\Big)^2=\dfrac{\pi^2}\alpha\dfrac{I}{AL_{eff}^2}$ avec le **plus petit $I$** et le bon $L_{eff}$ (pas de $E$).

> [!abstract] 4. Poutre en compression avec une charge excentrique (9c.5, exemple HE320A)
> 1. Réduire les forces à une force $F=\sum F_i$ au centroïde plus un moment, puis $e=M/F$.
> 2. $F/A$, $ec/r^2$ ($r^2=I/A$ ou $r$ donné).
> 3. Argument de la sécante $u=\dfrac L{2r}\sqrt{\dfrac F{EA}}$ (**radians**). $\sec u=1/\cos u$.
> 4. $\sigma_{max}$ en valeur absolue, $SF=\sigma_y/\sigma_{max}$ (définition du corrigé). Valeur numérique à la fin.

> [!abstract] 5. Structure complète: trois défaillances possibles (9c.3)
> 1. Équilibre (réactions) pour avoir les efforts dans chaque pièce.
> 2. Pour chaque pièce, **trois tests**: (i) flambage de la colonne, (ii) rupture de la colonne ($\sigma=N/A$), (iii) rupture de la poutre horizontale en flexion ($\sigma=M_{max}c/I$).
> 3. Chaque test donne une valeur limite de la charge ($n$ personnes/m); la plus **petite** gouverne et dit le mode (structurel ou matériau).
> 4. Quand on change une longueur, vérifier **tous** les tests, pas seulement celui qu'on étudie.

> [!abstract] 6. Dimensionner une paroi (F2)
> Critère 1 (rupture): $\sigma_{charge}=F/A\le\sigma_y/SF$. Critère 2 (flambage): $F_{cr}\ge SF\cdot F$. Calculer l'épaisseur pour chacun, prendre la **plus grande**. Comparer $\sigma_{charge}$ à $\sigma_{cr}/SF$, pas à $\sigma_y/\sigma_{cr}$ (S10a p. 12).

> [!abstract] 7. Question QCM « laquelle flambe la première / supporte le plus » (clickers)
> $F_{cr}\propto EI/L_{eff}^2$. Comparer les produits $I/L_{eff}^2$. À aire et longueur égales, c'est $I$ (donc le $r$) qui décide; une paroi mince gagne. Aux appuis: encastré-libre est le plus faible des quatre.

## Exemples

> [!example] Examen 2022 Q1 — Poutre creuse encastrée-libre, $L_1$ (10 pts)
> Poutre mono-matériau de longueur $L$ encastrée en A (fig. 1.1), force axiale $F$ au bout libre. Section rectangulaire $2a\times2b$ avec trou $a\times b$ centré (fig. 1.2, $a<b$, $2a$ selon $z$, $2b$ selon $y$). $E$, $\sigma_{yield}$.
> **a) (1 pt)** La section est symétrique: $y_0=0$, $z_0=0$ (centre du rectangle).
> **b) (3 pts)** Rectangle moins trou, $I=wh^3/12$:
> $$I_{y,z_0}=\frac{2b(2a)^3}{12}-\frac{b\,a^3}{12}=\frac{15}{12}\,b\,a^3=\frac54\,ba^3,\qquad I_{z,y_0}=\frac{2a(2b)^3}{12}-\frac{a\,b^3}{12}=\frac54\,ab^3$$
> Variante par intégrales: $I_{y,z_0}=\int_{-b}^{b}\!\int_{-a}^{a}z^2\,\mathrm dz\,\mathrm dy-\int_{-b/2}^{b/2}\!\int_{-a/2}^{a/2}z^2\,\mathrm dz\,\mathrm dy$, même résultat. Aire: $A=4ab-ab=3ab$.
> **c) (6 pts)** $a<b\Rightarrow I_y<I_z$: on prend $I_y$ (plan $x$-$z$). Encastré-libre: $L_{eff}=2L$, $n=1$:
> $$F_{cr}=\Big(\frac{\pi}{2L}\Big)^2E\,\frac54ba^3=\frac{5\pi^2}{16}\,\frac{E\,b\,a^3}{L^2}$$
> (Le corrigé écrit $\frac{15}{48}\pi^2$, identique.) Rupture: $F_{rupt}=A\sigma_y=3ab\,\sigma_{yield}$. Égalité:
> $$\frac{15}{48}\pi^2\frac{Eba^3}{L_1^2}=3ab\,\sigma_{yield}\;\Rightarrow\;\boxed{L_1=\pi a\sqrt{\frac5{48}\frac E{\sigma_{yield}}}}\;\;(=1.014\,a\sqrt{E/\sigma_{yield}})$$
> Contrôle: $r_y^2=I_y/A=5a^2/12$ et $2L_1/r_y=\pi\sqrt{E/\sigma_y}$ redonne le même $L_1$. Numérique (acier, $E/\sigma_y=800$): $L_1\approx28.7\,a$. Pour $L>L_1$ la poutre flambe avant de rompre. Il n'y a pas de question sur la température dans cet énoncé.

> [!example] Examen 2025 Q1 — Section creuse carrée, appui intermédiaire, température
> Énoncé non disponible (corrigé manuscrit seul). Reconstitué (donnée reconstituée): poutre de longueur $L$, section carrée $2b\times2b$ avec trou carré $b\times b$ centré; appuis qui donnent $L_{eff}=L$ dans les deux plans, avec un appui intermédiaire qui bloque $n=1$ dans le plan $x$-$y$ (donc $n=2$); $\sigma_{yield}=E/2$ (déduit de $F_{mat}=3b^2E/2$).
> **a)** Symétrie: $y_0=z_0=0$.
> $$I_{y,z_0}=I_{z,y_0}=\frac{(2b)^4}{12}-\frac{b^4}{12}=\frac{15b^4}{12}=\frac54\,b^4$$
> **b)** $F_{cr}=\dfrac{n^2\pi^2EI}{L_{eff}^2}$ (le corrigé oublie le carré sur $L_{eff}$ dans la **première** formule, voir le warning plus bas). Plan $x$-$y$ ($I_{z,y_0}$, $n=2$, appui) et plan $x$-$z$ ($I_{y,z_0}$, $n=1$):
> $$F_{cr,xy}=\frac{4\pi^2EI_{z,y_0}}{L^2}=\frac{5\pi^2Eb^4}{L^2},\qquad F_{cr,xz}=\frac{\pi^2EI_{y,z_0}}{L^2}=\frac{5\pi^2Eb^4}{4L^2}$$
> $F_{cr,xy}>F_{cr,xz}$ (rapport 4, car $I_y=I_z$ et $n^2=4$): **la poutre flambe dans le plan $x$-$z$**, $F_{cr}=\dfrac{5\pi^2Eb^4}{4L^2}$. Ici les $I$ sont égaux: c'est seulement $n$ qui décide.
> **c)** $A=(2b)^2-b^2=3b^2$. $F_{cr,mat}=A\sigma_{yield}=\tfrac32b^2E$. Égalité avec le flambage:
> $$3b^2\sigma_y=\frac{5\pi^2Eb^4}{4L^2}\;\Rightarrow\;\frac Lb=\pi\sqrt{\frac{5E}{12\sigma_y}}\;\xrightarrow{\ \sigma_y=E/2\ }\;\frac Lb=\pi\sqrt{\frac56}=2.87$$
> (Dans le corrigé le $\pi$ est écrit comme un « $n$ » manuscrit: $L/b=\sqrt{5/6}\,\pi$.)
> **d)** « Y a-t-il flambage thermique ? » **Non**: les supports en B et C n'imposent aucune contrainte à l'allongement parallèle à $x$; la poutre se dilate librement. (Si les deux bouts étaient bloqués: $\Delta T=\pi^2r^2/(\alpha L^2)=5\pi^2b^2/(12\alpha L^2)$ avec $r^2=5b^2/12$ et le plan $n=1$; à $L/b=\pi\sqrt{5/6}$ on trouve $\alpha\Delta T=0.5=\sigma_y/E$.)

> [!warning] Erreur de l'examen 2025, p. 1 (solution manuscrite)
> La première formule est écrite $F_{cr}=\dfrac{n^2\pi^2EI}{L_{eff}}$: il **manque le carré** sur $L_{eff}$. Les lignes suivantes (« $\dfrac{4\pi^2EI_z}{L^2}$ ») sont correctes. Formule juste: $F_{cr}=n^2\pi^2EI/L_{eff}^2$. La slide S9b p. 42 donne bien $(\pi/L_{eff})^2EI$.

> [!example] Exemple F1 — Colonne rectangulaire pivot-pivot, $SF=2$ (S10a, p. 6-9)
> $b=12$ cm, $d=50$ cm, $E=200$ GPa, $\sigma_y=250$ MPa, $SF=2$. a) $L=5$ m: charge max ? b) $F=79$ kN: $L$ max ? c) direction de flexion ?
> **Section:** $A=bd=0.06\ \mathrm m^2$, $I_z=\dfrac{b^3d}{12}=7.2\cdot10^{-5}\ \mathrm m^4$, $I_y=\dfrac{d^3b}{12}=1.25\cdot10^{-3}\ \mathrm m^4$ ($I_y/I_z=17.4$).
> **Matériau:** $F_{max,mat}=\dfrac{\sigma_y}{SF}A=7.5$ MN (ne dépend pas de $L$).
> **Flambage:** (plus petit $I$: $I_z$, déflexion en $y$)
> $$F_{max,flamb}=\frac{F_{cr}}{SF}=\frac12\frac{\pi^2EI_z}{L^2}=\frac{\pi^2Eb^3d}{24\,L^2}=288\pi^2\ \mathrm{kN}=2.84\ \mathrm{MN}$$
> $2.84<7.5$ MN: **défaillance par flambage**, charge max $2.84$ MN. ($\sigma=47$ MPa seulement, $L/r=144>88.9$.)
> **b)** $79\ \mathrm{kN}\ll7.5$ MN: flambage. $F=\dfrac{\pi^2EI_z}{2L^2}\Rightarrow L_{crit}=\sqrt{\dfrac{\pi^2EI_z}{2F}}=\mathbf{30.0\ m}$.
> **c)** Dans les deux cas la flexion se fait dans la **dimension la plus mince**, $b$ (plan $x$-$y$, axe neutre $z$, $I_z$).
> Remarque: à $L=5$ m la charge de flambage est ~2.6 fois plus petite que celle de rupture; à 30 m elle est **95 fois** plus petite (79 kN contre 7.5 MN). Croisement: $L^*=88.9\times r_z=88.9\times0.0346=3.08$ m.

> [!warning] Erreurs de la slide S10a, p. 9 (F1)
> La slide écrit $L_{crit}\approx15$ m et « 0.079 MN flambage à 15 m »: la valeur de son expression est **$29.99\approx30$ m**. À 15 m, la charge admissible vaut $316$ kN, pas $79$ kN. Elle écrit aussi « 7.7 MN pour rupture » alors que la p. 7 donne $7.5$ MN ($=125\ \mathrm{MPa}\times0.06\ \mathrm m^2$).

> [!example] Exemple F2 — Cylindre creux encastré-libre, épaisseur minimale (S10a, p. 10-12)
> $R=7.07$ cm (rayon extérieur), $L=3.1416$ m, $E=200$ GPa, $\sigma_y=250$ MPa, $F=250$ kN, $SF=2$, $L_{eff}=2L$.
> **Critère 1 (rupture, $t\ll R$):** $\sigma=\dfrac F{2\pi Rt}\le\dfrac{\sigma_y}2\Rightarrow t_{min,rupt}=\dfrac F{\pi R\sigma_y}=\mathbf{4.50\ mm}$ (exact avec $A=\pi(R^2-(R-t)^2)$: 4.66 mm).
> **Critère 2 (flambage):**
> $$F_{cr}=\Big(\frac\pi{2L}\Big)^2E\,\frac\pi4\big[R^4-(R-t)^4\big]\ge2F\;\Rightarrow\;t=R-\Big(R^4-\frac{32FL^2}{\pi^3E}\Big)^{1/4}=\mathbf{11.5\ mm}$$
> Il faut donc $t\ge11.5$ mm (la plus grande des deux). Contrôle: pour $t=11.54$ mm, $F_{cr}/F=2.00$ et $\sigma_{charge}=53.1$ MPa, $\sigma_{cr}=106.2$ MPa. (Avec $I\approx\pi R^3t$ mince on trouverait 9.0 mm: $t/R=0.16$ n'est pas assez petit.)

> [!warning] Erreur de la slide S10a, p. 11 (F2)
> La slide donne $t_{min,rupture}=4$ mm. Le calcul $F/(\pi R\sigma_y)$ donne **4.50 mm**. Arrondir à 4 mm serait non sécuritaire (4.5 mm par excès). Le résultat final (11.5 mm) n'est pas affecté.

> [!example] Exemple S10a p. 13 — Quelle poutre supportera la plus grande charge (n=1) ?
> À même $A$ et $L$: $F_{cr}\propto I$. Disque plein $r=R/2$; tube mince $r=R_t/\sqrt2$. $\sigma_{flamb}=\pi^2E(r/L)^2$.
> Pour un tube de rayon $3R$ (diamètre $3D$) contre le plein de rayon $R$: $\dfrac{r_{3R}^2}{r_{1R}^2}=\dfrac{(3R)^2/2}{R^2/4}=18$ (tube mince), **17** avec le calcul exact à aire égale ($2k^2-1$, $k=3$).

> [!warning] Erreur de la slide S10a, p. 13
> La slide écrit $\sigma_{flambage,3R}=\dfrac9{\sqrt2}\sigma_{flambage,1R}\approx6.4\,\sigma_{flambage,1R}$. Comme $\sigma\propto r^2$, le rapport est $(3/\sqrt2)^2/(1/2)^2=18$ (tube mince) ou 17 (exact): ni 6.4, ni $9/\sqrt2$. La réponse du quiz (3D) ne change pas.

> [!example] Série 9c.1 — Barre AB soumise à une élévation de température
> Barre $L=1$ m, $E=200$ GPa, $\alpha=10^{-6}\ \mathrm K^{-1}$, appui articulé en A et **rouleau** en B, moment quadratique $I$ donné, sans effet sur la réponse (fig. 9c.1.1). Pour quel $\Delta T$ flambe-t-elle ?
> Le support droit (rouleau) n'impose aucune contrainte horizontale: la barre s'allonge librement, pas de contrainte. **Elle ne flambera jamais**, quel que soit $\Delta T$.

> [!example] Clicker S10a p. 24-25 — $\Delta T$ pour flambage, deux bouts bloqués
> $L/r=100$, $\alpha=10^{-6}\ \mathrm K^{-1}$, $E=200$ GPa; poutre pivot-pivot entre deux murs ($L_{eff}=L$). Choix: A $100$ K; B $100\pi^2$ K; C $2\pi^2$ K; D aucune.
> $$\Delta T=\frac{\pi^2}\alpha\Big(\frac rL\Big)^2=\frac{\pi^2}{10^{-6}}\cdot10^{-4}=100\pi^2\ \mathrm K\approx987\ \mathrm K\quad\Rightarrow\ \mathbf{B}$$
> $E$ ne sert pas. (82 % de bonnes réponses.) Valeur irréaliste (le matériau fondrait): pour de l'acier, $\alpha=12\cdot10^{-6}$ et $L/r=100$ donne $\Delta T=82.2$ K; avec $\Delta T=40$ K, $L/r=\pi/\sqrt{\alpha\Delta T}=143$.

> [!example] Série 9c.2 — Section à deux trous, modes $n>1$ (adapté de l'examen 2021)
> Poutre de longueur $L$, encastrée, épaisseur $2a$ (selon $y$), largeur $4a$ (selon $z$), module $E$; deux trous de diamètre $a$ centrés en $z=\pm a$. Un support fixe bloque le milieu dans la direction $y$.
> **a)** Rectangle moins deux disques ($I_{cir}=\pi r^4/4$, $r=a/2$, Steiner avec $d=a$ pour $I_y$):
> $$I_{y,z_0}=\frac{2a(4a)^3}{12}-2\Big[\frac{\pi a^4}{64}+\frac{\pi a^2}4a^2\Big]=a^4\Big(\frac{32}3-\frac{17\pi}{32}\Big)=8.998\,a^4$$
> $$I_{z,y_0}=\frac{4a(2a)^3}{12}-2\frac{\pi a^4}{64}=a^4\Big(\frac83-\frac\pi{32}\Big)=2.568\,a^4,\qquad A=a^2\Big(8-\frac\pi2\Big)$$
> **b)** Encastré-libre: $L_{eff}=2L$. Plan $x$-$z$ (déflexion en $z$, $I_y$, $n=1$): le support (qui bloque seulement $y$) n'agit pas. Plan $x$-$y$ (déflexion en $y$, $I_z$, $n=2$ à cause du support):
> $$F_{cr,xz}=\frac{\pi^2}{4L^2}EI_y=\frac{\pi^2Ea^4}{L^2}\Big(\frac83-\frac{17\pi}{128}\Big)=22.20\,\frac{Ea^4}{L^2},\qquad F_{cr,xy}=\frac{4\pi^2}{4L^2}EI_z=\frac{\pi^2Ea^4}{L^2}\Big(\frac83-\frac\pi{32}\Big)=25.35\,\frac{Ea^4}{L^2}$$
> Le plus petit: $F_{cr1}=F_{cr,xz}$, flambage dans le **plan $x$-$z$**, $n=1$. Même si $I_z<I_y$, c'est le plan $x$-$y$ qui a la plus grande charge, à cause de $n=2$: **on compare les $F_{cr}$**.
> **c)** $\sigma_{yield}=E/4$, $L=4\pi a$, $SF=2$. Rupture: $F_{max,mat}=\dfrac{\sigma_y}{SF}A=\dfrac12\dfrac E4a^2\big(8-\tfrac\pi2\big)=Ea^2\Big(1-\frac\pi{16}\Big)=0.804\,Ea^2$. Flambage: $F_{cr2}=\dfrac{F_{cr1}}{SF}=\dfrac{\pi^2Ea^4}{2\cdot16\pi^2a^2}\Big(\frac83-\frac{17\pi}{128}\Big)=Ea^2\Big(\frac1{12}-\frac{17\pi}{4096}\Big)=0.0703\,Ea^2$.
> $F_{cr2}\ll F_{max,mat}$: rapport 11.4. **Flambage**.
> **d)** Les trous sont décalés de $+a/2$ et $-a/2$ en $y$. $I_y$ ne change pas (distances en $z$ inchangées). Pour $I_z$ il faut Steiner avec $d=a/2$:
> $$I_{z,y_0}=\frac{32a^4}{12}-2\Big[\frac{\pi a^4}{64}+\frac{\pi a^2}4\frac{a^2}4\Big]=a^4\Big(\frac83-\frac{5\pi}{32}\Big)=2.176\,a^4$$
> $$F_{cr3}=\frac{\pi^2EI_z}{L^2}=\frac{\pi^2Ea^4}{L^2}\Big(\frac83-\frac{5\pi}{32}\Big)=21.47\frac{Ea^4}{L^2}<22.20\frac{Ea^4}{L^2}$$
> Cette fois la poutre flambe dans le **plan $x$-$y$** ($n=2$, autour de $z$).

> [!warning] Série 9c.2: ce qui est exact et ce qui est simplifié
> 1. Le corrigé écrit « pinned-free, $L_{eff}=2L$ » alors que la poutre est **encastrée**-libre. Même $L_{eff}$.
> 2. $n=2$ avec $L_{eff}=2L$ pour une poutre encastrée-libre avec appui à $L/2$ est une **simplification du cours** (voir le tableau « exact ou approché »). La valeur exacte dans le plan $x$-$y$ est $6.27\,EI_z/L^2$, soit $F_{cr,xy}^{exact}=16.1\,Ea^4/L^2$ en (b) et $13.6$ en (d), contre $25.3$ et $21.5$ pour le cours. En (b) la conclusion **changerait** (le plan $x$-$y$ gagnerait: $16.1<22.2$); en (d) elle reste $x$-$y$. Le basculement a lieu à $I_y/I_z=4$ avec la formule du cours, $2.54$ avec la valeur exacte; ici $I_y/I_z=3.50$. À l'examen, répondre avec le cours.
> 3. Le corrigé écrit « approx. $10\times$ plus petit »: le rapport est **11.4** (15.8 avec la valeur exacte).
> 4. (Complément) En (d) $I_{yz}=\pi a^4/4\neq0$: les axes $y,z$ ne sont plus principaux. $I_{min}=2.087\,a^4$ (axes tournés de 6.5°), 4 % sous $I_z$. Le corrigé l'ignore.

> [!example] Série 9c.3 — Défaillance d'une structure: poutre sur colonne élastique
> Poutre horizontale AC (longueur $L=10$ m, section carrée $t=0.1$ m, articulée en A, appuyée en B à $L/2$ sur une colonne BD de longueur $L_{BD}=L/2=5$ m, articulée en D), $E=200$ GPa, $\sigma_y=200$ MPa; $n$ personnes de 80 kg ($g=10$) par mètre: $q=800\,n$ N/m.
> **a)** $\sum F_y$: $R_A+R_C=qL$; moments en A: $R_C\frac L2=qL\frac L2$, donc $R_C=qL$ (force de la colonne sur la poutre) et $R_A=0$. Pas de moment en A (articulation).
> **b)** Trois défaillances:
> - (i) flambage de BD, pivot-pivot, $L_{eff}=L_{BD}=L/2$: $F_{cr}=\dfrac{\pi^2EI}{(L/2)^2}=\dfrac{4\pi^2EI}{L^2}$ avec $I=t^4/12$. $qL=F_{cr}\Rightarrow n=\dfrac{4\pi^2EI}{800\,L^3}=82.2$.
> - (ii) rupture de BD: $\sigma=\dfrac{qL}{t^2}=800\,n\ \mathrm{kPa}\le\sigma_y\Rightarrow n=250$.
> - (iii) rupture de AC en flexion: avec $R_A=0$, $M_z=-qx^2/2$ sur $[0,L/2]$ et $-q(L-x)^2/2$ sur $[L/2,L]$, $\lvert M\rvert_{max}=qL^2/8$ en $x=L/2$; $\sigma_{max}=\dfrac{M_{max}\,t/2}{t^4/12}=\dfrac{3qL^2}{4t^3}\le\sigma_y\Rightarrow n=\dfrac{4\sigma_yt^3}{3\cdot800\,L^2}=3.33$.
> $n_{max}=\min(82.2;\,250;\,3.33)=\mathbf{3.33\ pers/m}$.
> **c)** Défaillance **du matériau**, dans la poutre horizontale AC (pas structurelle).
> **d)** Pour $n=2$, rapport $L_{BD}/L$ constant: $L_{BD}^3=\dfrac{\pi^2EI}{1600\,n}$, soit $L_{BD}\approx\mathbf{17.26}$ m (flambage de BD si plus long que 17 m, soit $L=34.5$ m).
> **e)** Excentricité nulle: pas de $R_A$ et charge symétrique par rapport à BD.

> [!warning] Série 9c.3 (d): le corrigé oublie la poutre AC
> Le corrigé conclut « pas de rupture du matériau car $2<250$ »: il ne teste que la colonne. Pour $n=2$ la poutre AC a une contrainte $\sigma_{max}=3qL^2/(4t^3)\propto L^2$: elle atteint $\sigma_y$ dès $L_{AC}=\sqrt{4\sigma_yt^3/(3\cdot1600)}=12.9$ m ($L_{BD}=6.45$ m), **bien avant** le flambage à $L_{BD}=17.26$ m ($L=34.5$ m, où $\sigma_{AC}=1430$ MPa). La limite de la structure pour $n=2$ est donc le matériau de AC à $L_{BD}=6.45$ m. Le $17.26$ m est correct comme **longueur de flambage seul**. Le corrigé cite aussi « eq 21.4.9 »: c'est l'éq. (10.3.9).

> [!example] Série 9c.4 — Colonne rectangulaire avec appui intermédiaire, modes $n>1$
> Colonne $b\times h$ articulée en A (bas) et C (haut), longueur $L$, avec en B ($L/2$) un appui qui bloque le déplacement dans le plan $x$-$y$ mais le laisse libre dans $x$-$z$. Section D-D: $b$ selon $z$, $h$ selon $y$. a) formes et charges critiques; b) rapport $h/b$ pour que les deux charges soient égales.
> **a)** Plan $x$-$y$: l'appui bloque $n=1$, donc $n=2$ ($L_{eff}=L$), axe $z$, $I_z=bh^3/12$:
> $$F_{cr,xy}=\frac{4\pi^2EI_z}{L^2}=\frac{\pi^2E\,b\,h^3}{3L^2}$$
> Plan $x$-$z$: rien ne bloque, $n=1$, axe $y$, $I_y=b^3h/12$:
> $$F_{cr,xz}=\frac{\pi^2EI_y}{L^2}=\frac{\pi^2E\,b^3h}{12L^2}$$
> **b)** $F_{cr,xy}=F_{cr,xz}\Rightarrow4h^3b=b^3h\Rightarrow b^2=4h^2\Rightarrow\boxed{h/b=\tfrac12}$. Si $h/b>1/2$: $F_{cr,xy}>F_{cr,xz}$, flambage dans $x$-$z$; si $h/b<1/2$: flambage dans $x$-$y$ ($n=2$).
> Ici le pivot-pivot avec appui à $L/2$ est **exact** (deux travées pivot-pivot de $L/2$).

> [!warning] Série 9c.4: corrigé
> Le corrigé donne « $b/h=2$ » (éq. 10.4.8) alors que l'énoncé demande **$h/b$**: la réponse est $h/b=1/2$ (équivalent, mais à écrire dans le bon sens).

> [!example] Série 9c.5 (optionnelle) — Charges excentriques, poutre en H, secante
> $L=7.5$ m, $A=200\ \mathrm{cm}^2$, $r=17.32$ cm, $c=150$ mm, $E=200$ GPa, $\sigma_y=300$ MPa. $F_1=1800$ kN sur l'axe, $F_2=200$ kN à $d_1=400$ mm du centroïde.
> $F=F_1+F_2=2000$ kN, $M=F_2d_1=80$ kN m $=Fe\Rightarrow e=40$ mm.
> $$\frac FA=100\ \mathrm{MPa},\qquad\frac{ec}{r^2}=\frac{40\cdot150}{173.2^2}=0.200,\qquad u=\frac L{2r}\sqrt{\frac F{EA}}=\frac{7.5}{0.3464}\sqrt{5\cdot10^{-4}}=0.4841$$
> $\sec(0.4841)=1.1298$:
> $$\sigma_{max}=100\,[1+0.2\cdot1.1298]=\mathbf{122.6\ MPa}\ (\text{compression}),\qquad SF=\frac{\sigma_y}{\sigma_{max}}=\mathbf{2.45}$$
> Contrôle: $F_{cr}=\pi^2EI/L^2=21.05$ MN, $F/F_{cr}=0.095$, $u=\frac\pi2\sqrt{0.095}=0.4841$ (même).

> [!warning] Série 9c.5: erreur numérique du corrigé
> Le corrigé écrit $100\,[1+0.2\sec(0.48414)]=120$ MPa et $SF=2.5$. Le bon calcul donne $\mathbf{122.6}$ MPa et $SF=\mathbf{2.45}$ ($120$ est la valeur sans l'amplification de la sécante, $100\times1.2$). (Complément) $SF$ défini sur la **contrainte**: le facteur sur la **charge** pour atteindre $\sigma_y$ est $2.36$, car $\sigma_{max}$ n'est pas proportionnelle à $F$.

> [!example] Exemple S10a p. 37 — Poutre HE 320A, charge excentrique
> Poutre acier de $L=7.5$ m, $A=124.4\ \mathrm{cm}^2$, $r=13.58$ cm, $c=155$ mm. $P_1=1800$ kN à l'axe, $P_2=200$ kN à $400$ mm du centroïde: $F=2000$ kN et même moment que 2 forces: $e=\dfrac{200\cdot400}{2000}=40$ mm.
> $F/A=160.8$ MPa, $ec/r^2=0.336$, $u=\frac L{2r}\sqrt{F/EA}=0.783$ ($E=200$ GPa), $\sec u=1.411$:
> $$\sigma_{max}=160.8\,[1+0.336\cdot1.411]=237\ \mathrm{MPa}$$
> (La slide donne 236 MPa; $E=210$ GPa donne 235.6, le module n'étant pas écrit sur la slide.) $F_{cr}=8.05$ MN, donc $F/F_{cr}=0.25$. La slide remarque qu'on compare à la limite du matériau (grande contrainte). Côté convexe: $\sigma=-84.5$ MPa, toute la section reste comprimée.

> [!example] Exemple énergie, application (Complément)
> Poutre pivot-pivot, essai $w=a\sin(\pi x/L)$: $U_{tot}=\dfrac{\pi^2a^2}{4L^3}(\pi^2EI-FL^2)$. Le coefficient de $a^2$ s'annule en $F=\pi^2EI/L^2$, **exactement l'$F_{cr}$ d'Euler** (le sinus est le vrai mode). Pour un autre appui sans solution analytique, on choisit une forme cinématiquement admissible: l'$F_{cr}$ obtenu est une **borne supérieure**.

## Réflexes QCM

**Proportionnalités** (tout égal par ailleurs, pivot-pivot sauf mention)

| Si... | $F_{cr}$ | $\sigma_{cr}$ |
|---|---|---|
| $L\times2$ | $\div4$ | $\div4$ |
| $E\times2$ | $\times2$ | $\times2$ |
| $\sigma_y\times2$ | = | = |
| rectangle: $b$ (côté mince) $\times2$ | $\times8$ | $\times4$ |
| rectangle: $d$ (côté large) $\times2$ | $\times2$ | = |
| disque plein: $D\times2$ | $\times16$ | $\times4$ |
| tube mince, $R\times2$, $t$ inchangé | $\times8$ | $\times4$ |
| tube mince, $t\times2$, $R$ inchangé | $\times2$ | = |
| passer à encastré-libre | $\div4$ | $\div4$ |
| passer à encastré-encastré | $\times4$ | $\times4$ |
| passer à encastré-pivot | $\times2.05$ | $\times2.05$ |
| mode $n=2$ (appui au milieu, pivot-pivot) | $\times4$ | $\times4$ |
| flambage thermique, $L\times2$ | $\Delta T_{cr}\div4$ | |
| flambage thermique, $E\times2$ | $\Delta T_{cr}$ inchangé | |

- À aire égale, la paroi mince l'emporte: rapports $I$: 1; 7; 17 pour des tubes de diamètre $D$ (plein), $2D$, $3D$.
- $F_{max,mat}=\sigma_yA/SF$ ne dépend ni de $L$ ni de $E$; $F_{cr}$ ne dépend ni de $\sigma_y$ ni de $A$ (seulement $I$).
- Pour obtenir $\sigma_{cr}$: $\pi^2E/(L_{eff}/r)^2$. Pour obtenir la longueur $L$ de croisement: $L_{eff}/r=\pi\sqrt{E/\sigma_y}$.

> [!question] S9b p. 35-36 (= S10a p. 13): Quelle poutre supportera la plus grande charge avant flambage ($n=1$) ? Mêmes section $A$ et longueur $L$.
> Choix: A diamètre $D$ (plein); B diamètre $2D$ (tube); C diamètre $3D$ (tube). Votes: 15 %, 12 %, 74 %.
> **C, le tube de diamètre $3D$.** À même $A$, $F_{cr}\propto I$: la matière est le plus loin possible de l'axe neutre. $I/I_{plein}=1,\ 7,\ 17$ (exact à aire égale; 18 pour une paroi mince). Limite: en réalité flambage local de la paroi (S10a p. 13-14).

> [!question] S9b p. 43-44: 4 poutres de mêmes dimensions, supports différents, charge augmentée doucement. Laquelle flambe en premier ?
> Choix: A Fixed-Free; B Pinned-Pinned; C Fixed-Pinned; D Fixed-Fixed. Votes: 65 %, 18 %, 6 %, 12 %.
> **A, encastré-libre.** $L_{eff}=2L$, $F_{cr}=\pi^2EI/4L^2$ (le plus petit des quatre: $\tfrac14,\ 1,\ 2.05,\ 4$ fois $\pi^2EI/L^2$ dans l'ordre A, B, C, D).

> [!question] S10a p. 24-25: $L/r=100$, $\alpha=10^{-6}\ \mathrm K^{-1}$, $E=200$ GPa. Quel $\Delta T$ pour flambage ? (barre bloquée aux deux bouts)
> Choix: A $100$ K; B $100\pi^2$ K; C $2\pi^2$ K; D aucune. 82 % de réponses B.
> **B.** $\Delta T=\dfrac{\pi^2}\alpha\Big(\dfrac rL\Big)^2=\dfrac{\pi^2}{10^{-6}\cdot100^2}=100\pi^2$ K. Pièges: oublier le $\pi^2$ (A), mettre $E$ (inutile).

**Vrai / faux**
- Le flambage est une rupture du matériau: **faux** (instabilité de structure; la rupture peut être la conséquence).
- $F_{cr}$ augmente avec $\sigma_{yield}$: **faux**.
- Euler donne l'amplitude de la flèche après flambage: **faux** ($C_1$ indéterminé; limite des petits déplacements).
- La poutre flambe autour de l'axe de plus petit $I$: **vrai** (sauf si un appui change $n$ dans un plan: comparer les $F_{cr}$).
- On peut obtenir le mode $n=2$ sans appui intermédiaire: **faux**.
- Un appui intermédiaire peut rendre le plan de plus grand $I$ plus faible: **vrai** si $n$ différent (ex. 9c.4 avec $h/b<1/2$).
- $F_{cr}$ augmente quand $L_{eff}$ diminue: **vrai**, comme $1/L_{eff}^2$.
- Pivot-pivot a la même $F_{cr}$ qu'encastré-libre de longueur $L/2$: **vrai** ($L_{eff}=L$ pour les deux).
- Une barre avec un rouleau à un bout flambe à cause de $\Delta T$: **faux**.
- Le flambage thermique dépend du module $E$: **faux**.
- Une charge excentrique modifie $F_{cr}$: **faux** (même $F_{cr}$); elle crée une flèche dès $F>0$: **vrai**.
- Pour une charge excentrique $\sigma_{max}$ est de traction: **faux** (compression, côté concave).
- Un défaut minuscule peut réduire la contrainte critique d'une coque mince de plus de moitié: **vrai** (S10a p. 14).
- Une poutre courte ($L/r<88.9$ pour l'acier cité) peut flamber élastiquement: **faux** (rupture, ou flambage plastique).
- $U_{tot}$ d'une poutre flambée: $\frac12\int EIw''^2\mathrm dx$ moins $F\delta$ (raccourcissement): **vrai**.
- Une poutre bistable a deux positions stables et une instable entre elles: **vrai**.

## À mettre sur le formulaire

- $w''+\frac F{EI}w=0$; $w=C_1\sin\sqrt{F/EI}\,x$; $F_n=(n\pi/L)^2EI$ ($C_1$ indéterminé)
- $F_{cr}=\big(\pi/L_{eff}\big)^2EI$, $\sigma_{cr}=\pi^2E(r/L_{eff})^2$, $r^2=I/A$
- $L_{eff}/L$: pivot-pivot 1; encastré-libre 2; encastré-encastré 0.5; encastré-pivot 0.699
- Plan $x$-$y$: $I_{z,y_0}$; plan $x$-$z$: $I_{y,z_0}$; avec $n$: $F_{cr}=\min\big[(n\pi/L_{eff})^2EI\big]$ par plan; pivot-pivot + appui milieu: $n=2$ (exact)
- Rectangle: $I=wh^3/12$, $r=b/(2\sqrt3)$; disque plein $r=R/2$; tube mince $r=R/\sqrt2$, $I=\pi R^3t$
- Steiner: $I=I_c+Ad^2$; creux = plein moins trou
- Rupture: $F=\sigma_yA/SF$; flambage: $F=F_{cr}/SF$; croisement $L_{eff}/r=\pi\sqrt{E/\sigma_y}$
- Thermique (deux bouts bloqués): $\Delta T=\frac{\pi^2}\alpha(r/L_{eff})^2$
- Coque: $\sigma_{crit}=\dfrac E{\sqrt{3(1-\nu^2)}}\dfrac tR$
- Énergie: $U=\frac12\int EIw''^2\mathrm dx-F\delta$, $\delta=\frac12\int w'^2\mathrm dx$
- Excentrique: $M_0=Fe$; $\lvert w\rvert_{max}=e[\sec(\frac L2\sqrt{F/EI})-1]$; $\sigma_{max}=-\frac FA\Big[1+\frac{ec}{r^2}\sec\!\Big(\frac L{2r}\sqrt{\frac F{EA}}\Big)\Big]$

> [!warning] Pièges
> - Prendre le plus petit $I$ **sans** comparer les $F_{cr}$ quand un appui impose $n=2$ dans un plan (9c.2, 9c.4, examen 2025).
> - Permuter les plans: plan $x$-$y$ (déflexion en $y$) utilise $I_{z,y_0}$; plan $x$-$z$ utilise $I_{y,z_0}$.
> - $L_{eff}$ de la **mauvaise** condition d'appui, ou oublier le **carré** ($F_{cr}\propto1/L_{eff}^2$, cf. erreur de l'examen 2025 p. 1).
> - Appliquer « $n=2$, $L_{eff}$ du tableau » à une poutre qui n'est pas pivot-pivot: approximation du cours seulement (9c.2).
> - $A$ de la section **creuse** (trou déduit) pour la rupture; $I$ pareil.
> - Trou décalé: Steiner avec la distance **dans la bonne direction** (9c.2d: $a/2$ en $y$ pour $I_z$, rien pour $I_y$).
> - Dire « flambage thermique » quand un bout n'est pas bloqué: il n'existe pas.
> - Mettre $E$ dans $\Delta T_{flamb}$.
> - Mélanger $L_{BD}$ et $L$ (9c.3: $L_{BD}=L/2$).
> - Argument de la sécante en degrés: toujours en **radians**.
> - Prendre $\sigma_{max}=F/A\cdot(1+ec/r^2)$ sans le $\sec$.
> - Oublier que $SF$ se définit en charge pour le flambage, en contrainte pour $\sigma_{max}$ excentrique (cours).
> - Chercher $C_1$ ou l'amplitude avec le modèle d'Euler.
> - Donner uniquement le nombre sans l'expression analytique (aucun point à l'examen).

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 9c.1 | Barre AB, $\Delta T$, rouleau en B | flambage thermique: ne flambe jamais (appui libre axialement). 2 minutes, mais question d'examen 2025 Q1d | ⭐ |
| 9c.2 | Section à deux trous, encastrée, appui milieu, adapté examen 2021 | $I$ (Steiner), $n=2$ vs $n=1$, $F_{cr}$ par plan, rupture vs flambage ($F_{cr2}/F_{mat}=1/11.4$), trous décalés. $I_y=8.998a^4$, $I_z=2.568a^4$, $F_{cr1}=22.20\,Ea^4/L^2$ (plan $x$-$z$), $F_{cr3}=21.47\,Ea^4/L^2$ (plan $x$-$y$) | ⭐ |
| 9c.3 | Poutre AC sur colonne BD, foule | réactions, trois défaillances, $n_{max}=3.33$ pers/m (matériau, AC); $n_{flamb}=82.2$, $n_{col}=250$; $L_{BD}=17.26$ m pour $n=2$ | normale |
| 9c.4 | Colonne $b\times h$ avec appui intermédiaire | $n=2$ dans $x$-$y$, $n=1$ dans $x$-$z$; $h/b=1/2$ | ⭐ |
| 9c.5 | Poutre en H, charges excentriques, sécante | $e=40$ mm, $\sigma_{max}=122.6$ MPa, $SF=2.45$ (le corrigé donne 120 et 2.5) | *optionnel* (énoncé « Optionnel - Question courte ») |

## Liens
- [[09_Flexion_Pure_Moment_Quadratique]]
- [[11_Fleche_Des_Poutres]]
- [[13_Poutres_Hyperstatiques]]
- [[14_Energie_De_Deformation_Impact]]
- [[05_Deformation_Axiale_Thermique_Energie]]
- [[06_Transformation_Mohr_Defaillance]]
- [[_MICRO-200]]
