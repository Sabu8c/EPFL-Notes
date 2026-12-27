---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-23
updated: 2026-12-23
lectures: [5]
source: ["Torsion Semaine5 CdM I 2026.pdf", "Solutions CdM1 Série 5a.pdf", "Solutions CdM1 Série 5b.pdf", "Quiz CdM Parties 1_2.pdf", "Examen DBriand CdM I 2022 Solutions.pdf", "Examen DBriand CdM I 2023 Solutions.pdf", "Examen DBriand CdM I 2024 Solutions.pdf"]
tags: [torsion, moment-quadratique-polaire, angle-de-torsion, cisaillement, arbre-de-transmission, barre-composite, energie-de-deformation]
---
# 07 — Torsion

> [!info] Scope
> Semaine 5, slides p. 1-65 (numéros = **pages du PDF** ; le numéro imprimé sur la slide est parfois décalé de 1 à 3).
> Couple, loi de Hooke en cisaillement, formule de torsion, angle de torsion, torsion non uniforme, barres composites, concentration de contraintes, puissance, sections non circulaires, énergie.
> Séries 5a, 5b. Quiz Q3. Examens : 2022 Q2, 2023 Q3, 2024 Q3.
> Prérequis : [[01_Statique_Diagrammes_Des_Forces]] (méthode des sections), [[03_Deformations_3D_Loi_De_Hooke]] ($G$), [[05_Deformation_Axiale_Thermique_Energie]] (raideurs série/parallèle, énergie), [[06_Transformation_Mohr_Defaillance]] (contraintes principales, critères).

## Intuition

> [!tip] La pile de pièces de monnaie (p. 19)
> Un arbre rond en torsion = une pile de disques rigides qui pivotent un peu l'un par rapport au suivant. Chaque section reste **plane** et ne se déforme pas, chaque rayon reste **droit** et tourne du même angle. Les disques **glissent** les uns sur les autres : c'est du **cisaillement pur**, sans traction ni compression sur la section (p. 16).

> [!tip] Plus on est loin du centre, plus ça cisaille
> Au centre rien ne bouge. Au bord, le point parcourt le plus long arc. Donc $\gamma$ et $\tau$ croissent **linéairement** avec $r$. La matière du centre travaille peu : un tube creux est presque aussi résistant qu'un arbre plein, et bien plus léger.

> [!tip] Un arbre est un ressort en rotation
> Couple $T$ ↔ force $N$, angle $\phi$ ↔ allongement $\delta$, $GI_p$ ↔ $EA$, $k_t=GI_p/L$ ↔ $EA/L$. Tout ce que tu sais sur les barres en traction se transpose.

> [!tip] La géométrie et le matériau jouent des rôles séparés
> $I_p$ ne dépend que de la section, $G$ que du matériau. La **déformation** est imposée par la géométrie (compatibilité), la **contrainte** suit le matériau ($\tau=G\gamma$). D'où les sauts de $\tau$ dans une barre multi-matériaux.

## Définitions & formules

