---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [7]
source: ["2026_Semaine7a_poutres3_afterclass.pdf", "2026_Series6b_Solutions.pdf", "CdM 2022_solution Q1 et Q2 1.pdf", "2025Questions_Solutions_Karampinos.pdf"]
tags: [flexion-pure, axe-neutre, centroide, moment-quadratique, theoreme-de-steiner, module-de-section, section-composee, contrainte-normale, efficacite-de-section]
---
# 09 — Flexion pure : déformations, contraintes, axe neutre et moment quadratique

> [!info] Scope
> Semaine 7a, slides p. 1-57 (numéros = **pages du PDF**, le numéro imprimé est décalé de 0 à 1). Partie 1 : $\varepsilon_x(y)$, axe neutre, $\sigma_x(y)$, lien avec $M_z$ (p. 5-25). Partie 2 : moment quadratique $I$, Steiner, sections assemblées, exemples 0, 1, 2 (p. 26-57). Les slides p. 3-4 résument la semaine 6b et la semaine 7a.
> Série 6b : 6b.1, 6b.2, 6b.3 (PDF `2026_Series6b_Solutions.pdf`, p. 1-14). Examens : Karampinos 2022 Q1a-b (moment quadratique d'une section creuse), 2025 Q1a (idem).
> Prérequis : [[08_Forces_Internes_Poutres]] (obtenir $M_z(x)$ et son signe), [[03_Deformations_3D_Loi_De_Hooke]] (loi de Hooke, $\nu$), [[01_Statique_Diagrammes_Des_Forces]] (équilibre d'un morceau).
> Suite : [[10_Charges_Axiales_Poutres_Composites]] (l'axe neutre **n'est plus** le centroïde si $E$ varie ou si $N\neq0$), [[11_Fleche_Des_Poutres]] ($w''=M_z/EI_z$), [[15_Flambage]] (utilise $I$ de la section, 2022 Q1c).
> Exclu / non traité : colonnes « plastic section modulus $Z$ » et « shape factor $SF$ » du tableau de Roark (p. 38, plasticité, non expliquées). Aucune remarque « pas à l'examen » dans ces slides. Les vidéos (Waterloo, p. 9-10, 13, 15, 24, 31) servent à visualiser, rien à retenir en plus.
> Conventions : $x$ le long de la poutre, $y$ vers le haut, $z$ hors du plan. $M_z>0$ si concave vers le haut (fibres du bas tendues). Flexion **autour de $z$**, charge et flèche selon $y$.

## Intuition

> [!tip] Le livre qui plie (p. 11-12)
> Plie une règle : les fibres du côté intérieur du pli raccourcissent, celles du côté extérieur s'allongent. Entre les deux, **une couche garde sa longueur** : c'est la fibre neutre (l'axe neutre vu en coupe). Plus une fibre est loin de cette couche, plus elle s'allonge ou se raccourcit. Rien de plus.

> [!tip] Les sections restent planes : tout est linéaire (p. 11, 15)
> Chaque section de la poutre est une « porte rigide » qui pivote autour de l'axe neutre. Un point de la porte bouge proportionnellement à sa distance à la charnière. Donc $\varepsilon$ est **linéaire** en $y$, donc $\sigma=E\varepsilon$ aussi : un triangle de contraintes, nul sur l'axe neutre, maximal sur le bord le plus éloigné.

> [!tip] Pourquoi l'axe neutre passe par le centroïde (p. 18)
> Il n'y a pas d'effort normal : la traction en bas **compense exactement** la compression en haut. Comme $\sigma$ est proportionnelle à la distance à l'axe, cet équilibre ne se produit que si l'axe est le « point d'équilibre » de la section, comme le pivot d'une balançoire : le centre de masse de l'aire.

> [!tip] La matière loin de l'axe travaille, celle près de l'axe est inutile (p. 27, 29)
> $I=\int (y-y_0)^2dA$ pèse chaque morceau de matière par le **carré** de sa distance à l'axe. Une règle posée sur le chant est bien plus raide que posée à plat. Un profilé en I met la matière dans les ailes, loin de l'axe, et laisse une âme mince : mêmes performances, beaucoup moins de matière. Au centre, la matière ne sert quasiment à rien (comme en torsion).

> [!tip] Le bord le plus éloigné décide (p. 31-32)
> Une section ne casse pas « en moyenne » : elle cède là où $\lvert\sigma\rvert$ est maximal, c'est-à-dire sur la fibre la plus éloignée de l'axe neutre, à la distance $c$. $S=I/c$ résume la section en un seul nombre : $\lvert\sigma_{max}\rvert=\lvert M_z\rvert/S$. Grand $S$, faible contrainte.

> [!tip] Un seul sens physique pour les trois signes moins (voir plus bas)
> Les signes $-$ de $\varepsilon=-(y-y_0)/\rho$ et de $M=-\int\sigma(y-y_0)dA$ ne sont pas de la décoration. Si tu sais dire « $M>0$ = bas tendu, haut comprimé », tu retrouves chaque signe en 10 secondes.

## Définitions & formules

### Flexion pure et hypothèses (S7a, p. 3-8, 17)
- **Flexion pure** (*pure bending*) : moment interne $M_z$ non nul et **constant** le long de la poutre, sans $V(x)$ ni $N(x)$. On « tord » les deux extrémités avec des moments $M_0$, sans tirer ni pousser (poutre sur deux appuis chargée par deux couples $M_0$, p. 7).
- Conséquences (p. 7) : la flexion ne crée pas d'allongement de l'axe neutre ; la **seule** contrainte induite est une contrainte normale $\sigma_x(y)$ ; elle vaut traction d'un côté, compression de l'autre.
- Tenseur des contraintes (p. 17) : $\tilde\sigma=\begin{pmatrix}\sigma_x&0&0\\0&0&0\\0&0&0\end{pmatrix}$ (état uniaxial, $\sigma_y=\sigma_z=0$).
- **Hypothèses** :
  1. Les sections planes **restent planes** et perpendiculaires à l'axe de la poutre (p. 11).
  2. Élasticité linéaire (Hooke), petites déformations ($\rho\gg$ hauteur de la section).
  3. Section **non déformée** dans son plan $yz$ (pas d'écrasement).
  4. Matériau homogène, isotrope (pour « axe neutre = centroïde », voir plus bas).
  5. (Complément) La charge est dans un plan de symétrie de la section, ou au moins selon un axe principal ; les slides ne traitent que ce cas 2D (flexion autour de $z$, charge selon $y$).
- Mention rouge p. 7 : les équations de ces slides restent **valables pour toute poutre sans force normale interne mais avec un effort tranchant $V(x)$**, avec $M_z(x)$ variable. On les applique donc à toutes les poutres de la série. (Les contraintes de cisaillement dues à $V$ ne sont pas traitées dans ce chapitre.)
- Photoélasticité (p. 8) : un rapporteur en plastique entre polariseurs montre les contraintes internes en couleurs. Anecdote.

### Déformation relative en flexion, courbure (S7a, p. 11-13)
Localement la poutre déformée est un arc de cercle. On définit le **rayon de courbure** $\rho$ et la **courbure** (*curvature*) :
$$\kappa=\frac1\rho=\frac{d\theta}{dx}\qquad[\mathrm{m^{-1}}]$$
Dérivation (p. 12), centre de courbure du côté $+y$ (cas $M_z>0$, concave vers le haut) :
- L'axe neutre (position $y_0$) conserve sa longueur : $ds_0=\rho\,d\theta$.
- Une fibre parallèle à la hauteur $y$ est plus près du centre si $y>y_0$ : $ds=(\rho-(y-y_0))\,d\theta$.
$$\varepsilon_x=\frac{ds-ds_0}{ds_0}\;\Rightarrow\;\boxed{\varepsilon_x(y)=-\frac{y-y_0}{\rho}=-\kappa\,(y-y_0)}$$
- $y_0$ : position de l'axe neutre [m] ; $\rho$ : rayon de courbure [m] ; $y-y_0$ : distance signée à l'axe neutre.
- En flexion pure $\rho$ est constant : **$\varepsilon_x$ ne dépend pas de $x$** (p. 12). Dans une poutre à $M_z(x)$ variable, $\rho(x)$ varie.
- $\varepsilon_x=0$ sur l'axe neutre ; $\varepsilon_x<0$ (raccourcit) au-dessus pour $M_z>0$ ; $\varepsilon_x>0$ en dessous.
- Valable pour une section **non rectangulaire** (p. 13, poutre en T) : la formule ne suppose rien sur la forme.
- Déformations transversales (p. 17), effet Poisson : $\varepsilon_y=\varepsilon_z=-\nu\,\varepsilon_x$ (le côté tendu se contracte latéralement, le côté comprimé gonfle).

### Loi de Hooke dans la poutre (S7a, p. 15-17)
Comme $\sigma_y=\sigma_z=0$, la loi 3D se réduit à une seule composante (voir [[03_Deformations_3D_Loi_De_Hooke]]) :
$$\boxed{\sigma_x(y)=E\,\varepsilon_x(y)=-E\,\frac{y-y_0}{\rho}}$$
- La contrainte est linéaire en $y$, nulle en $y_0$. Le module $E$ peut dépendre de $y$ (poutre composite, [[10_Charges_Axiales_Poutres_Composites]]) ; ici $E$ est constant.
- Pour calculer $\sigma$ et $\varepsilon$, il faut d'abord **connaître $y_0$** (p. 16, souligné).
- Pas besoin de $\rho$ : on l'élimine avec $M_z$ plus bas.

### Position de l'axe neutre : $N=0$ donne le centroïde (S7a, p. 14, 18-20)
Pas d'effort normal sur la section : $N=\int_A\sigma_x\,dA=0$.
$$N=\iint_A -E\frac{y-y_0}{\rho}\,dy\,dz=-\frac E\rho\left(\int_A y\,dA-y_0A\right)=0$$
$$\boxed{y_0=\frac{\int_A y\,dA}{\int_A dA}=\frac{\iint y\,dy\,dz}{\iint dy\,dz}}\quad\text{= ordonnée du centroïde de la section}$$
- Les intégrales sont **dans le plan de la section $yz$**, $dA=dy\,dz$ (p. 14, 18).
- Centroïde = centre de masse **de l'aire** (p. 14). On ne calcule que $\bar y$ (pas $\bar z$) car la poutre ne bouge que selon $y$.
- Ce n'est **pas forcément le milieu de la hauteur** : en T, il est plus bas que le milieu (p. 13).
- **Valable seulement si** le matériau est **homogène** ($E$ constant) **et** s'il n'y a **pas de force axiale**. Si $E=E(y)$ (composite) ou si $N\ne0$, l'axe neutre se déplace : $\int E(y)(y-y_0)\,dA=\dots$, voir [[10_Charges_Axiales_Poutres_Composites]].
- **Le choix de l'origine est libre** (p. 19) : $y_0$ est une position dans ce repère. Avec l'origine au centre d'un rectangle, $y_0=0$. Avec l'origine en bas, $y_0=t/2$ (rectangle de hauteur $t$ et largeur $L$ : $\int dA=Lt$, $\int y\,dA=Lt^2/2$).
- Section **variable** le long de $x$ (p. 20) : l'axe neutre est le centroïde **de chaque section**. Il suit les marches de la poutre (voir clicker p. 21-22 et la section suivante).

Raccourcis de symétrie (p. 39, Gere fig. 12-2 à 12-4) :
- un axe de symétrie : le centroïde est **sur** cet axe ;
- deux axes de symétrie (rectangle, I, tube) : centroïde à leur **intersection** (donc $y_0=H/2$ si l'origine est en bas) ;
- symétrie centrale (Z) : centroïde au centre de symétrie.
Le centroïde n'est pas forcément dans la matière (anneau, section en C).

### Lien contrainte ↔ moment : $M_z=EI/\rho$ (S7a, p. 23-26)
Poutre soumise à $M_0$ à chaque bout. **Méthode des sections** (p. 23) : on coupe à $x$ et on équilibre : $\sum M_z=M_z(x)-M_0=0$, donc $M_z(x)=M_0$ ; $N=V=0$.

Puis il faut exprimer $M_z$ avec $\sigma_x(y)$ (p. 24-25). Un élément $dA$ à la hauteur $y$ porte la force $\sigma_x\,dA$ (selon $x$), de bras de levier $y-y_0$ par rapport à l'axe neutre. Le moment autour de $z$ de la force est (produit vectoriel $\hat e_y\times\hat e_x=-\hat e_z$) :
$$dM_z=-\sigma_x\,(y-y_0)\,dA$$
$$M_z=-\int_A\sigma_x(y-y_0)\,dA=\frac E\rho\int_A(y-y_0)^2dA=\frac E\rho\,I_{z,y_0}$$
$$\boxed{M_z(x)=\frac{E}{\rho}\,I_{z,y_0}\;\Longleftrightarrow\;\kappa=\frac1\rho=\frac{M_z}{E\,I_{z,y_0}}}$$
- $EI_{z,y_0}$ : **rigidité en flexion** (*flexural rigidity*) [N m²]. Même rôle que $EA$ (traction) et $GI_p$ (torsion).
- Cette relation sera utilisée telle quelle dans [[11_Fleche_Des_Poutres]] : $w''=\kappa=M_z/EI_z$.
- Variante utile (p. 25) : $\dfrac{M_z}{I_{z,y_0}}=\dfrac E\rho=-\dfrac{\sigma_x}{y-y_0}$.

### Formule de flexion (S7a, p. 25-26)
On élimine $\rho$ entre $\sigma=-E(y-y_0)/\rho$ et $M_z=EI/\rho$ :
$$\boxed{\sigma_x(x,y)=-\frac{M_z(x)}{I_{z,y_0}}\,(y-y_0)}$$
- $M_z(x)$ [N m], $I_{z,y_0}$ [m⁴], $y-y_0$ [m] : $\sigma$ en Pa. **$E$ a disparu** : à même géométrie et même $M$, deux matériaux ont la même $\sigma$ (mais pas la même $\varepsilon$ ni la même courbure).
- Si l'origine de $y$ est sur l'axe neutre, $y_0=0$ (p. 25).
- $\varepsilon_x=\sigma_x/E$, $\varepsilon_y=\varepsilon_z=-\nu\varepsilon_x$.
- Signe : $M_z>0$ et $y>y_0$ (au-dessus de l'axe) donnent $\sigma<0$ : le haut est comprimé, le bas tendu.

```
 M_z > 0 (concave vers le haut)            y
                                           ^
   haut ----------------------------       |   σ<0  (compression, ε<0)
                    c_haut                 |  /
   axe neutre y0 ..................... σ=0 +-/--------------> σ
                    c_bas                  |  \
   bas  ----------------------------       |   σ>0  (traction, ε>0)
```

### Les trois signes moins : d'où viennent-ils (S7a, p. 12, 24-25)
| Où | Signe | Raison physique |
|---|---|---|
| $\varepsilon=-(y-y_0)/\rho$ | $-$ | pour $M>0$ le centre de courbure est en haut ($+y$) : les fibres hautes sont plus près du centre, donc plus courtes |
| $\sigma=E\varepsilon$ | (hérite) | Hooke ne change pas le signe |
| $dM_z=-\sigma(y-y_0)dA$ | $-$ | une force de traction **au-dessus** de l'axe tourne la section dans le sens **horaire** (négatif) : $\hat e_y\times\hat e_x=-\hat e_z$. Pour que $M_z>0$ avec $\sigma>0$ en bas ($y<y_0$) il faut ce signe |
| $M_z=EI/\rho$ | $+$ | les deux signes $-$ se compensent : $M>0\Leftrightarrow\rho>0$, concave vers le haut |
| $\sigma=-M(y-y_0)/I$ | un seul $-$ | reste de $\varepsilon$ : haut comprimé si $M>0$ |

Test de cohérence en 5 secondes : $M_z>0$, fibre du bas ($y<y_0$) : $-(y-y_0)>0$, donc $\sigma>0$ : traction en bas. Cohérent avec « concave vers le haut, bas tendu » du chapitre [[08_Forces_Internes_Poutres]].

### Contrainte normale maximale et module de section (S7a, p. 31-32)
La contrainte est linéaire en $y$ : son module est maximal **sur la fibre la plus éloignée de l'axe neutre**, en haut ou en bas, jamais à l'intérieur.
$$\boxed{\lvert\sigma_{x,max}(x)\rvert=\frac{\lvert M_z(x)\rvert\,c}{I_{z,y_0}}=\frac{\lvert M_z(x)\rvert}{S}}\qquad\boxed{S=\frac{I_{z,y_0}}{c}}\;[\mathrm{m^3}]$$
- $c$ : **distance maximale** entre l'axe neutre et le bord de la poutre (p. 32). Pour une section non symétrique, $c=\max(c_{haut},c_{bas})$.
- $S$ : **module de section élastique** (*elastic section modulus*), il mesure l'efficacité d'une section pour résister à la flexion. **Grand $S$ : petite contrainte** pour un moment donné.
- Pour une poutre de section constante, le maximum de $\lvert\sigma\rvert$ est dans la section où $\lvert M_z\rvert$ est maximal. Pour une section variable, il faut regarder $\lvert M(x)\rvert/S(x)$ (voir exemple 2).
- Condition de dimensionnement : $\sigma_{adm}\ge\lvert M\rvert_{max}/S$, soit $S\ge\lvert M\rvert_{max}/\sigma_{adm}$.
- (Complément) Rayon de courbure minimal avant plastification : $\sigma_{max}=Ec/\rho\le\sigma_y$, donc $\rho_{min}=Ec/\sigma_y$. Acier ($E=200$ GPa, $\sigma_y=200$ MPa) : $\rho/c=E/\sigma_y=1000$. Fil sur un tambour de rayon $R_0$ et diamètre $d$ : $\varepsilon_{max}=d/(2R_0+d)$.

### Sections non symétriques : traction et compression différentes (S7a, p. 13, 20, 55 ; S6b, p. 9-11)
Si l'axe neutre n'est pas à mi-hauteur, il y a **deux** distances $c_{haut}$ et $c_{bas}$, donc deux modules $S_{haut}=I/c_{haut}$, $S_{bas}=I/c_{bas}$ :
$$\sigma_{haut}=-\frac{M_z}{S_{haut}}\ (\text{signe de }-M_z),\qquad\sigma_{bas}=+\frac{M_z}{S_{bas}}$$
- On calcule les deux, avec le signe donné par $M_z$ (tendu ou comprimé). La fibre la plus éloignée a le plus grand $\lvert\sigma\rvert$, **pas forcément la même nature** (traction ou compression) que dans la section symétrique.
- Triangle (6b.2) : $c_{pointe}=2h/3$ et $c_{base}=h/3$ : la contrainte à la pointe est **2 fois** celle à la base.
- (Complément) Un matériau fragile résiste mieux en compression qu'en traction (fonte, béton) : on place la grande aile du côté tendu pour réduire $\sigma_{traction}$, ou le côté le plus éloigné côté comprimé.

### Moment quadratique $I$ : définition et choix de l'axe (S7a, p. 27-28, 34, 36)
$$\boxed{I_{z,y_0}=\int_A(y-y_0)^2\,dA=\iint(y-y_0)^2\,dy\,dz=\int_{y_{min}}^{y_{max}}(y-y_0)^2\,z(y)\,dy}\qquad[\mathrm{m^4}]$$
- Nom : **moment quadratique** (*second moment of area*, « moment d'inertie » dans les slides). Il décrit la **rigidité de la géométrie** à la flexion, ne dépend **ni de la masse ni de $E$** (p. 25, 27).
- Notation $I_{\text{axe},\,\text{position}}$ (p. 27-28) : $I_{z,y_0}$ = moment quadratique **autour de l'axe $z$** (horizontal dans la section), cet axe étant à la hauteur $y_0$. On « plie » la poutre autour de $z$ ; la déflexion est selon $y$.
- **Quel axe ?** La charge est selon $y$, $x$ le long de la poutre, donc on cherche **toujours $I_z$** (p. 36). Le terme dans l'intégrale est le **carré de la distance à l'axe, perpendiculaire à l'axe** :
$$I_{z,y=0}=\int y^2dA,\qquad I_{y,z=0}=\int z^2dA$$
- **Règle pour le rectangle** : $I=\dfrac{b\,h^3}{12}$ avec $h$ la dimension **perpendiculaire** à l'axe, c'est-à-dire **dans la direction de la flexion** ($y$ pour $I_z$) et $b$ la dimension parallèle à l'axe. La hauteur est **au cube**.
$$I_{z}=\frac{b\,h^3}{12}\quad(\text{flexion selon }y),\qquad I_y=\frac{h\,b^3}{12}$$
Rappel p. 36 : $I_{x,y=0}=\int_{-h/2}^{h/2}y^2\,b\,dy=bh^3/12$ et $I_{y,x=0}=\int_{-b/2}^{b/2}x^2\,h\,dx=hb^3/12$ (dans cette slide l'axe horizontal est nommé $x$, ailleurs $z$).
- **L'origine/l'axe compte** (p. 34, 36) : $I$ dépend de la position de l'axe. $I_{y,x=0}\ne I_{y,x=b/2}$. Les formules « $bh^3/12$ » sont **seulement** pour l'axe passant par le **centre** de l'objet. Sinon, Steiner.
- **Mnémonique** : on veut la rigidité contre la flexion dans la direction de la charge. Rectangle : une planche sur le chant ($h$ grand, vertical) est raide ; à plat elle est souple. $h^3$ explique le facteur : doubler $h$ multiplie $I$ par 8.
- Rayon de giration (p. 38, Roark) $r=\sqrt{I/A}$ : rectangle $r=h/\sqrt{12}=0.2887\,h$. Servira pour le flambage ([[15_Flambage]]).

### Théorème de Steiner (axes parallèles) (S7a, p. 37)
$$\boxed{I_{x'}=I_x+A\,d^2}$$
- $I_x$ : moment quadratique autour de l'axe passant par le **centroïde** de l'aire $A$ ; $x'$ : axe **parallèle**, à la distance perpendiculaire $d$.
- **Dans les deux sens** :
  - du centroïde vers un autre axe : on **ajoute** $Ad^2$ ($I_{x'}>I_x$ toujours) ;
  - d'un axe quelconque vers le centroïde : on **retranche** $I_x=I_{x'}-Ad^2$.
- Entre deux axes **non** centroïdaux : repasser par le centroïde, $I_{2}=I_1-Ad_1^2+Ad_2^2$. Ne jamais appliquer $+Ad^2$ directement entre deux axes dont aucun n'est centroïdal.
- Exemples : rectangle autour de sa base $I=bh^3/12+bh(h/2)^2=bh^3/3$ ; p. 36 : $I_{y,x=b/2}=b^3h/3=4\,I_{y,x=0}$.
- Preuve en une ligne : $\int(y+d)^2dA=\int y^2dA+2d\int y\,dA+d^2A$ et $\int y\,dA=0$ sur l'axe centroïdal.

### Sections usuelles (S7a, p. 33, 38-39)
Axe horizontal $z$ passant par le centroïde, $y$ vers le haut. $c$ : distance maximale. Sections symétriques :

| Section | $A$ | $y_0$ (depuis le bas) | $I_{z,y_0}$ | $c$ | $S=I/c$ |
|---|---|---|---|---|---|
| Rectangle $b\times h$ ($h$ selon $y$) | $bh$ | $h/2$ | $\dfrac{bh^3}{12}$ | $h/2$ | $\dfrac{bh^2}{6}$ |
| Carré $a$ | $a^2$ | $a/2$ | $\dfrac{a^4}{12}$ (tout axe par le centre) | $a/2$ ; $a/\sqrt2$ en diagonale | $\dfrac{a^3}{6}$ ; $\dfrac{\sqrt2\,a^3}{12}$ en diagonale |
| Rectangle creux $B\times H$, trou $b\times h$ centré | $BH-bh$ | $H/2$ | $\dfrac{BH^3-bh^3}{12}$ | $H/2$ | $\dfrac{BH^3-bh^3}{6H}$ |
| Disque $d$ (rayon $r$) | $\dfrac{\pi d^2}{4}$ | $d/2$ | $\dfrac{\pi d^4}{64}=\dfrac{\pi r^4}{4}$ | $d/2$ | $\dfrac{\pi d^3}{32}$ |
| Disque creux $D$, $d_i$ | $\dfrac{\pi(D^2-d_i^2)}{4}$ | $D/2$ | $\dfrac{\pi(D^4-d_i^4)}{64}$ | $D/2$ | $\dfrac{\pi(D^4-d_i^4)}{32D}$ |
| Tube mince (rayon moyen $r$, épaisseur $t\ll r$) | $2\pi rt$ | $r+t/2$ | $\approx\pi r^3t$ (exact : $\pi rt(4r^2+t^2)/4$) | $r+t/2$ | $\approx\pi r^2t$ |
| Profil en I, **axe fort** (ailes $B\times t_f$, âme $t_w$, hauteur totale $H$, hauteur d'âme $h=H-2t_f$) | $BH-(B-t_w)h$ | $H/2$ | $\dfrac{BH^3-(B-t_w)h^3}{12}$ | $H/2$ | $\dfrac{BH^3-(B-t_w)h^3}{6H}$ |
| Profil en I, **axe faible** (I « couché ») | idem | $B/2$ | $\dfrac{2t_fB^3+h\,t_w^3}{12}$ | $B/2$ | $\dfrac{2t_fB^3+h\,t_w^3}{6B}$ |

Sections non symétriques (l'axe neutre n'est pas à mi-hauteur) :

| Section | $A$ | $y_0$ | $I_{z,y_0}$ | $c_1$ et $c_2$ | $S_1$ et $S_2$ |
|---|---|---|---|---|---|
| Triangle base $b$, hauteur $h$ (axe // base) | $bh/2$ | $h/3$ depuis la **base** | $\dfrac{bh^3}{36}$ (autour de la base : $\dfrac{bh^3}{12}$) | $c_{base}=\dfrac h3$ ; $c_{pointe}=\dfrac{2h}3$ | $S_{base}=\dfrac{bh^2}{12}$ ; $S_{pointe}=\dfrac{bh^2}{24}$ |
| Demi-disque rayon $r$ | $\dfrac{\pi r^2}2$ | $\dfrac{4r}{3\pi}=0.424\,r$ depuis le **diamètre** | $\left(\dfrac\pi8-\dfrac8{9\pi}\right)r^4=0.1098\,r^4$ (autour du diamètre : $\dfrac{\pi r^4}{8}$) | $c_{plat}=0.424\,r$ ; $c_{arc}=0.576\,r$ | $S_{plat}=0.2586\,r^3$ ; $S_{arc}=0.1907\,r^3$ |
| T de l'exemple 1 (aile $b\times a$ au-dessus d'une âme $a\times b$) | $2ab$ | $\dfrac{3b+a}{4}$ depuis le bas de l'âme | $\dfrac{ab\,(5a^2+6ab+5b^2)}{24}$ | $c_{bas}=\dfrac{3b+a}4$ ; $c_{haut}=\dfrac{b+3a}{4}$ | $I/c_{bas}$ ; $I/c_{haut}$ |

Vérifications (limites) : $r_i\to0$ redonne le disque plein ; $B,H$ = $b,h$ + 0 redonne le rectangle ; pour un tube mince, l'erreur relative de $\pi r^3t$ est $t^2/4r^2$. $I_p=2I$ pour un disque (lien avec [[07_Torsion]]).
Pour le carré (p. 38, Roark) : $I$ est **le même autour de tout axe passant par le centre** ($a^4/12$), mais $c$ change : la diagonale est plus éloignée, donc $S$ diminue de $\sqrt2/2=0.707$ si le carré repose sur un coin.
Le tableau de Roark (p. 38) donne aussi pour le rectangle creux $I_x=(bd^3-b_id_i^3)/12$ avec $y_c=d/2$, $x_c=b/2$ ; le tableau de Wikipédia (p. 33) donne $S$ du rectangle, du profil en I (axes fort et faible) et du disque ($I=\pi r^4/4=\pi d^4/64$, $c=d/2$, $S=\pi d^3/32$).

### Section assemblée : centroïde et $I$ (S7a, p. 40-42)
Une section complexe (union de formes simples : triangle, rectangle, demi-disque, avec éventuellement des trous) se traite en deux temps.
$$\boxed{y_0=\frac{\sum_{i=1}^NA_i\,y_i}{\sum_{i=1}^NA_i}}\qquad\boxed{I_{z,y_0}=\sum_{i=1}^N\left[I_{z,y_i}+A_i\,(y_i-y_0)^2\right]}$$
- $A_i$ : aire de l'élément $i$ ; $y_i$ : position du **centroïde de l'élément $i$ par rapport à l'origine commune** (pas par rapport à l'élément, p. 41). Si l'élément est posé sur un support, $y_i=d_i+y_{0,\text{seul},i}$ : hauteur de sa base plus position de son centroïde dans lui-même (p. 42).
- $I_{z,y_i}$ : moment quadratique de l'élément **autour de son propre axe horizontal par son propre centroïde** (le « $I$ intuitif » de chaque forme, tiré du tableau).
- $A_i(y_i-y_0)^2$ : terme de Steiner, du centroïde de l'élément vers l'axe neutre **global**.
- **Les trous se soustraient** : $A_i<0$ et $I_{z,y_i}$ compté avec le signe $-$ (p. 41 : « on peut soustraire les trous »). Le trou a son **propre centroïde** (au centre du cercle, pas à $r/2$, annotation p. 45), et son terme de Steiner est aussi soustrait.
- Ordre de travail : **1)** découper et numéroter ; **2)** fixer l'origine ; **3)** tableau $A_i,y_i$ ; **4)** $y_0$ ; **5)** $I$. $y_0$ **avant** $I$, car Steiner a besoin de $y_0$.
- Remarque : la ligne rouge $y_0$ dessinée sur p. 41 est schématique, elle est plus haute que le vrai centroïde du dessin (mesure sur la figure, 115 contre 93 pt). Ne rien lire dessus.

### Section variable : $I(x)$ et poutre d'égale résistance (S7a, p. 20, 56-57)
- Pour $M_z(x)$ donné et section de dimensions $f(x)$, $\sigma_{max}(x)=\lvert M_z(x)\rvert\,c(x)/I(x)$ : chercher le max sur $x$, qui n'est pas forcément à $\lvert M\rvert_{max}$.
- **Égale résistance** (exemple 2) : on impose $\sigma_{max}(x)=\sigma_0$ constant et on en déduit $f(x)$. Matière économisée là où $M$ est faible.
- (Complément) Les formules supposent une section qui varie lentement : près d'une marche brusque, la théorie des poutres ne donne pas $\sigma$ (concentration de contraintes).

## Méthodes

> [!abstract] 1. Contrainte en un point, ou contrainte maximale, dans une poutre (6b.2, 6b.3, exemples 0, 1)
> 1. Fixer $x$ vers la droite, $y$ vers le haut, $z$ hors du plan. Flexion autour de $z$ : on cherche $I_z$.
> 2. Trouver $M_z(x)$ avec la statique ([[08_Forces_Internes_Poutres]]) : réactions, coupure, signe ($M>0$ si le bas est tendu). Trouver $\lvert M\rvert_{max}$ et sa position.
> 3. Section : $A$, $y_0$ (centroïde), $I_{z,y_0}$, $c_{haut}$, $c_{bas}$.
> 4. Formule : $\sigma_x=-\dfrac{M_z}{I_{z,y_0}}(y-y_0)$. Remplacer $y-y_0=+c_{haut}$ puis $-c_{bas}$ : **deux** valeurs avec leur signe.
> 5. Écrire l'**expression analytique** (en fonction de $M$, $b$, $h$...) **avant** les nombres.
> 6. Unités : $M$ en N m, $I$ en m⁴ (convertir les mm⁴ : $10^{-12}$ ; cm⁴ : $10^{-8}$). Contrôle : $\sigma\approx M/S$, ordre de grandeur plausible.
> 7. Qui est tendu ? Signe de $\sigma$ : $\sigma>0$ traction. $M<0$ (porte-à-faux chargé vers le bas) : haut en traction.

> [!abstract] 2. Quel axe, quel $h$ ? (examens 2022 Q1a-b, 2025 Q1a ; 6b.1)
> 1. Dessiner la section avec les axes $y$ (vertical) et $z$ (horizontal), l'axe de flexion est $z$ pour une charge selon $y$.
> 2. $I_{z,y_0}=\int y^2dA$ : la dimension **selon $y$** (verticale) est celle qui est au cube.
> 3. $I_{y,z_0}=\int z^2dA$ : la dimension **selon $z$** (horizontale) est au cube.
> 4. Vérifier : la dimension au cube est celle **perpendiculaire à l'axe** du moment demandé.
> 5. Si on te demande les deux, calculer les deux, puis noter $I_y\ne I_z$ si la section n'est pas carrée (c'est le plus petit qui décide le flambage, [[15_Flambage]]).

> [!abstract] 3. $I$ d'une section creuse (2022 Q1b, 2025 Q1a, 6b.1 A)
> 1. Si le trou est **centré** sur l'axe neutre (même centroïde que le plein) : soustraire directement $I=I_{plein}-I_{trou}$, sans Steiner. Axe neutre au centre par symétrie ($y_0=z_0=0$).
> 2. Si le trou est **excentré** : $y_0$ par moments d'aire (le trou a $A<0$), puis $I=I_1-I_2+A_1d_1^2-A_2d_2^2$.
> 3. Redonner $I$ sous forme factorisée en fonction des cotes ($\tfrac{15}{12}ab^3$...), puis $S=I/c$ si demandé.
> 4. Ne jamais soustraire les dimensions ($(B-b)^3$) : on soustrait les $I$.

> [!abstract] 4. Section assemblée : méthode par tableau (slides p. 40-42, exemple 0)
> 1. Numéroter les formes, trous compris. Choisir l'**origine** (en bas de la section est le plus simple).
> 2. Remplir : $A_i$ ; $y_i$ (par rapport à l'origine) ; $A_iy_i$ ; $I_i$ (propre). Trou : $A_i<0$, $I_i$ avec $-$.
> 3. $y_0=\sum A_iy_i/\sum A_i$.
> 4. Colonne $d_i=y_i-y_0$ puis $A_id_i^2$.
> 5. $I=\sum I_i+\sum A_id_i^2$. Contrôle : si les formes sont de part et d'autre de $y_0$, les termes de Steiner **dominent** souvent ($\approx88\%$ dans l'exemple plus bas).
> 6. $c_{haut}=y_{max}-y_0$, $c_{bas}=y_0-y_{min}$, $S=I/c_{max}$.

> [!abstract] 5. $y_0$ et $I$ par intégration, largeur variable (6b.2 triangle, exemple 1 version 2)
> 1. Écrire la largeur $z(y)$ avec des triangles semblables (triangle apex en bas, $y$ depuis l'apex : $z(y)=by/h$).
> 2. $y_0=\dfrac{\int y\,z(y)\,dy}{\int z(y)\,dy}$ **sur la surface de la section**, bornes $y_{min}$ à $y_{max}$ (p. 35 : attention aux bornes, p. 51 : section en deux morceaux $\int_0^b+\int_b^{b+a}$).
> 3. $I=\int(y-y_0)^2z(y)\,dy$. Développer en $y^3-2y_0y^2+y_0^2y$, intégrer terme à terme, factoriser.
> 4. Contrôle par la limite connue (triangle : $bh^3/36$) ; sinon vérifier avec Steiner.

> [!abstract] 6. Comparer deux sections, à masse égale (6b.1, 6b.3, exemple 1)
> 1. À même matériau et même longueur, même masse = même **aire** $A$.
> 2. Calculer $S$ de chaque section (ou $I$ et $c$) ; plus $S$ est grand, plus la contrainte est faible pour un $M$ donné.
> 3. Pour des sections d'aires différentes, comparer $S/A$ (**efficacité** : $S$ par unité de matière, en m).
> 4. Conclure en une phrase : « plus $S/A$, moins de matière pour la même résistance ». Rappeler que $I$ (rigidité) et $S$ (résistance) sont deux critères différents : l'exemple 1 montre deux sections de $S$ proches mais de $I$ très différent.

> [!abstract] 7. Poutre d'égale résistance (exemple 2)
> 1. $M_z(x)$ (avec la partie infiniment rigide ajoutée si nécessaire, la force à son bout donne $M$).
> 2. $I(x)=\tfrac{1}{12}b\,[2f(x)]^3$, $c=f(x)$.
> 3. $\sigma_{max}=\lvert M\rvert c/I=\sigma_0$ : résoudre pour $f(x)$.
> 4. Contrôle aux bornes de $x$.

> [!abstract] 8. Dimensionner une section en flexion (Complément)
> 1. $S_{req}=\lvert M\rvert_{max}/\sigma_{adm}$ ($\sigma_{adm}=\sigma_y/SF$).
> 2. Rectangle : $h=\sqrt{6S_{req}/b}$. Disque : $d=(32S_{req}/\pi)^{1/3}$.
> 3. Section non symétrique : prendre le $S$ **le plus petit** ($c$ le plus grand), et vérifier traction et compression séparément si $\sigma_{adm}$ diffère.

## Exemples

> [!example] Exemple 0 — Module de section d'une plaque percée (p. 43-47)
> Rectangle $b\times h$ (origine en bas à droite, $y$ vers le haut) avec un trou circulaire de rayon $r$, centre à la hauteur $d$. Trouver $S$.
> **Idée** : section = rectangle plein moins disque (p. 44, « le cercle n'a pas de matière »).
> $A_{tot}=bh-\pi r^2$, $y_{rec}=h/2$, $y_{cir}=d$ (centre du cercle, pas $r/2$).
> $$y_0=\frac{y_{rec}A_{rec}-y_{cir}A_{cir}}{A_{tot}}=\boxed{\frac{\dfrac{bh^2}{2}-\pi d\,r^2}{bh-\pi r^2}}\qquad y_0-\frac h2=\frac{\pi r^2(2d-h)}{2(\pi r^2-bh)}$$
> $$I_{y_0}=I_{rec}-I_{cir}+A_{rec}(y_{rec}-y_0)^2-A_{cir}(y_{cir}-y_0)^2,\qquad I_{rec}=\frac{bh^3}{12},\;I_{cir}=\frac{\pi r^4}{4}$$
> $$c=h-y_0\ (\text{trou en haut, }y_0<h/2),\qquad S=\frac{I_{y_0}}{c}=\frac{I_{y_0}}{h-y_0}$$
> Contrôles : $r\to0$ redonne $y_0=h/2$ et $I=bh^3/12$ ; $d=h/2$ donne $y_0=h/2$ (trou centré, $y_0$ ne bouge pas). Un trou **au-dessus** du centre ($d>h/2$) descend l'axe neutre ($y_0<h/2$) ; au-dessous, il le monte. Si $y_0>h/2$, alors $c=y_0$.
> **Application numérique (Complément)** : $b=40$, $h=60$, $r=10$, $d=40$ mm. $y_0=28.49$ mm ; $c=31.51$ mm ; termes de Steiner $+5444$ (rectangle) et $-41592$ mm⁴ (trou) ; $I_{cir}=7854$ mm⁴ ; $I=6.76\cdot10^5$ mm⁴ ; $S=2.15\cdot10^4$ mm³. Plein : $I=7.2\cdot10^5$, $S=2.4\cdot10^4$. Le trou enlève $13.1\%$ d'aire mais seulement $6.1\%$ de $I$ et $10.6\%$ de $S$.

> [!example] Exemple 1 — Poutre en T contre poutre rectangulaire sous poids propre (p. 48-55)
> Deux poutres encastrées, même masse linéique donc même aire $A=2ab=6\ \mathrm{mm}^2$ : un T (aile $b\times a$ = 3 mm × 1 mm sur une âme $a\times b$ = 1 mm × 3 mm) et un rectangle $2a\times b$ = 2 mm × 3 mm. Charge : poids propre. Laquelle a le plus grand $S$ ?
> **Étape 1 : moment** (p. 49). $q=\rho Ag$ (poids par mètre, ici $\rho$ est la **masse volumique**, pas le rayon de courbure) ; $V=\rho Ag(L-x)$ ; $M(x)=-\rho Ag\,\dfrac{(L-x)^2}{2}$ ; $\lvert M\rvert_{max}=\rho Ag\dfrac{L^2}{2}$ à l'encastrement. Même $M$ pour les deux : seul $S$ compte.
> **Étape 2 : $y_0$ et $c$** (p. 50-51). Origine en bas de l'âme. $A=ab+ab=2ab$ ; $\int y\,dA=a\int_0^by\,dy+b\int_b^{b+a}y\,dy$.
> $$T:\ y_0=\frac{3b+a}{4}=2.5\ \mathrm{mm},\ c_{bas}=2.5,\ c_{haut}=b+a-y_0=1.5\ \mathrm{mm};\qquad\text{rect.}:\ y_0=\frac b2=1.5\ \mathrm{mm},\ c=1.5\ \mathrm{mm}$$
> **Étape 3a : $I$ par Steiner** (p. 52). Âme (vert) : centroïde $y_g=b/2$ ; aile (bleu) : $y_b=b+a/2$. $y_0-y_g=(b+a)/4$ et $y_b-y_0=(b+a)/4$.
> $$I_{z,y_0}=\frac{ab^3}{12}+\frac{ba^3}{12}+2\,ab\left(\frac{b+a}{4}\right)^2=\frac{5ab^3+5a^3b+6a^2b^2}{24}=8.5\ \mathrm{mm^4}$$
> **Étape 3b : $I$ par intégration directe** (p. 53) : $I=a\int_0^b(y-y_0)^2dy+b\int_b^{b+a}(y-y_0)^2dy=\tfrac13[0.5^3+2.5^3+1.5^3\cdot3-3\cdot0.5^3]=8.5\ \mathrm{mm^4}$. Même résultat (calculé deux fois : bon réflexe de contrôle).
> **Rectangle** (p. 54) : $I=\dfrac{2a\,b^3}{12}=\dfrac{ab^3}{6}=4.5\ \mathrm{mm^4}$.
> **Étape 4 : $S$** (p. 55) :
> $$S_T=\frac{8.5}{2.5}=3.4\ \mathrm{mm^3},\qquad S_{rect}=\frac{4.5}{1.5}=3\ \mathrm{mm^3}$$
> (Complément) Côté tendu du T pour $M<0$ (aile en haut) : $S_{haut}=8.5/1.5=5.67\ \mathrm{mm^3}$ ; le maximum est en **compression** au bout de l'âme.
> **Conclusion de la slide** : contraintes max « très semblables » ($\sigma_T/\sigma_{rect}=3/3.4=0.88$, 12 % de moins pour le T) mais $I_T/I_{rect}=1.89$ : la poutre en T est **presque 2 fois plus rigide**, donc sa flèche est environ 2 fois plus faible ($0.53$). Même quantité de matière, même résistance, mais deux fois plus rigide : la forme compte, pas seulement l'aire.

> [!example] Exemple 2 — Poutre d'égale contrainte (p. 56-57)
> Poutre rectangulaire encastrée de longueur $L$, largeur $b$ constante, épaisseur $2f(x)$ variable ; au bout, une partie infiniment rigide de longueur $d$ portant la force $F_0$ vers le bas. Trouver $f(x)$ pour avoir $\lvert\sigma_{max}\rvert=\sigma_0$ partout.
> $M(x)=-F_0(d+L-x)$ (linéaire : $-F_0(d+L)$ en $x=0$, $-F_0d$ en $x=L$).
> $I(x)=\dfrac1{12}b\,[2f]^3=\dfrac{2bf^3}{3}$, $c=f(x)$.
> $$\lvert\sigma_{max}\rvert=\frac{\lvert M\rvert\,c}{I}=\frac{3F_0(d+L-x)}{2b\,f^2(x)}=\sigma_0\;\Rightarrow\;\boxed{f(x)=\sqrt{\frac{3F_0(d+L-x)}{2b\,\sigma_0}}}$$
> Forme parabolique : $f^2$ est **linéaire** en $x$ ($f^2\propto M$). Contrôle de dimension : $F_0/(b\sigma_0)$ est une longueur² ✓. L'épaisseur est maximale à l'encastrement, minimale au bout.

> [!example] Assemblage de plusieurs formes, tableau complet (Complément, illustre p. 40-42)
> Cotes inventées (mm) : demi-disque $r=20$ (face plate en haut, rond en bas, origine en bas), carré $20\times20$ posé dessus ($y\in[20,40]$), triangle base 40, hauteur 30 posé sur le carré ($y\in[40,70]$), barre $40\times10$ collée sur le côté du carré, centrée à $y=30$.
>
> | $i$ | forme | $A_i$ [mm²] | $y_i$ [mm] | $A_iy_i$ | $I_i$ propre [mm⁴] | $A_i(y_i-y_0)^2$ |
> |---|---|---|---|---|---|---|
> | 1 | demi-disque | $\pi r^2/2=628.3$ | $r-\tfrac{4r}{3\pi}=11.51$ | 7233 | $(\tfrac\pi8-\tfrac8{9\pi})r^4=17561$ | 219184 |
> | 2 | carré | 400 | 30 | 12000 | $20^4/12=13333$ | 14 |
> | 3 | triangle | 600 | $40+\tfrac{30}3=50$ | 30000 | $40\cdot30^3/36=30000$ | 235484 |
> | 4 | barre | 400 | 30 | 12000 | $40\cdot10^3/12=3333$ | 14 |
> | $\Sigma$ | | 2028.3 | | 61233 | 64227 | 454696 |
>
> $y_0=61233/2028.3=30.19$ mm. $I=64227+454696=5.19\cdot10^5\ \mathrm{mm^4}$ (le Steiner pèse $87.6\%$). $c_{haut}=70-30.19=39.81$ mm, $c_{bas}=30.19$ mm, donc $S=I/c_{haut}=1.30\cdot10^4$ mm³ (côté du triangle). Contrôle par découpage en tranches fines : mêmes valeurs.

> [!example] Examen 2022, Q1a-b — Moment quadratique d'une section creuse (solution p. 1-2)
> Poutre encastrée en A, section creuse mono-matériau (figure 1.2) : rectangle extérieur $2a$ (selon $z$) $\times\,2b$ (selon $y$), trou $a\times b$ **centré**, avec $a<b$. (Contexte : flambage ; $L$, $F$, $E$ servent aux questions suivantes.)
> **Q1a (1 pt)** : axe neutre ? Section à deux axes de symétrie : $y_0=0$ et $z_0=0$ (au centre du rectangle).
> **Q1b (3 pts)** : $I_{y,z_0}$ et $I_{z,y_0}$. Par différence plein moins trou (le trou est centré, même centroïde, pas de Steiner) :
> $$I_{y,z_0}=\frac{2b\,(2a)^3}{12}-\frac{b\,a^3}{12}=\frac{15}{12}\,b\,a^3=\boxed{\frac54\,b\,a^3}\qquad I_{z,y_0}=\frac{2a\,(2b)^3}{12}-\frac{a\,b^3}{12}=\boxed{\frac54\,a\,b^3}$$
> Le corrigé le refait par les intégrales : $I_{y,z_0}=\int_{-b}^{b}\!\int_{-a}^{a}z^2dz\,dy-\int_{-b/2}^{b/2}\!\int_{-a/2}^{a/2}z^2dz\,dy$, idem avec $y^2$. Pour $I_y$ la dimension au cube est $2a$ (selon $z$, la distance à l'axe $y$) ; pour $I_z$ c'est $2b$.
> Conséquences : $I_z/I_y=b^2/a^2>1$, donc comme $a<b$ la section est plus raide selon $y$ ; c'est $I_y$ (le plus petit) qui décide le flambage en Q1c ([[15_Flambage]], $F_{cr}=(n\pi/L_{eff})^2EI$, $L_{eff}=2L$ pour fixe-libre, $n=1$, $L_1=\pi a\sqrt{5E/48\sigma_{yield}}$ avec $A=3ab$). (Complément) $A=4ab-ab=3ab$, $S_z=I_z/b=\tfrac54ab^2$, $S_y=I_y/a=\tfrac54a^2b$.

> [!example] Examen 2025, Q1a — Même idée, section carrée creuse (solution p. 1)
> Poutre sous flambage (énoncé reconstitué à partir de la solution) : section carrée creuse, côté extérieur $2b$, trou carré de côté $b$ centré.
> Symétrie : axe neutre en $y_0=0$, $z_0=0$. Par différence :
> $$I_{y,z_0}=I_{z,y_0}=\frac{(2b)^4}{12}-\frac{b^4}{12}=\frac{15\,b^4}{12}=\boxed{\frac54\,b^4}$$
> Les deux $I$ sont égaux (section carrée). Servent ensuite à $F_{cr}$ en Q1b et à $A=(2b)^2-b^2=3b^2$ en Q1c. Contrôle : la section enlevée est $1/4$ de l'aire mais seulement $1/16$ de $I$ ($b^4/12$ sur $16b^4/12$).

> [!example] Série 6b.1 — Rectangle creux contre profil en I couché (p. 1-5)
> Deux poutres. A : rectangle creux $b=30$, $d=40$ cm, trou $b_1=6$, $d_1=32$ cm. B : profil en I **couché** (H, ailes verticales), $b=40$, $d=30$, âme horizontale $b_1=32$ de hauteur $d_1=6$ cm. Calculer $I_{z,y_0}$, $S$, $A$, $S/A$.
> **A** (différence) : $I_A=\dfrac{bd^3-b_1d_1^3}{12}$, $S_A=\dfrac{bd^2-b_1d_1^3/d}{6}$ (car $c=d/2$, $S=2I/d$).
> **B** (par somme des 3 pièces, p. 3 : $I=I_1+I_2+I_3$, ou par soustraction) : $I_B=\dfrac{(b-b_1)d^3+b_1d_1^3}{12}$, $S_B=\dfrac{b_1d_1^3/d+(b-b_1)d^2}{6}$, $A_B=b_1d_1+d\,(b-b_1)$.
> $$A_A=1008\ \mathrm{cm^2},\ I_A=1.436\cdot10^5\ \mathrm{cm^4},\ S_A=7.18\cdot10^3\ \mathrm{cm^3},\ \frac{S_A}{A_A}=7.12\ \mathrm{cm}$$
> $$A_B=432\ \mathrm{cm^2},\ I_B=1.858\cdot10^4\ \mathrm{cm^4},\ S_B=1.24\cdot10^3\ \mathrm{cm^3},\ \frac{S_B}{A_B}=2.87\ \mathrm{cm}$$
> **A est plus efficace** ($S/A$ 2.5 fois plus grand). Le profil en I n'est pas efficace pour une flexion selon $z$ (la matière est près de l'axe), mais il serait très efficace pour une flexion selon $y$ (ailes loin de l'axe) : voir 6b.3 où le I est tourné de 90° ($I$ ×5.1, $S/A$ ×3.8).
> **Attention** : voir le piège sur l'aire $A_A$ donnée par la solution.

> [!example] Série 6b.2 — Porte-à-faux triangulaire sous poids propre (p. 6-11)
> Poutre encastrée en A, $L=2$ m, section triangle isocèle largeur $b=40$ mm, hauteur $h=50$ mm, **pointe en bas**, $\gamma=8000\ \mathrm{kg/m^3}$ (la solution prend $80\ \mathrm{kN/m^3}$, soit $g=10$). Poids propre pris en compte. Réactions, $V(x)$, $M(x)$, axe neutre, $\sigma_{c,max}$, $\sigma_{t,max}$.
> **Charge** : $q=\gamma A=\gamma bh/2=80$ N/m. **Réactions** : $R_A=qL=\gamma bhL/2=160$ N ; $M_A=qL^2/2=\gamma bhL^2/4=160$ N m (au mur, sens antihoraire pour tenir un porte-à-faux chargé vers le bas).
> **Diagrammes** : $V(x)=R_A-qx=160-80x$ (droite, de 160 N à 0) ; $M(x)=-M_A+R_Ax-qx^2/2=-160+160x-40x^2$ (parabole de $-160$ N m en $x=0$ à $0$ en $x=L$, toujours $\le0$) ; $\lvert M\rvert_{max}=160$ N m à l'encastrement.
> **Axe neutre** (origine à la pointe, $y$ vers le haut, $b(y)=by/h$, $z\in[-b(y)/2,b(y)/2]$) :
> $$y_0=\frac{\int_0^h y\,\frac{by}{h}dy}{\int_0^h\frac{by}{h}dy}=\frac{bh^2/3}{bh/2}=\frac{2}{3}h\quad(\text{depuis la pointe})$$
> **$I$** : $I_{z,y_0}=\int_0^h\dfrac{by}{h}(y-y_0)^2dy=\dfrac{bh^3}{36}=1.39\cdot10^5\ \mathrm{mm^4}$.
> **Contraintes** : $M<0$ : le **haut** (base large) est en **traction**, à $c_{haut}=h/3$ ; la **pointe** est en **compression**, à $c_{bas}=2h/3$.
> $$\sigma_{t,max}=\frac{\lvert M\rvert_{max}\,h/3}{I}=\frac{12\lvert M\rvert}{bh^2}=\frac{3\gamma L^2}{h}=19.2\ \mathrm{MPa},\qquad\sigma_{c,max}=\frac{\lvert M\rvert\,2h/3}{I}=\frac{24\lvert M\rvert}{bh^2}=\frac{6\gamma L^2}{h}=38.4\ \mathrm{MPa}$$
> Avec $g=9.81$ ($\gamma=78.5\ \mathrm{kN/m^3}$) : $q=78.5$ N/m, $R_A=157$ N, $\sigma_t=18.8$ MPa, $\sigma_c=37.7$ MPa. Remarque : $b$ s'élimine dans $\sigma=3\gamma L^2/h$ (poids et $S$ sont tous deux proportionnels à $b$). La compression est le double de la traction : $c_{pointe}/c_{base}=2$.

> [!example] Série 6b.3 — Poutre sur deux appuis, charge répartie et ponctuelle (p. 12-14)
> Poutre $AB$, $L=4$ m, appuis $A$ et $B$, $q=20$ N/m de $A$ à $C$ ($x=L/2$), force $F=10$ N en $D$ ($x=4L/5$). Le diagramme de $M(x)$ est **donné** : $M_{max}=25.6$ N m en $x=1.6$ m (valeurs $24$ N m en $C$, $14.4$ N m en $D$). Sections : A rectangle plein $b=30$, $d=40$ cm ; B profil en I **debout** (ailes $b=30$ cm de large, âme $b_1=6$, $d_1=32$ cm de haut, $d=40$ cm de hauteur totale). Trouver $\sigma_{max}$ et la section la plus efficace.
> (Calcul des réactions, complément) $R_A=F/5+3Lq/8=32$ N, $R_B=4F/5+Lq/8=18$ N. Dans $0<x<L/2$ : $M=R_Ax-qx^2/2=32x-10x^2$, maximum en $V=0$, $x=R_A/q=1.6$ m, $M_{max}=R_A^2/2q=25.6$ N m. ✓.
> Axe neutre au centre dans les deux cas ($c=d/2$ par symétrie). **A** : $I_A=\dfrac{bd^3}{12}=1.6\cdot10^5$ cm⁴, $S_A=\dfrac{bd^2}{6}=8000$ cm³, $A_A=1200$ cm².
> $$\sigma_{max,A}=\frac{M\,d/2}{I_A}=\frac{6M}{bd^2}=\frac{6\cdot25.6}{0.3\cdot0.4^2}=3.2\ \mathrm{kPa}$$
> **B** : $I_B=\dfrac{bd^3-(b-b_1)d_1^3}{12}=94464\ \mathrm{cm^4}$ (rectangle plein moins deux évidements de $24/2$ cm de large chacun), $S_B=\dfrac{I_B}{d/2}=4723\ \mathrm{cm^3}$, $A_B=432\ \mathrm{cm^2}$.
> $$\sigma_{max,B}=\frac{M\,d/2}{I_B}=5.42\ \mathrm{kPa}$$
> **Efficacité** : $S_A/A_A=6.67$ cm ($0.067$ m), $S_B/A_B=10.93$ cm ($0.109$ m). **B est la plus efficace** : $\sigma_B$ est $1.7$ fois plus grande, mais B ne pèse que $36\%$ de A, avec $59\%$ du module de section. A seule est plus « résistante » parce qu'elle a $2.8$ fois plus de matière.

## Réflexes QCM

**Proportionnalités** (rectangle $b\times h$, flexion autour de l'axe horizontal ; $\kappa=M/EI$ comme la flèche)

| Si... | $I$ | $S$ | $\sigma_{max}$ à $M$ fixé | $\kappa$ (flèche) |
|---|---|---|---|---|
| $h\times2$ | $\times8$ | $\times4$ | $\div4$ | $\div8$ |
| $b\times2$ | $\times2$ | $\times2$ | $\div2$ | $\div2$ |
| toutes les dimensions $\times2$ | $\times16$ | $\times8$ | $\div8$ | $\div16$ |
| disque $d\times2$ | $\times16$ | $\times8$ | $\div8$ | $\div16$ |
| $E\times2$ (même section) | $=$ | $=$ | $=$ | $\div2$ |
| $M\times2$ | $=$ | $=$ | $\times2$ | $\times2$ |
| rectangle $h=2b$ tourné de $90^\circ$ (à plat) | $\div4$ | $\div2$ | $\times2$ | $\times4$ |
| deux planches $h/2$ **non collées** au lieu d'une planche $h$ | $\div4$ | $\div2$ | $\times2$ | $\times4$ |
| trou centré $b/2\times h/2$ dans le rectangle (aire $\times\tfrac34$) | $\times\tfrac{15}{16}$ | $\times\tfrac{15}{16}$ | $\times\tfrac{16}{15}$ | $\times\tfrac{16}{15}$ |
| tube $d_i=d/2$ dans le disque (aire $\times\tfrac34$) | $\times\tfrac{15}{16}$ | $\times\tfrac{15}{16}$ | $\times\tfrac{16}{15}$ | $\times\tfrac{16}{15}$ |
| carré posé sur un coin (vs sur un côté) | $=$ | $\times0.707$ | $\times1.41$ | $=$ |

- Le **matériau** (E) n'entre ni dans $\sigma$ ni dans $I$ ni dans $S$ ; il n'entre que dans $\varepsilon=\sigma/E$ et dans la courbure.
- Même aire, carré contre disque (Complément) : le carré a $I$ $4.7\%$ plus grand et $S$ $18\%$ plus grand.
- Efficacité $S/A$ : rectangle $h/6$, disque $d/8$, limite idéale $h/2$ (toute la matière aux deux extrémités, à $c=h/2$ : $I=Ah^2/4$).
- Profil en I d'aire égale à un carré : $I_I\gg I_{carré}$ (voir clicker p. 29).
- Largeur de la poutre et contrainte : doubler $b$ à $h$ fixé divise $\sigma$ par 2 ; doubler $h$ la divise par 4. **Toujours privilégier $h$.**

**Questions clicker du cours**

> [!question] p. 21-22 : Quel dessin est juste pour l'axe neutre ?
> Poutre faite de tronçons rectangulaires de hauteurs différentes (marches) ; quatre dessins de la ligne rouge « axe neutre » : A) horizontale par tronçon, qui **saute** à chaque changement de section ; B) continue, avec des transitions arrondies ; C) une seule droite sur toute la longueur ; D) ligne brisée en zigzag ; E) autre.
> **A.** L'axe neutre est le centroïde **de chaque section** : $y_0=\int y\,dy\,dz/\int dy\,dz$. Dans un tronçon à section constante, il est horizontal ; à la marche, la section change d'un coup, donc $y_0$ saute (p. 22). B suppose un lissage qui n'existe pas dans le modèle, C ignore que chaque section a son centroïde, D n'a aucun fondement. (La classe a surtout voté A et C.)

> [!question] p. 29-30 : Section carrée $d\times d$ et section « I » de même aire : $I_{car}$ contre $I_I$ ?
> I : ailes $2d\times d/4$ (haut et bas), âme mince de hauteur $h\gg d$. Choix : A $I_{car}=I_I$ ; B $I_{car}\gg I_I$ ; C $I_{car}\ll I_I$ ; D dépend des propriétés du matériau.
> **C : $I_{car}\ll I_I$.** $I=\int y^2dA$ : l'I met la matière loin de l'axe (poids $y^2$). D est faux : $I$ ne dépend pas du matériau. Calcul (Complément) avec âme négligeable et $k=h/d$ : $I_I/I_{car}=3k^2+\tfrac{3}{2}k+\tfrac14$, soit $15$ pour $h=2d$, $83$ pour $5d$, $315$ pour $10d$. (La question réclame « sans calcul ».)

**Question ouverte p. 20** : « que se passe-t-il si la section change et n'est pas symétrique ? » Réponse : l'axe neutre est toujours le centroïde de la section locale (il bouge d'une section à l'autre, p. 21-22), et il y a deux distances $c_{haut}\ne c_{bas}$.

**Vrai / faux**
- En flexion pure, $N=0$ donne l'axe neutre au centroïde : **vrai** si homogène et sans force axiale.
- L'axe neutre est au milieu de la hauteur : **faux** en général (T, triangle) ; vrai si la section est symétrique par rapport à l'axe horizontal.
- $\sigma_x$ est maximale au milieu de la poutre : **faux**, sur les fibres extrêmes ($\sigma=0$ à l'axe neutre).
- $\varepsilon_x$ dépend de $x$ en flexion pure : **faux** ($\rho$ constant).
- $I$ dépend du matériau : **faux**. $\sigma$ dépend de $E$ (poutre homogène) : **faux** ; $\varepsilon$ oui.
- Deux matériaux, même section, même $M$ : même $\sigma$, $\varepsilon$ différente : **vrai**.
- $I=bh^3/12$ est valable autour d'un axe quelconque : **faux** (axe par le centre ; sinon Steiner).
- Steiner $I'=I+Ad^2$ se pose entre deux axes quelconques : **faux** (l'un doit être centroïdal).
- Un trou diminue $I$ : **vrai** (soustraire), mais moins que l'aire si le trou est près de l'axe.
- Pour la même aire, un profil en I est plus résistant qu'un carré : **vrai** (flexion autour de l'axe fort).
- Plus $S$ est grand, plus $\sigma$ est petite : **vrai**.
- Section non symétrique : la traction max et la compression max sont égales : **faux** ($c_{haut}\ne c_{bas}$).
- L'équation $\sigma=-M(y-y_0)/I$ est valable pour une poutre avec $V\ne0$ : **vrai** (p. 7), sans contrainte de cisaillement incluse.

**Réflexes de contrôle** : $I$ en m⁴, $S$ en m³, $\sigma=M/S$ en Pa ; $S$ de dimension (longueur)³ et $I$ (longueur)⁴ ; $y_0$ doit être **dans** la hauteur de la section pour une forme convexe ; $I$ calculé avec Steiner doit être supérieur à $I$ propre ; $I\le A\,c^2$ (borne haute).

## À mettre sur le formulaire

- $\varepsilon_x=-\dfrac{y-y_0}{\rho}$, $\sigma_x=E\varepsilon_x$, $\varepsilon_y=\varepsilon_z=-\nu\varepsilon_x$ ; $\kappa=1/\rho$
- $y_0=\dfrac{\int y\,dA}{A}=\dfrac{\sum A_iy_i}{\sum A_i}$ (homogène, $N=0$) ; trous : $A_i<0$
- $M_z=\dfrac{E}{\rho}I_{z,y_0}$, $\kappa=\dfrac{M_z}{EI_{z,y_0}}$
- $\sigma_x=-\dfrac{M_z}{I_{z,y_0}}(y-y_0)$ ; $M>0$ : bas tendu
- $\lvert\sigma_{max}\rvert=\dfrac{\lvert M\rvert c}{I}=\dfrac{\lvert M\rvert}{S}$, $S=I/c$ ; efficacité $S/A$
- $I_{z,y_0}=\int(y-y_0)^2dA=\int(y-y_0)^2z(y)\,dy$
- Steiner : $I_{x'}=I_x+Ad^2$ (axe $x$ centroïdal) ; assemblage $I=\sum I_i+\sum A_i(y_i-y_0)^2$
- Rectangle $bh^3/12$ ($h\perp$ axe), $S=bh^2/6$ ; creux $\dfrac{BH^3-bh^3}{12}$
- Disque $\dfrac{\pi d^4}{64}$, $S=\dfrac{\pi d^3}{32}$ ; creux $\dfrac{\pi(D^4-d^4)}{64}$ ; tube mince $\pi r^3t$
- Triangle $\dfrac{bh^3}{36}$, $y_0=\dfrac h3$ (base), $c=\dfrac{2h}3,\dfrac h3$ ; demi-disque $y_0=\dfrac{4r}{3\pi}$, $I=0.1098r^4$
- I section : $\dfrac{BH^3-(B-t_w)h^3}{12}$ ; carré : $I=\dfrac{a^4}{12}$ pour tout axe par le centre
- Rayon de giration $r=\sqrt{I/A}$

> [!warning] Pièges
> - **Mauvais axe** : $h$ est la dimension perpendiculaire à l'axe (dans la direction de flexion). Rectangle à plat : $I=hb^3/12$, pas $bh^3/12$.
> - Prendre l'**axe neutre au milieu de la hauteur** pour une section non symétrique (T, triangle, plaque percée, section assemblée) : calculer $y_0$.
> - **Axe neutre = centroïde** seulement pour une poutre homogène **et** sans force axiale ; sinon voir [[10_Charges_Axiales_Poutres_Composites]].
> - Utiliser $I=bh^3/12$ autour d'un axe qui n'est pas par le centre sans corriger par Steiner. Appliquer Steiner entre deux axes non centroïdaux. Mettre $-Ad^2$ quand il faut $+$ (du centroïde vers un autre axe on **ajoute** toujours).
> - Oublier que le **trou** a un centroïde propre (centre du cercle, pas $r/2$) et que son terme de Steiner se **soustrait** aussi ; oublier le signe $-$ de $I_{trou}$.
> - Soustraire les dimensions au lieu des $I$ : $(B-b)h^3/12$ au lieu de $(BH^3-bh^3)/12$.
> - Sections non symétriques : prendre $c=h/2$ ; il y a deux distances. La contrainte max est du côté **le plus éloigné**, et sa nature (traction ou compression) dépend du signe de $M$.
> - Choisir un seul $y$ (origine) pour $A_iy_i$ et un autre pour $y_0$ : tout dans **le même repère**.
> - Oublier le signe $-$ de $\sigma=-M(y-y_0)/I$ (haut comprimé si $M>0$).
> - Unités : mm⁴ en m⁴ ($10^{-12}$), cm⁴ ($10^{-8}$). $S$ en m³.
> - Poids propre : $\rho$ = masse volumique, pas rayon de courbure ; $q=\rho Ag$ (ou $\gamma A$). La solution 6b.2 écrit $\gamma$ en kg/m³ (c'est une masse volumique) puis $80\ \mathrm{kN/m^3}$ : cela suppose $g=10$.
> - 6b.1 : la solution donne $A_A=1.00\cdot10^3\ \mathrm{cm^2}$ et $S_A/A_A=7.18$ cm ; l'aire exacte est $30\cdot40-6\cdot32=1008\ \mathrm{cm^2}$, donc $S_A/A_A=7.12$ cm ($7180.8/1008$). De même $S_B/A_B=1238.4/432=2.87$ cm (la solution donne 2.88). La conclusion A plus efficace ne change pas.
> - 6b.3 : la solution conclut d'abord « A plus efficace que B » (contrainte plus petite, p. 13) puis « B plus efficace » ($S/A$, p. 14). Les deux sont vrais pour des critères différents : à moment égal, A porte mieux ; à **matière égale**, B.
> - Exemple 1 : la slide dit « deux fois plus rigide » et « contraintes très semblables » : chiffres exacts $I_T/I_{rect}=1.89$ et $\sigma_T/\sigma_{rect}=0.88$.
> - La ligne $y_0$ dessinée p. 41 n'est pas au vrai centroïde du dessin (schéma).
> - Donner seulement des nombres : aucun point à l'examen. Écrire l'expression analytique (15/12 $ab^3$...) puis simplifier.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 6b.1 | Rectangle creux contre I couché, $S$ et $S/A$ | $I$ par différence ou somme, $S=2I/d$, efficacité : $A_A=1008$ cm², $S_A=7181$ cm³, $S_A/A_A=7.12$ cm ; $A_B=432$ cm², $S_B=1238$ cm³, $S_B/A_B=2.87$ cm | normale |
| 6b.2 | Porte-à-faux triangulaire sous poids propre | réactions ($160$ N, $160$ N m), $V$, $M$, $y_0=2h/3$ par intégrale, $I=bh^3/36$, traction ≠ compression : $\sigma_t=19.2$ MPa, $\sigma_c=38.4$ MPa | ⭐ |
| 6b.3 | $M(x)$ donné, rectangle contre I debout | $\sigma_{max}$ ($3.2$ kPa et $5.42$ kPa), $I_B=94464$ cm⁴, $S/A$ ($0.067$ m et $0.109$ m) | normale |

Pour l'examen : les sous-questions « $I$ d'une section creuse » (2022 Q1b, 2025 Q1a) et « axe neutre par symétrie » (2022 Q1a) sont du 6b.1. Le calcul d'un $\sigma_{max}$ avec $c\ne h/2$ est du 6b.2. L'exemple 0 (plaque percée) et le tableau d'assemblage ne sont pas dans la série : à refaire sur un exemple.

## Liens
- [[01_Statique_Diagrammes_Des_Forces]]
- [[03_Deformations_3D_Loi_De_Hooke]]
- [[07_Torsion]] (même logique : $\tau=Tr/I_p$, $I_p=2I$ pour un disque)
- [[08_Forces_Internes_Poutres]]
- [[10_Charges_Axiales_Poutres_Composites]]
- [[11_Fleche_Des_Poutres]]
- [[15_Flambage]]
- [[_MICRO-200]]