### Qu'est-ce que la torsion (S5, p. 4-9)
- La semaine s'insère entre la traction/compression (avant) et la flexion (après).
- **Torsion** : sollicitation d'une barre droite par des couples qui tendent à la faire tourner autour de son axe longitudinal. Il faut une paire de couples opposés, ou un couple et un encastrement.
- **Couple** (*torque*) : deux forces égales, parallèles, opposées : moment résultant sans force résultante.
$$T = F\,d \qquad [\mathrm{N\,m}]$$
avec $d$ la distance **perpendiculaire** entre les lignes d'action.
- Exemples : tournevis, arbre entre turbine et générateur (la turbine applique $T$, l'arbre le transmet).
- Cadre du cours : barres circulaires pleines et arbres creux.
  - **Uniforme** : barre prismatique, couple constant.
  - **Non uniforme** : couple et/ou rigidité de section variables le long de la barre.
- Objectifs : représenter un couple, relier $\tau$ et $\gamma$ (Hooke), calculer $I_p$, calculer $\phi$.

### Représentation et signes (S5, p. 10-14)
- Deux représentations : **flèche circulaire** (sens de rotation) ou **vecteur à double pointe** selon l'axe.
- **Règle de la main droite** : pouce selon $+x$, les doigts donnent le sens positif (antihoraire vu depuis le côté $+x$).
- **Couple interne** $T_{int}$ (méthode des sections) : positif si son vecteur pointe selon la **normale sortante** de la face coupée (il « sort » de la coupe).
- Équilibre autour de l'axe : $\sum M_x = 0$. Le couple interne équilibre les couples externes du morceau isolé.
- Conséquence pratique : avec l'axe $x$ partant de l'encastrement, $T_{int}(x) = \sum$ des couples externes (algébriques) situés **à droite** de la coupe. Pas besoin de la réaction.

### Contraintes en torsion et loi de Hooke (S5, p. 16-18)
$$\tau = G\,\gamma$$
- Valable pour un matériau **linéaire élastique**. $\tau$ [Pa], $\gamma$ [rad], $G$ [Pa] module de cisaillement (*shear modulus*).
- Isotrope : $G=\dfrac{E}{2(1+\nu)}$ (voir [[03_Deformations_3D_Loi_De_Hooke]]).
- **Mesure de $G$** : on tord une éprouvette cylindrique (machine Instron), on mesure $T$ et $\phi$ ; la pente de la droite $\tau(\gamma)$ est $G$.

### Déformation et angle de torsion (S5, p. 19-22)
Hypothèses : section circulaire (pleine ou creuse), sections planes qui restent planes et non distordues, rayons qui restent droits, petites déformations.

Une génératrice de longueur $L$ s'incline de $\gamma$ ; son extrémité parcourt l'arc $c\,\phi$. Or cet arc vaut $L\tan\gamma \approx L\gamma$, donc :
$$\gamma_{max}=\frac{c\,\phi}{L},\qquad \gamma(r)=\frac{r\,\phi}{L}=\frac{r}{c}\,\gamma_{max}$$
$$\tau(r)=G\,\frac{r}{c}\,\gamma_{max}=\frac{r}{c}\,\tau_{max}$$
- $c$ : rayon extérieur ; $\phi$ : **angle de torsion** (*angle of twist*), positif antihoraire ; $\phi,\gamma$ **en radians**.
- $\gamma$ = variation de l'angle droit initial entre la génératrice et la section.

### Formule de torsion et moment quadratique polaire (S5, p. 25-27)
Chaque élément $dA$ porte la force $\tau(r)\,dA$, perpendiculaire au rayon (bras de levier $r$). La somme des moments doit valoir $T$ :
$$T=\int_A r\,\tau(r)\,dA=\frac{\tau_{max}}{c}\underbrace{\int_A r^2\,dA}_{I_p}$$
$$\boxed{\tau_{max}=\frac{T\,c}{I_p}}\qquad\boxed{\tau(r)=\frac{T\,r}{I_p}}$$
- $T$ est **toujours le couple interne**.
- $I_p$ [m⁴] : **moment quadratique de torsion** (*polar moment of inertia*), purement géométrique.

Arbre plein ($dA=2\pi r\,dr$) :
$$I_p=\int_0^c 2\pi r^3dr=\frac{\pi c^4}{2}=\frac{\pi d^4}{32},\qquad \tau_{max}=\frac{2T}{\pi c^3}=\frac{16T}{\pi d^3}$$

### Tube creux et tube à paroi mince (S5, p. 28)
Tube épais (intérieur $b$, extérieur $c$) :
$$I_p=\frac{\pi}{2}\left(c^4-b^4\right)=\frac{\pi}{32}\left(D^4-d^4\right)$$
$\tau$ varie de $\tau_{min}=Tb/I_p$ (paroi intérieure) à $\tau_{max}=Tc/I_p$.

Paroi **très mince** ($b\approx c$), $t=c-b$, $r_{ave}=(b+c)/2$ :
$$I_p\approx 2\pi r_{ave}^3 t,\qquad \tau\approx\frac{T}{2\pi r_{ave}^2 t}$$
$\tau$ est quasi uniforme dans l'épaisseur. Ne pas l'utiliser pour un tube épais.

### État de contrainte sur la paroi, torsion + effort axial (S5, p. 29-30)
Un petit carré de surface, aligné avec l'axe, est en **cisaillement pur** : $\tau$ sur les 4 faces ($\tau$ sur la section, et la même valeur sur les plans longitudinaux). Voir [[06_Transformation_Mohr_Defaillance]] :
- $\sigma_{1,2}=\pm\tau$ à $\pm45^\circ$ de l'axe ; $\tau_{max}=\tau$ sur la section droite.
- (Complément) une craie (fragile) casse en hélice à 45° ; un métal ductile cisaille selon la section droite.

Avec une force axiale en plus (axe noté $y$ sur la slide), $\sigma_y=N/A$, $\tau_{xy}=Tr/I_p$, et il **faut transformer** :
$$\sigma_{1,2}=\frac{\sigma_y}{2}\pm\sqrt{\left(\frac{\sigma_y}{2}\right)^2+\tau_{xy}^2},\qquad \tau_{Max}=\sqrt{\left(\frac{\sigma_y}{2}\right)^2+\tau_{xy}^2}$$

### Couple ↔ angle, rigidité (S5, p. 31)
On égale les trois expressions de $\gamma_{max}$ : $\dfrac{\tau_{max}}{G}=\dfrac{c\phi}{L}=\dfrac{Tc}{GI_p}$.
$$\boxed{\phi=\frac{TL}{GI_p}}\qquad \boxed{k_t=\frac{T}{\phi}=\frac{GI_p}{L}}\;[\mathrm{N\,m/rad}]$$
Conditions : $T$, $G$, $I_p$ constants sur $L$, élasticité linéaire, section circulaire.

### Torsion non uniforme : segments (S5, p. 38)
On découpe en tronçons à $T_i$, $G_i$, $I_{p,i}$ constants (coupure à chaque couple appliqué, changement de section ou de matériau) :
$$\phi_{tot}=\sum_{i=1}^{n}\phi_i=\sum_{i=1}^{n}\frac{T_iL_i}{G_i\,(I_p)_i}$$
Somme **algébrique**. Figure de la slide (barre ABCD, couples $T_1\dots T_4$) : $T_{AB}=-T_1$, $T_{BC}=-T_1-T_2$, $T_{CD}=-T_1-T_2+T_3$ (signes propres aux sens dessinés).

### Section variable continue (S5, p. 39)
Tranche $dx$ : $d\phi=\dfrac{T\,dx}{GI_p(x)}$, donc
$$\phi=\int_0^L\frac{T\,dx}{G\,I_p(x)}$$

### Couple distribué (S5, p. 43-45)
$t(x)$ = couple par unité de longueur [N m/m]. $T_{int}$ varie avec $x$ :
$$\phi=\int_0^L\frac{T_{int}(x)\,dx}{G\,I_p(x)}$$
Barre encastrée en $x=0$, libre en $x=L$, $t$ algébrique (positif selon $+x$) :
- **Partie droite** (la plus rapide) : $T_{int}(x)=\int_x^L t(x')\,dx'$.
- **Partie gauche** : il faut d'abord la réaction par l'équilibre global, puis $T_{int}(x)$ par la coupe. Résultat identique.
- Sur les slides, $t$ est dessiné dans le sens négatif : elles écrivent $T_A=\int_0^L -t\,dx'$ et $T_{int}(x)=T_A+\int_0^x t\,dx'=-\int_x^L t\,dx'$. Même physique.

### Barre multi-matériaux concentrique (S5, p. 46)
Noyau-enveloppe (*core-shell*) collé : même angle pour tous, donc $\gamma(r)=r\phi/L$ reste **continue et linéaire**. $\tau(r)=G(r)\,\gamma(r)$ est **discontinue** à l'interface, avec une pente $G_i\phi/L$ dans chaque couche.
```
tau |                     /  couche ext (G plus grand ici)
    |                    /
    |                   |     <- saut : tau_ext/tau_int = G_ext/G_int
    |             _____/
    |       _____/
    |______/___________________ r
    0                 c2      c1
```
(Complément, ressorts en parallèle) $T=\sum T_i$, $\phi$ commun :
$$\phi=\frac{TL}{\sum G_iI_{p,i}},\qquad T_i=T\,\frac{G_iI_{p,i}}{\sum G_jI_{p,j}},\qquad \tau_i(r)=\frac{G_i\,\phi\,r}{L}$$

### Concentration de contraintes (S5, p. 48)
Changement brusque de diamètre ($D\to d$, congé de rayon $r$) :
$$\tau_{max}=K\,\frac{T\,c}{I_p}\quad\quad(c,\ I_p\ \text{du petit arbre})$$
$K$ se lit sur un abaque en fonction de $r/d$, une courbe par $D/d$ (1.09 ; 1.20 ; 2.00). Allure :
- $K$ diminue quand $r/d$ augmente (congé plus doux) : très élevé vers $r/d\approx0.005$ (environ 2 à 4), environ 1.1 à 1.4 à $r/d=0.12$.
- $K$ augmente avec $D/d$.

### Puissance d'un arbre de transmission (S5, p. 49)
Travail : $W=F\,\Delta x$ en translation, $W=T\,\Delta\theta$ en rotation.
$$P=\frac{T\,\theta}{t}=T\,\omega,\qquad \omega=2\pi f=\frac{2\pi n}{60}$$
$P$ [W = N m/s], $\omega$ [rad/s], $f$ [Hz], $n$ [tr/min].
$1\,\mathrm{hp}=33\,000\ \mathrm{ft\,lb/min}=550\ \mathrm{ft\,lb/s}=6600\ \mathrm{in\,lb/s}=745.7\ \mathrm{W}$.

### Barres non circulaires (S5, p. 51-54)
La dérivation précédente exige la **symétrie axiale** (cercle, tube). Une section carrée ou rectangulaire **gauchit** (*warping*) : $\tau$ n'est pas linéaire en $r$.
- $\tau=0$ **dans les coins** ;
- $\tau_{max}$ **au milieu des faces** (au milieu du grand côté pour un rectangle, comme dessiné).

Côtés $a>b$ (ou $a=b$), longueur $L$ :
$$\tau_{max}=\frac{T}{C_1ab^2},\qquad\phi=\frac{TL}{C_2ab^3G},\qquad k_t=\frac{C_2ab^3G}{L}$$
$C_1,C_2$ ne dépendent que de $a/b$ :

| $a/b$ | 1.0 (carré) | 1.2 | 1.5 | 2.0 | 2.5 | 3.0 | 4.0 | 5.0 | 10 | $\infty$ |
|---|---|---|---|---|---|---|---|---|---|---|
| $C_1$ | 0.208 | 0.219 | 0.231 | 0.246 | 0.258 | 0.267 | 0.282 | 0.291 | 0.312 | 0.333 |
| $C_2$ | 0.1406 | 0.1661 | 0.1958 | 0.229 | 0.249 | 0.263 | 0.281 | 0.291 | 0.312 | 0.333 |

### Énergie de déformation (S5, p. 55)
Sans pertes, l'énergie stockée = travail du couple = aire sous la droite $T(\phi)$ :
$$U=W=\frac{T\phi}{2}=\frac{T^2L}{2GI_p}=\frac{GI_p\,\phi^2}{2L}\quad[\mathrm J]$$
(Complément) par tronçons $U=\sum T_i^2L_i/(2G_iI_{p,i})$ ; continu $U=\int_0^L T(x)^2dx/(2GI_p(x))$ ; densité $u=\tau^2/(2G)$.

### Résumé officiel (S5, p. 56)
$\gamma(r)=\frac rc\gamma_{max}$ ; $\tau(r)=\frac rc\tau_{max}$ ; $I_p=\int_Ar^2dA$ ; $\tau(r)=\frac{Tr}{I_p}$ ; $\phi=\frac{TL}{GI_p}$ ; $k_t=\frac{GI_p}{L}$.

## Méthodes

> [!abstract] 1. Contrainte et angle d'un arbre à plusieurs couples (série 5b.1, quiz Q3, exam 2023)
> 1. Diagramme du corps libre ; choisir $+x$, main droite. Réaction par $\sum M_x=0$.
> 2. Couper dans **chaque** tronçon, trouver $T_{int,i}$ avec son signe.
> 3. $I_{p,i}$ (plein ou creux), rayon en mètres.
> 4. $\tau_i=\lvert T_i\rvert c_i/I_{p,i}$ ; le max se prend sur **tous** les tronçons (pas forcément celui du plus gros couple).
> 5. $\phi=\sum T_iL_i/(G_iI_{p,i})$ avec signes ; convertir en degrés à la fin.
> 6. Graphe $\phi(x)$ : linéaire par morceaux, pente $T_i/(G_iI_{p,i})$, $\phi=0$ à l'encastrement (ou au point de référence).

> [!abstract] 2. Dimensionner un arbre (contrainte ET angle)
> 1. Contrainte : $\tau_{adm}=\tau_{yield}/SF$, puis $c_\tau=\left(\dfrac{2T_{max}}{\pi\tau_{adm}}\right)^{1/3}$ (plein).
> 2. Rigidité : $c_\phi=\left(\dfrac{2\sum T_iL_i}{\pi G\,\phi_{adm}}\right)^{1/4}$ avec $\phi_{adm}$ en rad.
> 3. Prendre le **plus grand** des deux rayons. Répondre en diamètre si demandé.
> 4. Tube : $d_{int,max}=\left(D^4-\dfrac{16\,T\,D}{\pi\,\tau_{adm}}\right)^{1/4}$.

> [!abstract] 3. Barres en série (matériaux / sections différents)
> Même $T$, les angles s'ajoutent : $\dfrac1{k_{eq}}=\sum\dfrac1{k_i}$, puis $T=k_{eq}\,\phi$ (5a.2, 5b.4).

> [!abstract] 4. Barre concentrique (parallèle)
> 1. Même $\phi$ à une abscisse donnée. Si l'angle est donné en $x=L/2$, la longueur est $L/2$ : $\gamma(r)=r\,\phi(x)/x$.
> 2. $\tau_i=G_i\gamma$ ; évaluer au rayon **extérieur de chaque couche**.
> 3. Comparer chaque couche à sa propre limite.
> 4. Couple : $T=\dfrac{\phi}{L}\sum G_iI_{p,i}$.

> [!abstract] 5. Rupture d'un assemblage : quelle pièce lâche en premier ? (5b.5)
> Pour chaque couche : $\phi_i=\dfrac{\tau_{y,i}}{SF}\dfrac{L}{G_i\,c_i}$ ($c_i$ = rayon extérieur de la couche). La pièce au **plus petit** $\phi_i$ cède en premier.

> [!abstract] 6. Section ou couple variable : intégrer
> 1. Écrire $r(x)$ (droite entre les deux rayons) et/ou $T(x)=\int_x^Lt\,dx'$. Vérifier les valeurs aux bouts.
> 2. $\phi=\int T(x)\,dx/(G\,I_p(x))$. Utile : $\int\dfrac{dx}{(a+bx)^4}=\dfrac{-1}{3b(a+bx)^3}$.
> 3. $\tau_{max}(x)=2T(x)/(\pi r(x)^3)$ : chercher le max sur $x$.

> [!abstract] 7. Torsion + traction / jauge / critère (examens 2022, 2024 ; 5b.3)
> 1. $\sigma=N/A$ (seulement dans les tronçons chargés axialement), $\tau=Tc/I_p$ à la surface.
> 2. Contraintes principales ou $\tau_{Max}$ (p. 30).
> 3. Critère : contrainte normale max $\sigma_1\le\sigma_y/SF$, ou cisaillement max $\tau_{Max}\le\tau_y/SF$. Isoler l'inconnue **analytiquement** : $\sigma_1=\sigma_a \Rightarrow \sigma=\sigma_a-\tau^2/\sigma_a$.
> 4. Jauge à l'angle $\beta$ : $\varepsilon_x=\sigma/E$, $\varepsilon_y=-\nu\varepsilon_x$, $\gamma_{xy}=\tau/G$, puis $\varepsilon_{x'}=\frac{\varepsilon_x+\varepsilon_y}2+\frac{\varepsilon_x-\varepsilon_y}2\cos2\beta+\frac{\gamma_{xy}}2\sin2\beta$.

> [!abstract] 8. Énergie (exam 2022)
> Arbre bloqué brutalement avec volant : $\tfrac12I_m\omega^2=GI_p\phi^2/(2L)$, isoler $\phi$, puis $\tau=G\phi r/L$.

> [!abstract] 9. (Complément) Arbre encastré aux deux bouts, couple $T_0$ à l'intérieur
> Hyperstatique : $T_A+T_B=T_0$ (en modules) et compatibilité $\phi_A=\phi_B$, donc $T_A=T_0\dfrac{k_A}{k_A+k_B}$, $T_B=T_0\dfrac{k_B}{k_A+k_B}$.

## Exemples

> [!example] Ex. 5.1 — Arbre composite à deux diamètres (p. 33-37)
> $G=28$ GPa. A (encastré) : $d=40$ mm, $L=160$ mm. B : $d=20$ mm, $L=120$ mm. 1200 N m (horaire, donc $-$) à la jonction, 400 N m ($+$) au bout.
> **Réaction** : $T_{mur}-1200+400=0\Rightarrow T_{mur}=800$ N m (antihoraire).
> **Coupes** : $T_A=-1200+400=-800$ N m ; $T_B=+400$ N m.
> $$\tau_A=\frac{\lvert T_A\rvert c_A}{\pi c_A^4/2}=63.7\ \mathrm{MPa},\qquad\tau_B=\frac{T_Bc_B}{\pi c_B^4/2}=255\ \mathrm{MPa}$$
> (La slide écrit $-63.7$ MPa : le signe suit celui de $T_A$.)
> $$\phi_A=\frac{T_AL_A}{GI_{pA}}=-0.0182\ \mathrm{rad}=-1.04^\circ,\quad\phi_B=+0.109\ \mathrm{rad}=6.25^\circ$$
> $$\phi=\phi_A+\phi_B=5.21^\circ\ \text{(antihoraire)}$$
> Leçon : le petit tronçon a 2 fois moins de couple mais 4 fois plus de contrainte.

> [!example] Ex. 5.2 — Barre conique (p. 41-42)
> Encastrée au grand rayon $r_1$, rayon $r_2$ au bout libre, couple $T_0$.
> $r(x)=r_1+(r_2-r_1)x/L$, $I_p(x)=\frac\pi2 r(x)^4$.
> $$\phi=\frac{2T_0}{\pi G}\int_0^L\frac{dx}{r(x)^4}=\boxed{\frac{2T_0L}{3\pi G\,(r_1-r_2)}\left(\frac1{r_2^3}-\frac1{r_1^3}\right)}=\frac{2T_0L\,(r_1^2+r_1r_2+r_2^2)}{3\pi G\,r_1^3r_2^3}$$
> Contrôle : $r_1=r_2=r$ redonne $2T_0L/(\pi Gr^4)$. $\tau_{max}=2T_0/(\pi r_2^3)$, au petit bout.

> [!example] Ex. 5.3 — Longueur d'un fil (p. 57-58)
> Aluminium, $d=6$ mm, $G=27$ GPa : faire un tour complet ($\phi=2\pi$) sans dépasser 42 MPa.
> De $\tau=G\phi c/L$ :
> $$L\ge\frac{cG\phi}{\tau_{max}}=\frac{0.003\cdot27\cdot10^9\cdot2\pi}{42\cdot10^6}=12.12\ \mathrm m$$
> C'est une longueur **minimale**.

> [!example] Ex. 5.4 — On évide un arbre (p. 59-60)
> Plein $D=200$ mm, on retire le cœur de 100 mm ($b=c/2$). Même $\tau_{yield}$ :
> $$\frac{T_2}{T_1}=\frac{I_{p2}}{I_{p1}}=1-\left(\tfrac12\right)^4=\frac{15}{16}=0.9375$$
> Résistance perdue : **6.25 %** seulement, pour 25 % de masse en moins.

> [!example] Ex. 5.5 — Barre composite A (noyau) / B (enveloppe) (p. 61-65)
> $E_A=\frac{10}9$ GPa, $\nu_A=\frac19$ ; $E_B=2.5$ GPa, $\nu_B=0.25$ ; $L=1$ m, $r=3$ mm, $R=5$ mm ; $\phi_0=1$ rad en $x=L/2$.
> $I_{pA}=\pi r^4/2$, $I_{pB}=\pi(R^4-r^4)/2$, barre complète $\pi R^4/2$.
> Couple inconnu : on passe par la cinématique, sur la longueur $L/2$ :
> $$\gamma(\rho)=\frac{2\rho}{L}\phi_0,\qquad\tau(\rho)=\frac{2\rho}{L}G_i\phi_0$$
> $\gamma_{max,A}$ à l'interface ($\rho=r$) : $0.006$. $\gamma_{max,B}$ au bord ($\rho=R$) : $0.010$.
> $G_A=\frac{E_A}{2(1+\nu_A)}=0.5$ GPa, $G_B=1$ GPa.
> $$\tau_{max,A}=3\ \mathrm{MPa},\qquad\tau_{max,B}=10\ \mathrm{MPa}$$
> (Complément) $T_0=(G_AI_{pA}+G_BI_{pB})\,2\phi_0/L=1.84$ N m.

> [!example] Série 5a.3 — Couple distribué triangulaire
> Encastré en A, $t(x)=t_A(1-x/L)$, diamètre $d$.
> a) $T_{int}(x)=\int_x^Lt\,dx'=\dfrac{t_AL}{2}\left(1-\dfrac xL\right)^2$
> b, c) Max en $x=0$ : $T_{max}=t_AL/2$, $\tau_{max}=\dfrac{16T_{max}}{\pi d^3}=\dfrac{8t_AL}{\pi d^3}$
> d) $\phi_B=\dfrac1{GI_p}\int_0^LT_{int}\,dx=\dfrac{t_AL^2}{6GI_p}=\dfrac{16\,t_AL^2}{3\pi Gd^4}$

> [!example] Examen 2023 Q3 — Arbre moteur (puissance)
> Plein $d=50$ mm, $G=80$ GPa, moteur en A : 50 kW à 10 Hz ; B prélève 35 kW, C 15 kW ; AB = 1 m, BC = 1.2 m.
> **Couples** $T=P/(2\pi f)$ : $T_A=796$, $T_B=557$, $T_C=239$ N m (B et C opposés à A).
> **Coupes** : $T_{AB}=T_A=796$, $T_{BC}=T_C=239$ N m.
> $$\tau_{max}=\frac{16T_{AB}}{\pi d^3}=32.4\ \mathrm{MPa}\quad(\tau_{BC}=9.7\ \mathrm{MPa})$$
> $$\phi_{AC}=\frac{T_{AB}L_{AB}+T_{BC}L_{BC}}{GI_p}=0.0162+0.0058=0.0220\ \mathrm{rad}=1.26^\circ$$
> $\phi(x)$ : deux droites croissantes, cassure en B, pente plus faible sur BC.
> e) Arbre creux ($d_i=20$ mm) : les couples $T_B$, $T_C$ changent de **0 %** (fixés par la puissance). Seules $\tau$ et $\phi$ augmentent, de $1/(1-0.4^4)-1=2.6\,\%$.

> [!example] Examen 2024 Q3 — Force axiale + couple, critère de contrainte max
> Cylindre $R=1$ cm, encastré en A ; $F$ axiale en B (milieu), $T=50$ N m en C ; $\sigma_y=250/\pi$ MPa, $SF=2$.
> AB : $\sigma_x=\dfrac{F}{\pi R^2}$, $\sigma_y=0$, $\tau=\dfrac{2T}{\pi R^3}=31.83$ MPa. BC : seulement $\tau$.
> $$\tau_{Max,AB}=\sqrt{\left(\frac{F}{2\pi R^2}\right)^2+\left(\frac{2T}{\pi R^3}\right)^2},\qquad\tau_{Max,BC}=\frac{2T}{\pi R^3}$$
> Critère sur AB : $\sigma_a=\sigma_y/SF=\dfrac{\sigma_x}2+\sqrt{\left(\dfrac{\sigma_x}2\right)^2+\tau^2}$. On isole, on élève au carré : $\sigma_x=\sigma_a-\tau^2/\sigma_a$, donc
> $$F=\pi R^2\left(\sigma_a-\frac{\tau^2}{\sigma_a}\right)$$
> $\sigma_a=39.79$ MPa, $\sigma_x=14.32$ MPa, $\boxed{F=4500\ \mathrm N}$.

> [!example] Examen 2022 Q2 — Volant bloqué, puis jauge
> **Partie 1.** $d=10$ cm, $L=2$ m, $G=10$ GPa, $I_m=0.5$ kg m², $n=1800/\pi$ tr/min donc $\omega=60$ rad/s.
> $I_p=\pi d^4/32$ ; $\tfrac12I_m\omega^2=\dfrac{\pi Gd^4\phi^2}{64L}$ donne
> $$\phi=\frac{4\omega}{d^2}\sqrt{\frac{2LI_m}{\pi G}}=0.1915\ \mathrm{rad}=11.0^\circ\quad(\text{0 au point A bloqué})$$
> $\tau(L/2,\,d/4)=\dfrac{G\phi d}{4L}$ (indépendant de $x$ ; $\phi$ = angle au bout). Numériquement 23.9 MPa.
> **Partie 2.** $c=5$ cm, $F=20$ kN (traction), couple $T$ ; jauge à $20^\circ$ de l'axe, $\varepsilon=4\cdot10^{-4}$ ; $E=20$ GPa, $G=10$ GPa, $\nu=0.3$.
> $\varepsilon_x=F/(\pi c^2E)=1.273\cdot10^{-4}$, $\varepsilon_y=-3.82\cdot10^{-5}$.
> $$\gamma_{xy}=\frac{2}{\sin40^\circ}\left[\varepsilon-\frac{\varepsilon_x+\varepsilon_y}2-\frac{\varepsilon_x-\varepsilon_y}2\cos40^\circ\right]=9.09\cdot10^{-4}$$
> $$T=\frac{G\gamma_{xy}I_p}{c}\approx1785\ \mathrm{N\,m}\qquad(I_p=9.817\cdot10^{-6}\ \mathrm m^4)$$

> [!warning] Données incohérentes dans l'examen 2022
> $E=20$ GPa et $\nu=0.3$ donnent $G=7.69$ GPa, pas 10. La solution officielle (1785 N m) utilise $G=10$. Elle affirme qu'on peut aussi passer par la transformation des contraintes, mais en utilisant $E$ et $\nu$ on trouverait $T\approx1372$ N m. À l'examen : utiliser le $G$ donné et le signaler.

> [!example] Quiz Q3 — Diamètre intérieur maximal d'un tube
> Couples : A 100, B 50, C 80, D 50, E 80 N m ; $D=25$ mm, $\tau_y=120$ MPa, $SF=2$.
> Coupes : $T_{AB}=-100$, $T_{BC}=-50$, $T_{CD}=-130$, $T_{DE}=-80$ N m. Max : 130 N m.
> $$d_1=\left(D^4-\frac{32}{\pi}\,\frac{T_{max}\,D/2}{\tau_y/SF}\right)^{1/4}=18.4\ \mathrm{mm}$$

> [!example] Série 5b.3 — Capteur inertiel : traction + torsion
> Tige $r=2$ µm, $L=4$ mm, $G=40$ GPa, masse $m=8\pi\cdot10^{-6}$ kg ($g=10$), couple $T_0=48\pi$ µN µm.
> $\sigma_z=\dfrac{mg}{\pi r^2}=20$ MPa, $\sigma_x=\sigma_y=0$ ; $\tau=\dfrac{2T_0}{\pi r^3}=12$ MPa (signe négatif avec $T_{int}=-T_0$).
> $\lvert\phi\rvert=\dfrac{2T_0L}{\pi Gr^4}=0.6$ rad $=34.4^\circ$.
> $\tau_{Max}=\sqrt{10^2+12^2}=15.6$ MPa.

## Réflexes QCM

**Proportionnalités** (arbre plein, $T$ donné)

| Si... | $I_p$ | $\tau_{max}$ | $\phi$ | $k_t$ |
|---|---|---|---|---|
| $d\times2$ | $\times16$ | $\div8$ | $\div16$ | $\times16$ |
| $L\times2$ | = | = | $\times2$ | $\div2$ |
| $G\times2$ | = | = | $\div2$ | $\times2$ |
| $T\times2$ | = | $\times2$ | $\times2$ | = |

- À **angle imposé** (et non couple) : $\tau=G\phi r/L$, donc $\tau\propto G$, $\propto d$, $\propto1/L$.
- $U$ à $T$ imposé $\propto L/(Gd^4)$ ; à $\phi$ imposé $\propto Gd^4/L$. $U\propto T^2$ ou $\phi^2$.
- À puissance donnée, tourner deux fois plus vite = couple et $\tau$ divisés par 2.
- Changer de matériau à $T$ imposé : $\tau$ inchangée, seul $\phi$ change.

**Questions clicker du cours**

> [!question] p. 23-24 — Vis $D=8$ mm, $L=10$ cm, $G=190$ GPa, $\phi=-0.4^\circ$. $\tau_{max}$ ?
> Choix : $-106$ MPa ; $-3.04$ GPa ; $-53$ MPa ; $-663$ MPa ; $-26.5$ MPa.
> **C : $-53$ MPa.** $\tau=G\phi c/L$ avec $\phi$ **en radians** et $c=D/2$ (avec $D$ on trouve $-106$).

> [!question] p. 32 — Noyau $d=1$ mm ($G_1=50$ MPa), enveloppe $D=2$ mm ($G_2=10$ MPa), $L=10$ cm, $\phi=1$ rad en $L/2$. $\tau_{max}$ en $L/2$ ?
> Choix : 0.50 ; 1.0 ; 0.10 ; 0.20 ; 0.60 MPa.
> **A : 0.50 MPa.** Noyau à l'interface : $50\cdot1\cdot0.5/50=0.5$ MPa. Enveloppe au bord : $10\cdot1\cdot1/50=0.2$ MPa. Pièges : le max n'est **pas** au bord extérieur, et la longueur est 5 cm.

> [!question] p. 47 — Cu (45 GPa) au centre, Al₂O₃ (90 GPa), inox (68 GPa) dehors. Quelle courbe $\tau(r)$ ?
> **C** : part de 0, droite ; saut **vers le haut** (×2) en $r_1$ ; droite plus raide ; saut **vers le bas** (×68/90) en $r_2$ ; droite. Éliminées : A (ne part pas de 0), B (continue, c'est impossible si les $G$ diffèrent), D (paliers), E (constante).

> [!question] p. 50 — Arbre creux $D=40$ cm, $d=20$ cm, $L=40$ m, $G=77.2$ GPa, $\tau_y=55.8$ MPa, 165 tr/min. Puissance max ?
> Choix : 95.3 ; 12.7 ; 714.5 ; 11.4 MW ; aucune.
> **D : 11.4 MW.** $T=\tau_yI_p/c=657$ kN m, $\omega=17.28$ rad/s, $P=T\omega$. $L$ et $G$ sont inutiles.

**Vrai / faux**
- La torsion crée des contraintes normales sur la section droite : **faux** (cisaillement pur).
- Mais il existe des contraintes normales $\pm\tau$ à 45° : **vrai**.
- $\tau$ max au centre : **faux** (nulle au centre).
- $\tau$ max aux coins d'un carré : **faux** (nulle aux coins, max au milieu des faces).
- $\gamma$ est continue dans une barre noyau-enveloppe, $\tau$ non : **vrai**.
- $\phi$ au bout d'un tronçon non chargé après le dernier couple : il **tourne** avec le reste (rotation de corps rigide), $\tau=0$.

## À mettre sur le formulaire

- $\tau=G\gamma$, $G=E/2(1+\nu)$, $\gamma(r)=r\phi/L$
- $\tau=Tr/I_p$ ($T$ interne) ; plein $\tau_{max}=16T/\pi d^3$
- $I_p=\pi d^4/32=\pi c^4/2$ ; creux $\pi(c^4-b^4)/2$ ; mince $2\pi r^3t$
- $\phi=\sum T_iL_i/G_iI_{pi}=\int T(x)dx/GI_p(x)$ ; $k_t=GI_p/L$
- Série : $1/k=\sum1/k_i$ ; concentrique : $k=\sum k_i$
- Distribué : $T(x)=\int_x^Lt\,dx'$
- Cône : $\phi=\frac{2TL}{3\pi G(r_1-r_2)}(r_2^{-3}-r_1^{-3})$
- $P=T\omega=2\pi fT$, $\omega=2\pi n/60$
- Rectangle : $\tau=T/C_1ab^2$, $\phi=TL/C_2ab^3G$ ; carré $C_1=0.208$, $C_2=0.1406$ (+ tableau)
- $U=T\phi/2=T^2L/2GI_p=GI_p\phi^2/2L$
- $\sigma_{1,2}=\sigma/2\pm\sqrt{(\sigma/2)^2+\tau^2}$ ; contrainte max : $\sigma=\sigma_a-\tau^2/\sigma_a$
- $\tau_{max}=K\,Tc/I_p$ (petit arbre)

> [!warning] Pièges
> - Degrés au lieu de **radians**.
> - Diamètre mis à la place du rayon (facteur 2, 8 ou 16).
> - Couple externe au lieu du couple **interne**.
> - Tube : $D^4-d^4$, jamais $(D-d)^4$.
> - Oublier le signe des $T_i$ dans $\sum\phi_i$.
> - Angle donné à mi-longueur : utiliser $x$, pas $L$.
> - Multi-matériaux : vérifier $\tau$ dans **chaque** couche.
> - Utiliser $\tau=Tr/I_p$ sur une section carrée.
> - tr/min non converties en rad/s.
> - Torsion + traction : ne pas s'arrêter à $\tau$ et $\sigma$, transformer.
> - Résoudre numériquement seulement : zéro point à l'examen ; donner l'expression d'abord.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 5a.1 | Tige de forage, 2 tours | $\tau=G\phi c/L$ (63.6 MPa) | normale |
| 5a.2 | Barre acier/Cu/Al, $\phi=2^\circ$ | raideurs en série ($T=5.1$ N m) | normale |
| 5a.3 | Couple distribué linéaire | $T(x)$, intégration | ⭐ |
| 5a.4 | Tube + cône bout à bout | corps libre, $I_p$, intégrale, superposition ($\phi=18.1$ mrad) | normale |
| 5a.5 | Cône bi-matériau | $I_p(x)$, $\tau_{max}=20$ MPa, $\phi=25$ mrad | normale |
| 5b.1 | Arbre moteur ABCD | dimensionnement contrainte + angle ($d=42.1$ mm) | ⭐ |
| 5b.2 | Rond vs carré, même aire | $C_1,C_2$ ($T_A/T_B=1.356$, $\phi_A/\phi_B=1.198$) | normale |
| 5b.3 | Capteur inertiel | torsion + traction, transformation | ⭐ |
| 5b.4 | Magnétomètre MEMS | série, $T=mB$ ($m=9.79\cdot10^{-9}$ A m²) | normale |
| 5b.5 | Tube acier revêtu SiN | rupture, $SF$, profil $\tau(r)$ | ⭐ |

Repères 5b.5 ($R_1=30$, $R_2=120$, $R_3=122$ mm, $L=1$ m) : $G=80$ et 70 GPa ; $\phi_{rupt}$ avec $SF=2$ : acier 0.0115 rad (cède en premier), SiN 0.0240 rad. Pour $\phi=0.0275$ rad : $R_2'=50$ mm (épaisseur d'acier 20 mm), $R_3'=52$ mm ; $\tau$ acier de 66 à 110 MPa, SiN de 96.3 à 100.1 MPa.

## Liens
- [[01_Statique_Diagrammes_Des_Forces]]
- [[02_Contraintes_Deformations_1D]]
- [[03_Deformations_3D_Loi_De_Hooke]]
- [[05_Deformation_Axiale_Thermique_Energie]]
- [[06_Transformation_Mohr_Defaillance]]
- [[_MICRO-200]]
