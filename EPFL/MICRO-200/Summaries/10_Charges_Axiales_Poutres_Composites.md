---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [7]
source: ["2026_Semaine7b_poutreschargesaxiales_afterclass.pdf", "2026_Series7_Solutions.pdf", "CdM 2022_solution Q1 et Q2 1.pdf", "2025Questions_Solutions_Karampinos.pdf"]
tags: [charge-axiale, superposition, axe-neutre, poutre-composite, rigidite-en-flexion, steiner, contrainte-normale-maximale, interface]
---
# 10 — Poutres chargées axialement et poutres composites

> [!info] Scope
> Semaine 7b, slides **p. 1-41** (numéros = pages du PDF). Partie 1 (p. 5-16) : effort axial + flexion, nouvel axe neutre $y_0'$, exemple de la charge inclinée. Partie 2 (p. 17-41) : poutres composites (déformation continue, contrainte discontinue, axe neutre pondéré par $E$, $\langle EI\rangle$, où est $\sigma_{max}$).
> Série 7 : 7.1 à 7.4. Examens : **2022 Q2a, Q2c** (poutre composite à section triangulaire) et **2025 Q2a, b, f** (sandwich). Les composites sont tombés aux **deux** examens : chapitre très rentable.
> Prérequis : [[09_Flexion_Pure_Moment_Quadratique]] ($\varepsilon_x$, $\sigma_x$, $I_{z,y_0}$, Steiner), [[08_Forces_Internes_Poutres]] ($M_z(x)$, $V(x)$, $N(x)$). Les moments des examens viennent de [[13_Poutres_Hyperstatiques]] : on les cite, on ne les recalcule pas. Suite : [[11_Fleche_Des_Poutres]] ($w''=M/\langle EI\rangle$ pour un composite).
> Hors programme : rien d'annoncé dans ces slides.

## Intuition

> [!tip] Tirer sur une poutre fléchie = décaler le zéro (p. 6-10)
> Sans effort axial, la contrainte est une droite qui passe par zéro à l'axe neutre $y_0$. Une traction uniforme **ajoute la même contrainte à toutes les fibres** : la droite glisse vers la droite, sans changer de pente. Le point où elle coupe zéro monte ou descend : c'est $y_0'$. Si la traction est grande, la droite ne coupe plus zéro dans la section : tout est en traction, $y_0'$ est « hors de la poutre » (p. 10).

> [!tip] Une charge inclinée = une charge verticale + une charge horizontale (p. 11-16)
> On sépare toujours : la composante $\perp$ à l'axe fait de la flexion (avec $M\propto(x-L)$, nulle au bout), la composante $\parallel$ fait de la traction pure (constante). Près de l'encastrement la flexion gagne ; près du bout libre elle disparaît et seule la traction reste. L'axe neutre migre donc vers l'extérieur et part à l'infini en $x=L$.

> [!tip] Les couches se déforment ensemble, mais ne se plaignent pas pareil (p. 21-25)
> Les couches sont collées : un point d'une couche ne peut pas se déformer autrement que son voisin de l'autre couche. Donc $\varepsilon_x(y)$ est **une seule droite**, continue. La contrainte vaut $E_i\varepsilon$ : à déformation égale, la couche **raide** porte plus de contrainte. À l'interface $\varepsilon$ ne bouge pas, $\sigma$ **saute** du rapport des modules.

> [!tip] Pourquoi l'axe neutre est pondéré par $E$ (p. 29-30)
> Il n'y a pas d'effort axial : la somme des forces $\sigma\,dA$ sur la section doit être nulle. Une fibre raide fournit plus de force pour la même déformation, donc plus de bras de levier. Un mètre carré de matériau raide « pèse » $E_i$ fois dans l'équilibre : l'axe neutre est un **centre de gravité où chaque aire est comptée avec son $E$**. Il glisse vers le matériau raide (p. 23 : « l'axe neutre n'est pas au centroïde »). La même logique donne $\langle EI\rangle$ : chaque couche compte avec son module.

> [!tip] Le sandwich : le matériau raide dehors, le mou au milieu (p. 18-19, 41)
> En flexion, le milieu travaille peu et le bord beaucoup. On met le matériau « costaud » à l'extérieur, un matériau léger et faible au centre : plus léger, moins cher, presque aussi rigide. Piège : si le cœur est très **raide** et la peau molle (ex. 2025), le max de $\lvert\sigma\rvert$ est dans le cœur, **à l'interface** (p. 41).

> [!tip] Le max de $\lvert\sigma\rvert$ se cherche en deux étapes indépendantes (p. 33)
> $\sigma_x(x,y)=-\dfrac{M_z(x)}{\langle EI\rangle}\;E(y)(y-y_0)$ est un **produit** d'une fonction de $x$ et d'une fonction de $y$. On maximise chaque facteur séparément : $\lvert M_z\rvert$ le long de la poutre, $\lvert E(y)(y-y_0)\rvert$ sur la hauteur. Le signe de $M_z$ et de $y-y_0$ donne ensuite traction ou compression.

## Définitions & formules

### Rappel de la semaine 7a (S7b, p. 3-4)
Flexion pure ($y$ vertical, $z$ sortant, $M_z>0$ = fibres du bas tendues) :
$$\varepsilon_x=-\frac{y-y_0}{\rho}=-\kappa\,(y-y_0),\qquad \sigma_x=-\frac{M_z(x)}{I_{z,y_0}}(y-y_0),\qquad I_{z,y_0}=\int_A(y-y_0)^2\,dA,\qquad \sigma_{max}=\frac{\lvert M_z\rvert}{I_{z,y_0}}c=\frac{\lvert M_z\rvert}{S}$$
- $y_0$ : axe neutre (**centroïde** pour un seul matériau, $y_0=\int y\,dA/\int dA$) ; $\rho$ : rayon de courbure [m] ; $\kappa=1/\rho$ [1/m] ; $c$ : distance de $y_0$ à la fibre la plus éloignée ; $S=I/c$ : module d'inertie élastique [m³].
- Courbure et moment : $M_z=\dfrac{E}{\rho}I_{z,y_0}$.
- Résumé de la semaine (p. 4) : poutre mono-matériau + charge axiale, formule du nouvel axe neutre ; poutres composites (sans force axiale), formule de flexion composite.

### Superposition : charge axiale + flexion (S7b, p. 9)
Hypothèses : élasticité linéaire, petites déformations, **un seul matériau**. Le principe de superposition (les effets s'additionnent) sépare le problème :
- **élongation pure** due à la force normale $F_x$ (selon $x$) : $\sigma=F_x/A$, uniforme ;
- **flexion pure** due à $F_y$ (donc à $M_z(x)$).

$$\boxed{\sigma_x(x,y)=\frac{F_x}{A}-E\,\frac{y-y_0}{\rho}=\frac{F_x}{A}-\frac{M_z(x)}{I_{z,y_0}}\,(y-y_0)}$$
- $F_x$ = $N(x)$ (positif en traction), $A$ aire de la section, $y_0$ = **axe neutre de la flexion pure** (le centroïde).
- Attention : le $y_0$ calculé pour la flexion pure n'est **plus** le vrai axe neutre, car $\sigma_x(y_0)=F_x/A\neq0$.
- Le diagramme de la slide : (triangle $\oplus$ de la flexion) $+$ (rectangle de la traction) = profil trapézoïdal décalé.

### Nouvel axe neutre $y_0'$ (S7b, p. 10)
Définition : $y_0'$ est la valeur de $y$ où $\sigma_x(y_0')=0$.
$$0=\frac{F_x}{A}-\frac{M_z}{I_{z,y_0}}(y_0'-y_0)\;\Longrightarrow\;\boxed{y_0'=\frac{F_x}{M_z(x)}\,\frac{I_{z,y_0}}{A}+y_0}$$
- Équivalent (slide) : $y_0'=\dfrac{F_x}{AE}\rho+y_0$ avec $\rho=EI/M$.
- $y_0'$ **dépend de $x$** (car $M_z(x)$ change) et de **l'intensité** de $F_x$ (p. 10 : trois profils pour $F_x$ croissant).
- Le signe de $y_0'-y_0$ est celui de $F_xM_z$ : il se déplace du côté **comprimé** par la flexion (là où la traction annule la compression).
- **$y_0'$ peut sortir de la poutre.** Test : $\lvert y_0'-y_0\rvert>c$, avec $c$ la demi-hauteur. Alors $\sigma_x$ garde le même signe sur toute la section.
- Vérification dimensionnelle : $\dfrac{F\,I}{M\,A}$ = N·m⁴/(N·m·m²) = m ✓. Cas limites : $F_x\to0$ donne $y_0'\to y_0$ ; $M_z\to0$ donne $y_0'\to\pm\infty$ (traction pure, pas de zéro).
- Section rectangulaire ($I/A=h^2/12$) : $y_0'-y_0=\dfrac{F_xh^2}{12M_z}$.
- Variante (série 7.1, p. 4) : écrire directement $\sigma=\dfrac{F_x}{A}-\dfrac{M}{I}(y-y_0)$ aux fibres du haut et du bas, ou $\sigma=-\dfrac M I(y-y_0')$ : les deux donnent le même résultat.
- (Complément) force excentrée : une traction $F$ appliquée à la distance $e$ de $y_0$ équivaut à $F$ au centroïde $+$ moment $\pm Fe$, d'où $y_0'=y_0\mp I/(Ae)$, indépendant de $x$ ; pour un rectangle, $y_0'$ sort de la section dès que $e>h/6$ (noyau central, $e=h/6$ met $y_0'$ sur le bord).

### Exemple de la charge inclinée (S7b, p. 11-16)
Poutre encastrée en $x=0$, longueur $L$, section carrée de côté $t$ ($A=t^2$, $I=t^4/12$, $y_0=0$ au milieu de la section), force $F_0$ au bout libre, inclinée de $\alpha$ par rapport à la verticale.

**1. Décomposition (p. 11).** $F_v=F_0\cos\alpha$ (verticale, vers le bas), $F_h=F_0\sin\alpha$ (horizontale, traction).

**2. Force verticale seule (p. 12).** Méthode des sections : $V(x)=F_v$, $M_z(x)=F_v(x-L)$ (nul en $x=L$, maximal $\lvert M\rvert=F_vL$ en $x=0$).
$$\sigma_{x,F_v}=-\frac{M_z}{I}y=-\frac{12F_0\cos\alpha}{t^4}(x-L)\,y$$
L'axe neutre reste en $y=0$ ; la contrainte **de surface** dépend de $x$ (maximale à l'encastrement).

**3. Force horizontale seule (p. 13).** $N(x)=F_h$, uniforme :
$$\sigma_{x,F_h}=\frac{F_h}{A}=\frac{F_0\sin\alpha}{t^2}$$

**4. Superposition (p. 14-15).**
$$\sigma_x(x,y)=-\frac{12F_0\cos\alpha}{t^4}(x-L)\,y+\frac{F_0\sin\alpha}{t^2}$$

**5. Nouvel axe neutre.** $\sigma_x(x,y_0')=0$ :
$$\boxed{y_0'(x)=\frac{\sin\alpha}{\cos\alpha}\,\frac{t^2}{12}\,\frac{1}{x-L}=\frac{t^2\tan\alpha}{12\,(x-L)}}$$
- $y_0'<0$ pour $x<L$ (sous le centre) ; en $x=0$ : $y_0'=-\dfrac{t^2\tan\alpha}{12L}$ (petit si $L\gg t$).
- $y_0'\to-\infty$ quand $x\to L^-$ (p. 16, « diverge vers $-\infty$ pour $x=L$ ») : en $x=L$ le moment est nul, plus de flexion, seule la traction reste, donc plus de zéro.
- $y_0'$ **sort de la section** (passe sous $-t/2$) pour $x>x_s=L-\dfrac{t\tan\alpha}{6}$ : au-delà, toute la section est en traction.
- Contrainte maximale : en $x=0$, haut $y=t/2$ : $\sigma=\dfrac{F_0\,(6L\cos\alpha+t\sin\alpha)}{t^3}$ (traction) ; bas $y=-t/2$ : $\sigma=\dfrac{F_0\,(-6L\cos\alpha+t\sin\alpha)}{t^3}$ (compression si $6L\cos\alpha>t\sin\alpha$, ce qui est le cas ici).
- Courbe de la p. 16 : compatible avec $t=2$, $\tan\alpha=3$, $L=4$ (unités arbitraires lues sur le graphe), soit $y_0'=-1/(4-x)$ ; elle atteint $-t/2=-1$ en $x=3$ (c'est $x_s=L-t\tan\alpha/6=3$ ✓). Ces valeurs sont **déduites** de la figure (Complément).

### Poutres composites : pourquoi (S7b, p. 17-19)
- Un composite est une section faite de plusieurs matériaux collés. Une section peut être plus efficace qu'une autre (grand $I_z$) ; un composite permet de faire **beaucoup mieux** : plus léger, moins cher, plus performant.
- Règle de conception (p. 19) : matériau « costaud » à l'extérieur (c'est là que les contraintes sont élevées), matériau léger et faible au centre. Exemples en photo : sandwich mousse/peaux, nid d'abeille, tubes composites, bois lamellé, poutrelles.
- Objectifs d'apprentissage (p. 17) : exprimer $\varepsilon_x$ par couche ; savoir que $\varepsilon_x$ est **continue** ; exprimer $\sigma_x$ par couche ; savoir que $\sigma_x$ est **discontinue** ; calculer l'axe neutre d'un composite ; formule de flexion pour composites.

### Déformation relative dans un composite (S7b, p. 20-23)
Hypothèse (p. 22-23) : les sections planes (normales à l'axe avant flexion) **restent planes** après flexion ; l'axe neutre garde sa longueur. Une fibre parallèle à l'axe neutre à la distance $y-y_0$ a la longueur $ds=(\rho-(y-y_0))\,d\theta=ds_0-(y-y_0)\dfrac{ds_0}{\rho}$, donc :
$$\boxed{\varepsilon_x(y)=-\frac{y-y_0}{\rho}=-\kappa\,(y-y_0)}$$
- **Même formule qu'en mono-matériau, pour tous les matériaux** : « pour une courbure donnée, la déformation ne dépend pas de la composition » (p. 22). Une seule droite, de pente $-\kappa$, **sans cassure à l'interface**.
- Ici $y_0$ n'est pas le centroïde de la section (p. 23) : $y=0$ est placé à l'axe neutre sur la figure.
- Quiz p. 20-21 : voir Réflexes QCM (réponse A : une droite unique).

### Contrainte dans un composite (S7b, p. 24-25)
La loi de Hooke s'applique **couche par couche** (pas globalement avec un $E$ unique) :
$$\sigma_{x,i}=E_i\,\varepsilon_x=-E_i\,\frac{y-y_0}{\rho}\qquad\text{soit}\qquad\sigma_x(y)=-E(y)\,\frac{y-y_0}{\rho}$$
- $\varepsilon(y)$ est **continue** ; $\sigma(y)$ est **discontinue** aux interfaces.
- À l'interface, entre la couche 1 et la couche 2 : $\sigma_1/\sigma_2=E_1/E_2$ (p. 25 : pentes $1/E_{gris}$ et $1/E_{bleu}$ en traçant $\varepsilon$ en fonction de $\sigma$ ; la plus raide en $\sigma$ est la couche la plus rigide).
- La droite pointillée (p. 25) est celle d'un matériau unique ; la courbe rouge est la contrainte réelle : plus raide dans la couche raide, avec des sauts horizontaux aux interfaces.

### Axe neutre d'un composite (S7b, p. 28-30)
Sans force axiale externe (p. 28), la méthode des sections donne $N(x)=\sum F_x=0$ dans chaque section. Donc :
$$0=N=\iint\sigma_x\,dA=\sum_i\iint_{A_i}\sigma_{x,i}\,dA=-\sum_iE_i\iint_{A_i}\frac{y-y_0}{\rho}\,dA$$
Avec deux matériaux : $E_1\iint_1(y-y_0)\,dA+E_2\iint_2(y-y_0)\,dA=0$. En général :
$$\boxed{y_0=\frac{\sum_iE_iQ_i}{\sum_iE_iA_i}},\qquad Q_i=\iint_{A_i}y\,dA=A_i\,\bar y_i,\qquad A_i=\iint_{A_i}dA$$
- C'est un **centroïde pondéré par le module d'Young** (p. 30).
- $\bar y_i$ = ordonnée du centroïde de la couche $i$, **mesurée depuis la même origine** pour toutes les couches (p. 29 : « attention au choix de l'origine pour les intégrales ») ; le résultat est $y_0$ dans ce repère.
- Dimension : [m]. Bornes : $y_0$ est toujours entre le plus bas et le plus haut des $\bar y_i$ ; il est **tiré vers le matériau le plus raide**.
- Si la section est symétrique **en géométrie et en $E$** par rapport à une droite horizontale, $y_0$ est sur cette droite (2025 Q2a).
- (Complément) Astuce « section transformée » pour des couches rectangulaires de largeurs $b_i$ : remplacer $b_i$ par $b_i\,E_i/E_{ref}$ et chercher le centroïde ordinaire de cette section de matériau unique $E_{ref}$ ; on trouve le même $y_0$ et $\langle EI\rangle=E_{ref}I_{transf}$.

### Moment de flexion, rigidité $\langle EI\rangle$ et formule de flexion composite (S7b, p. 31-32)
Poutre en flexion pure : $M_z(x)=M_0$, $N=0$. L'équilibre des moments autour de l'axe neutre donne $M_z+\iint\sigma_x(y-y_0)\,dA=0$, d'où :
$$M_z(x)=-\iint\sigma_x\,(y-y_0)\,dA=\sum_iE_i\iint_{A_i}\frac{(y-y_0)^2}{\rho}\,dA=\frac1\rho\,\langle EI_{z,y_0}\rangle$$
$$\boxed{\langle EI_{z,y_0}\rangle=\sum_iE_i\,I_{z,y_0,i}}\qquad\boxed{M_z=\kappa\,\langle EI_{z,y_0}\rangle}\qquad\boxed{\sigma_x(x,y)=-\frac{E(y)\,M_z(x)}{\langle EI_{z,y_0}\rangle}\,(y-y_0)}$$
- $\langle EI\rangle$ : **rigidité en flexion** [N·m²].
- $I_{z,y_0,i}$ = moment quadratique de la **couche $i$ par rapport à l'axe neutre $y_0$ du composite** (**pas** par rapport à son propre centroïde !). On le calcule par **Steiner** :
$$I_{z,y_0,i}=I_{z,i}+A_i\,(\bar y_i-y_0)^2$$
où $I_{z,i}$ est le moment de la couche autour de **son** centroïde. Pour un rectangle $bh^3/12$ ; pour un triangle $bh^3/36$ (centroïde à $h/3$ de la base).
- Si on prend l'origine à l'axe neutre, $y_0=0$ (p. 32).
- Vérification : avec un seul matériau $E_i=E$, on retrouve $\sigma=-M(y-y_0)/I$ et $M=EI/\rho$. Limite : tous les $E_i$ multipliés par $k$ : $\langle EI\rangle\times k$, $\sigma$ inchangée à $M$ donné.
- Courbure : $\kappa=\dfrac{M_z}{\langle EI\rangle}$, rayon $\rho=\dfrac{\langle EI\rangle}{M_z}$ ; déformation $\varepsilon_x=-\dfrac{M_z}{\langle EI\rangle}(y-y_0)$.
- Cas des **couches symétriques autour de $y_0$** (sandwich rectangulaire, p. 11 de la série) : on peut écrire directement $I_i=I_{ext}-I_{int}$ (rectangle plein moins le trou), sans Steiner, car toutes les $I$ sont déjà autour de $y_0$.

### Où est $\sigma_{max}$ d'un composite ? (S7b, p. 33-41)
$\sigma_x(x,y)=-\dfrac{M_z(x)}{\langle EI\rangle}E(y)(y-y_0)$. Trois étapes (p. 33) :
1. trouver $x$ qui rend $\lvert M_z(x)\rvert$ maximal ;
2. trouver $y$ qui rend $\lvert E(y)(y-y_0)\rvert$ maximal ;
3. calculer $\langle EI\rangle$ (et $y_0$ avant).

**Où chercher en $y$.** Dans chaque couche, $E_i(y-y_0)$ est une droite en $y$ : son maximum est à une **extrémité de la couche**. Les candidats sont donc :
- la face extérieure du haut et celle du bas ;
- **les deux côtés de chaque interface** (la valeur $E_i\lvert y-y_0\rvert$ est différente de chaque côté : saut).

Dans un mono-matériau, seules les faces comptent. Ici il faut **comparer toutes les valeurs de $E_i\lvert y_I-y_0\rvert$**.

Esquisse pour un composite à deux couches ($E_1$ en haut, $E_2$ en bas, $E_1>E_2$, axe neutre dans la couche du bas, moment $M_z>0$) :
```
 y          eps(y)  continue (en kappa*h)       sigma(y) (E1=300, E2=100, MPa) : exemple série 7.3
 h    ----  -0.375 <======|                      -90 <================|        E1 (haut, 1/4)
 3h/4 ----  -0.125 <==|   (meme valeur            -30 <=====|                  E1, cote haut
                           des 2 cotes)           -10 <==|                     E2, cote bas : SAUT
 y0=5h/8 -- 0         |                            0       |
 0    ----  +0.625       |==========>             +50       |=========>        E2 (bas, 3/4)
```
- $\varepsilon$ : une droite, pente $-\kappa$. $\sigma$ : segments parallèles à $\varepsilon$ dans chaque couche, mais de pente $E_i\times$ la pente de $\varepsilon$, avec un saut de rapport $E_1/E_2=3$ à $y=3h/4$.
- Les valeurs de cet exemple sont recalculées en série 7.3.

**Signe.** Une fois $y^*$ trouvé : $\sigma>0$ (traction) si $M_z(x)(y^*-y_0)<0$, compression sinon. Avec $M_z>0$ : fibres sous $y_0$ en traction, au-dessus en compression.

**Cas où le max est à l'interface (p. 40-41).**
- p. 40 : couche du haut très molle ($E_{bleu}=1$ GPa). Les contraintes en $y=0$ (bas) et en $y=3b/4$ (interface, côté raide) sont presque égales, et toutes deux bien plus grandes qu'en $y=b$. Mais **le bas reste plus grand que l'interface** : $y_0$ est toujours un peu au-dessus de $3b/8$, car la partie molle ne fait que repousser un peu l'axe neutre vers le haut.
- p. 41 : trois couches $E_{petit}/E_{grand}/E_{petit}$ (sandwich à cœur raide) : le max est **aux interfaces**, côté cœur raide, et non aux bords. Exactement le cas 2025 Q2f.

### Effort axial dans un composite : peut-on déplacer la zone de contrainte max en tirant ? (S7b, p. 26-27, Complément pour la formule)
Réponse du cours : **oui (vrai)**. Si l'on tire (force $N$), la contrainte devient $E(y)$ fois une déformation $\varepsilon_x(y)$ où l'on ajoute une constante :
$$\varepsilon_x(y)=\varepsilon_N-\kappa\,(y-y_0),\qquad \sigma_x(y)=E(y)\,\big[\varepsilon_N-\kappa\,(y-y_0)\big]$$
- La droite de $\varepsilon$ se **décale horizontalement**, sans changer de pente. Avec $y_0$ l'axe neutre du composite en flexion pure ($\sum E_iQ_i=y_0\sum E_iA_i$), les deux effets sont découplés : $N=\varepsilon_N\,\langle EA\rangle$ avec $\langle EA\rangle=\sum_iE_iA_i$, et $M_z=\kappa\langle EI\rangle$.
- Donc **$\varepsilon_N=N/\langle EA\rangle$** et $\kappa=M_z/\langle EI\rangle$.
- Nouvel axe neutre (là où $\varepsilon=0$) : $\boxed{y_0'=y_0+\dfrac{\varepsilon_N}{\kappa}=y_0+\dfrac{N}{M_z}\dfrac{\langle EI\rangle}{\langle EA\rangle}}$. Pour un seul matériau on retrouve $y_0'=y_0+\dfrac{N\,I}{M\,A}$ ✓.
- Comme $\sigma(y)=E(y)\varepsilon(y)$, la **position** des contraintes maximales change : le profil $\lvert E(y)\varepsilon(y)\rvert$ est décalé, et le max peut passer d'une face à une interface ou à l'autre face.
- Illustration numérique : exemple « tirer » dans les Exemples (série 7.3 avec $N\neq0$).

## Méthodes

> [!abstract] 1. Axe neutre et contrainte : un matériau, charge axiale + flexion (série 7.1 cas II ; exemple p. 11-16)
> 1. Isoler les efforts internes dans **chaque zone** : $N(x)$, $M_z(x)$ par la méthode des sections ; noter les zones où la section change (7.1 : $x<L/2$ et $x>L/2$).
> 2. Pour chaque zone : $A$, $y_0$ (centroïde), $I_{z,y_0}$.
> 3. $y_0'=y_0+\dfrac{N\,I}{M_z\,A}$ (avec le **signe** de $M_z$).
> 4. $\sigma(y)=\dfrac NA-\dfrac{M_z}{I}(y-y_0)$ ; $\sigma_{max}$ à l'une des deux faces, comparer haut et bas en valeur absolue.
> 5. Si $y_0'$ est hors de la section, **toute** la section a le signe de $N/A$.
> 6. Donner l'expression analytique d'abord, le nombre en dernier.

> [!abstract] 2. Axe neutre $y_0$ d'une poutre composite (7.2, 7.3, 2022 Q2, 2025 Q2a)
> 1. Choisir **une** origine (en général le bas, ou l'axe de symétrie).
> 2. Tableau par couche : $E_i$, $A_i$, $\bar y_i$ (centroïde de la couche, depuis cette origine), $E_iA_i$, $E_iA_i\bar y_i$.
> 3. $y_0=\dfrac{\sum E_iA_i\bar y_i}{\sum E_iA_i}$.
> 4. **Contrôles** : $y_0$ doit être entre le bas et le haut de la section, et **plus proche de la couche raide** que le centroïde géométrique. Si la section est symétrique en forme **et** en $E$ : $y_0$ sur l'axe de symétrie, sans calcul.
> 5. Si l'énoncé donne $y_0$ (2022), l'utiliser, mais on peut le recouper en 20 secondes.

> [!abstract] 3. Rigidité $\langle EI\rangle$ (7.2, 7.3, 7.4, 2022 Q2a, 2025 Q2b)
> 1. Pour chaque couche : $I_{z,i}$ propre (rectangle $bh^3/12$, triangle $bh^3/36$).
> 2. Steiner : $I_{z,y_0,i}=I_{z,i}+A_i(\bar y_i-y_0)^2$.
> 3. $\langle EI\rangle=\sum E_iI_{z,y_0,i}$.
> 4. Raccourci quand toutes les couches sont symétriques autour de $y_0$ (série 7.2, 7.4) : on prend $I$ autour de $y_0$ (ou différence de rectangles), pas de Steiner.
> 5. Contrôle : $\langle EI\rangle$ est entre $E_{min}I_{tot}$ et $E_{max}I_{tot}$ (avec $I_{tot}$ le moment quadratique géométrique de toute la section, autour de $y_0$).
> 6. Variante par intégration (2022 Q2a, méthode 2) : $I_{z,y_0,i}=\int(y-y_0)^2W(y)\,dy$, $W(y)$ = largeur à la hauteur $y$.

> [!abstract] 4. Contrainte normale maximale d'un composite (7.3, 7.4, exemple p. 33-41, 2022 Q2c, 2025 Q2f)
> 1. $M_z(x)$ sur toute la poutre (diagramme). Si la poutre est hyperstatique, les moments sont dans [[13_Poutres_Hyperstatiques]] ; **ne pas refaire** si le résultat est donné ou repris d'une sous-question.
> 2. $x^*$ : l'abscisse de $\lvert M_z\rvert_{max}$ (comparer les extrema et les valeurs aux appuis/extrémités).
> 3. $y_0$ puis $\langle EI\rangle$ (méthodes 2 et 3).
> 4. **Liste des candidats en $y$** : face du haut, face du bas, et les **deux côtés** de chaque interface. Calculer $E_i\lvert y-y_0\rvert$ pour chacun.
> 5. Prendre le plus grand : $\lvert\sigma\rvert_{max}=\dfrac{\lvert M_z(x^*)\rvert}{\langle EI\rangle}\max E\lvert y-y_0\rvert$.
> 6. **Signe** : $\sigma=-\dfrac{M_z}{\langle EI\rangle}E(y)(y-y_0)$. Avec $M_z(x^*)>0$ : fibre sous $y_0$ en traction, au-dessus en compression ; inverser si $M_z<0$.
> 7. Si l'énoncé demande « en fonction de $a,f,L,E_1$ et $\langle EI\rangle$ » (2022) : laisser $\langle EI\rangle$ symbolique.
> 8. Comparer **tous** les extrema de $M_z$ (appuis et extrémités comme points où $V=0$) : $\lvert\sigma\rvert$ max est à $\lvert M\rvert$ max, pas forcément là où $V=0$ (encastrement, extrémité).

> [!abstract] 5. Courbure, rayon, déformations extrêmes (7.2 C et D, 7.3)
> $\rho=\dfrac{\langle EI\rangle}{M_z}$ ou $\kappa=\dfrac{M_z}{\langle EI\rangle}$. Déformation : $\varepsilon=-\dfrac{y-y_0}{\rho}$, aux **faces** extrêmes ; elle **ne dépend pas des $E_i$** (sauf via $\rho$ et $y_0$). La contrainte en un point se lit alors avec $E_i$ de la couche. Si l'énoncé donne $\kappa$ (7.3) : $\sigma=-E_i\kappa(y-y_0)$ directement, sans passer par $M_z$.

> [!abstract] 6. Composite + force axiale (Complément, p. 26-27)
> 1. $y_0$ par la méthode 2, $\langle EA\rangle=\sum E_iA_i$, $\langle EI\rangle$ par la méthode 3.
> 2. $\varepsilon_N=N/\langle EA\rangle$, $\kappa=M_z/\langle EI\rangle$.
> 3. $\sigma(y)=E(y)\big[\varepsilon_N-\kappa(y-y_0)\big]$ ; $y_0'=y_0+\varepsilon_N/\kappa$.
> 4. Candidats : mêmes points (faces, deux côtés des interfaces), comparer.

> [!abstract] 7. Examen : un moment venu d'une autre sous-question, puis un composite
> 1. Repérer dans l'énoncé la réaction/le moment donné (2022 : $M(0)=\tfrac7{100}fL^2$ ; 2025 : $M_z(x)$ avec $M(0)=M_0$) et le citer avec renvoi à [[13_Poutres_Hyperstatiques]].
> 2. Appliquer la méthode 4. Justifier **pourquoi** cette section est celle du max (comparer avec les autres extrema de $M$).
> 3. Réponses en **analytique** d'abord.
> 4. « Traction ou compression ? » : signe de $-M_z(y-y_0)E$ au point trouvé ; justifier en une ligne (« fibre sous $y_0$ et $M_z>0$, donc traction »).

## Exemples

> [!example] Charge inclinée : valeurs (S7b, p. 11-16)
> Voir la dérivation dans « Exemple de la charge inclinée ». Retenir : $\sigma_x=-\dfrac{12F_0\cos\alpha}{t^4}(x-L)y+\dfrac{F_0\sin\alpha}{t^2}$ ; $y_0'(x)=\dfrac{t^2\tan\alpha}{12(x-L)}$ ; $y_0'\to-\infty$ en $x=L$ ; en $x=0$, $\sigma_{haut}=\dfrac{F_0(6L\cos\alpha+t\sin\alpha)}{t^3}$.
> Exemple chiffré (Complément, $t=2$, $\tan\alpha=3$, $L=4$ lus sur la courbe p. 16) : $y_0'(0)=-0.25$, $y_0'(3)=-1$ (bord de la section), $y_0'(3.6)=-2.5$ (hors de la poutre).

> [!example] Série 7.1 : poutre encastrée à deux sections, axe neutre et $\sigma_{max}$ (3 cas)
> Poutre ABC, longueur $L$, encastrée en A ; partie AB ($x<L/2$) : section carrée de côté $h$ ($A_1=h^2$, $I_1=h^4/12$) ; partie BC ($x>L/2$) : section carrée de côté $h/2$ ($A_2=h^2/4$, $I_2=h^4/192$). Moment $M_0$ au bout libre C. Matériau homogène isotrope. Calculer $y_0$ et $\lvert\sigma_{max}\rvert$ (position et valeur). Origine de $y$ en bas à gauche ; chaque partie est analysée **indépendamment**.
> **Cas I (flexion pure).** $M_{int}=M_0$ partout. $y_0=h/2$ (symétrie) dans AB ; dans BC le carré est centré sur la même fibre : $y_0=h/2$.
> $I_1=\dfrac{h^4}{12}$, $c_1=\dfrac h2$ : $\sigma_{max}=\dfrac{M_0c_1}{I_1}=\dfrac{6M_0}{h^3}$ ($x<L/2$). $I_2=\dfrac{(h/2)^4}{12}=\dfrac{h^4}{192}$, $c_2=\dfrac h4$ : $\sigma_{max}=\dfrac{M_0c_2}{I_2}=\dfrac{48M_0}{h^3}$ ($x>L/2$), au haut **et** au bas de la partie mince.
> Le max est donc dans la **partie mince**, en haut et en bas, $\boxed{\lvert\sigma_{max}\rvert=48M_0/h^3}$.
> **Cas II (en plus une force axiale $F_0$ au bout).** $\sigma=\dfrac{F_0}{A}-\dfrac{M}{I}(y-y_0)$. L'axe neutre est $y_0'$ :
> $x<L/2$ : $y_0'=\dfrac h2-\dfrac{F_0h^2}{12M_0}$ ; $x>L/2$ : $y_0'=\dfrac h2-\dfrac{F_0h^2}{48M_0}$ (le signe suit celui de $M_{int}$ pris dans la série).
> Contraintes aux faces : $x\le L/2$ : $\sigma_{haut}=\dfrac{6M_0}{h^3}+\dfrac{F_0}{h^2}$, $\sigma_{bas}=-\dfrac{6M_0}{h^3}+\dfrac{F_0}{h^2}$ ; $x>L/2$ : $\sigma_{haut}=\dfrac{48M_0}{h^3}+\dfrac{4F_0}{h^2}$, $\sigma_{bas}=-\dfrac{48M_0}{h^3}+\dfrac{4F_0}{h^2}$.
> $$\boxed{\lvert\sigma_{max}\rvert=\frac{48M_0}{h^3}+\frac{4F_0}{h^2}}\quad\text{en haut de la partie mince}$$
> Deuxième méthode (série) : $\sigma=-\dfrac{M}{I}(y-y_0')$ avec $y_0'$ : même résultat, plus court quand on veut un seul point.
> Tout est en traction si $y_0'$ sort de la section : partie épaisse $F_0>6M_0/h$, partie mince $F_0>12M_0/h$.
> **Cas III (section asymétrique, alignée en haut, moment pur).** Axe neutre au **centroïde de chaque partie** : $y_0=h/2$ ($x<L/2$), $y_0=3h/4$ ($x>L/2$). Mêmes $I$ et $c$ que le cas I : $\sigma_{max}=\dfrac{48M_0}{h^3}$ dans la partie mince, haut et bas.
> Cas III : la partie mince est alignée sur le haut de la grosse ($y_0=3h/4$). Message : le moment est le même, mais la partie mince a $I_2=I_1/16$ et $c_2=c_1/2$, donc $\sigma$ est **8 fois plus grande** ($48/6$).

> [!warning] Signes dans la solution 7.1 (p. 3, éq. 4.9-4.10)
> La solution écrit $M_{int}=M_0$ puis $y_0'=\dfrac{F_0h^2}{12M_0}\cdots$ avec un signe **moins** : $y_0'=-\dfrac{F_0h^2}{12M_0}+\dfrac h2$, ce qui revient à $M_z=-M_0$ dans $\sigma=-\dfrac MI(y-y_0)$ (selon le sens de $M_0$ dessiné sur la figure 7.1, pris négatif avec la convention du cours). Les résultats aux faces (4.11-4.13) sont cohérents avec cela. À l'examen, **écrire la convention** et le signe de $M_z$ avant d'utiliser $y_0'=y_0+IN/(M_zA)$.

> [!example] Exemple composite p. 33-41 : trouver où $\sigma_x$ est maximal
> Poutre sur deux appuis en $x=1$ m et $x=3$ m (longueur 3 m de $x=0$ à $x=3$), charges 2 kN vers le bas en $x=0$ et 8 kN vers le bas en $x=2$ m. Section : $2a=2$ mm de large, $b=3$ mm de haut ; en bas $E_1=300$ GPa sur $3b/4$ (vert), en haut $E_2=100$ GPa sur $b/4$ (bleu).
> **Partie 1 : $M_z(x)$.** $R_A=7$ kN, $R_B=3$ kN (équilibre). $V=-2$, $5$, $-3$ kN et
> $M_z=-2x$ ($0\le x\le1$), $5x-7$ ($1\le x\le2$), $-3x+9$ ($2\le x\le3$), en kN·m.
> $M(1)=-2$, $M(2)=3$, $M(3)=0$ kN·m : $\lvert M\rvert_{max}=3$ kN·m en **$x=2$ m** (>2 en $x=1$).
> **Partie 2 : $y_0$** (origine en bas) :
> $$y_0=\frac{E_1\frac{3b}{4}\frac{3b}{8}+E_2\frac b4\frac{7b}{8}}{E_1\frac{3b}{4}+E_2\frac b4}=\frac{17}{40}b=0.425\,b\;(1.275\ \mathrm{mm})$$
> Contrôles de la slide : $y_0<b/2$ car $E_1>E_2$ ; $y_0>3b/8$ car la partie bleue existe.
> **Maximiser $E(y)(y-y_0)$** : on compare haut et bas (là où $\lvert y-y_0\rvert$ est le plus grand)
> $E\lvert y-y_0\rvert_{bas}=300\cdot\tfrac{17}{40}b=127.5\,b$ [GPa] ; $E\lvert y-y_0\rvert_{haut}=100\cdot\tfrac{23}{40}b=57.5\,b$ [GPa].
> Pour contrôle, les interfaces : côté vert $300\cdot\tfrac{13}{40}b=97.5\,b$ ; côté bleu $100\cdot\tfrac{13}{40}b=32.5\,b$ : plus petits que le bas.
> $\Rightarrow$ max en **$y=0$** (bas). **$\lvert\sigma\rvert$ est max en $x=2$ m, $y=0$.**
> **Partie 3 : $\langle EI\rangle$** par Steiner. Vert : $I_{1,y_1}=\dfrac{2a(3b/4)^3}{12}$, $\bar y_1=\dfrac{3b}8$ ; bleu : $I_{2,y_2}=\dfrac{2a(b/4)^3}{12}$, $\bar y_2=\dfrac{3b}4+\dfrac b8=\dfrac{7b}8$.
> $$\langle EI\rangle=E_1\Big[I_1+A_1(\bar y_1-y_0)^2\Big]+E_2\Big[I_2+A_2(\bar y_2-y_0)^2\Big]=\frac{1565}{96}\,(2a\,b^3)\ \mathrm{GPa}=0.880\ \mathrm{N\,m^2}$$
> (vert : $\bar y_1-y_0=-b/20$ ; bleu : $\bar y_2-y_0=9b/20$.)
> **Résultat** : $\lvert\sigma\rvert_{max}=\dfrac{M(2)\,E_1y_0}{\langle EI\rangle}=7.82\,\dfrac{M(2)}{2a\,b^2}$, en **traction** (bas, $M>0$). Numériquement $1.3\cdot10^{12}$ Pa : valeur irréaliste (3 kN·m sur une poutre de 3 mm). L'exemple sert la méthode ; la slide ne donne pas de chiffre final.

> [!warning] Erreurs de la slide p. 34 et p. 39
> - p. 34 : « $M_z(x=2\,\mathrm m)=3$ kN/m » : l'unité correcte est **kN·m** (moment).
> - p. 39 : « $y_2=\frac b8+\frac b2$ » : le centroïde de la couche bleue est à $\frac{3b}4+\frac b8=\frac{7b}8$ (la formule écrite donne $\frac{5b}8$, faux). Avec $5b/8$ on trouverait $\langle EI\rangle=12.24$ au lieu de $16.30\,(2ab^3)$ GPa. Le résultat final $\frac{1565}{96}$ correspond à $7b/8$.

> [!example] p. 40 : et si la couche du haut est très molle ($E_{bleu}=1$ GPa) ?
> $y_0/b=0.3756$ (un poil au-dessus de $3/8=0.375$). Valeurs de $E\lvert y-y_0\rvert/b$ en GPa : bas $112.67$ ; interface côté vert $112.33$ ; interface côté bleu $0.37$ ; haut $0.62$.
> Les contraintes en bas et à l'interface (côté raide) sont presque égales et très supérieures à celle du haut ; **le bas reste le max**. Conclusion de la slide : avec une couche molle au-dessus, le max est en bas, juste devant l'interface.

> [!example] p. 41 : 3 couches $E_{petit}/E_{grand}/E_{petit}$
> Section symétrique : $y_0$ au milieu, $\sigma(y)$ est en deux sauts. Le profil $E(y)(y-y_0)$ est faible dans les peaux (petit $E$), fort dans le cœur (grand $E$). Les points les plus chargés sont les **interfaces côté cœur**, pas les faces extérieures. Dans le doute : calculer les 6 valeurs (2 faces, 2 interfaces × 2 côtés).

> [!example] Tirer sur la poutre : la zone de $\sigma_{max}$ se déplace (p. 26-27, valeurs de la série 7.3)
> Section de la série 7.3 : $E_1=300$ GPa en haut sur $h/4$, $E_2=100$ GPa en bas sur $3h/4$, $\kappa=8\cdot10^{-4}/h$, $y_0=5h/8$. Ajouter une déformation uniforme $\varepsilon_N$ (traction) :
>
> | $\varepsilon_N$ | $N/(bh)$ [MPa] | haut | interface (côté $E_1$) | interface (côté $E_2$) | bas | $y_0'/h$ |
> |---|---|---|---|---|---|---|
> | 0 | 0 | $-90$ | $-30$ | $-10$ | $+50$ | 0.625 |
> | $5\cdot10^{-5}$ | 7.5 | $-75$ | $-15$ | $-5$ | $+55$ | 0.6875 |
> | $10^{-4}$ | 15 | $-60$ | 0 | 0 | $+60$ | 0.75 |
> | $1.5\cdot10^{-4}$ | 22.5 | $-45$ | $+15$ | $+5$ | $+65$ | 0.8125 |
> | $2\cdot10^{-4}$ | 30 | $-30$ | $+30$ | $+10$ | $+70$ | 0.875 |
>
> (Contraintes en MPa.) Sans traction le max est **en haut en compression** ($90$). Avec assez de traction, c'est le **bas** ($70$ MPa) puis, avec encore plus, tout passe en traction. La zone de $\lvert\sigma\rvert_{max}$ a changé de face : **vrai**, on peut la déplacer.

> [!example] Série 7.2 : sandwich B/A/B sous moment pur
> Poutre longueur $L$, largeur $w$, épaisseur $4t$ : B (bas, $t$), A (milieu, $2t$), B (haut, $t$). $E_A=9E$, $E_B=3E$. Moment $M$ aux extrémités, rien d'autre.
> **A) Axe neutre.** Symétrie : $y_0=2t$ à vérifier avec la formule :
> $$y_0=\frac{E_AQ_A+E_BQ_B}{E_AA_A+E_BA_B}=\frac{9E(2wt)(2t)+3E(wt)\frac t2+3E(wt)\frac{7t}2}{9E(2wt)+3E(wt)+3E(wt)}=2t$$
> (Complément) numérateur $=36+1.5+10.5=48$, dénominateur $=24$ (en $Ewt$ et $Ewt^2$) ✓.
> **B) Rigidité.** Tout est symétrique autour de $y_0$, pas de Steiner :
> $$\langle EI\rangle=E_AI_A+E_BI_B=9E\frac{w(2t)^3}{12}+3E\Big(\frac{w(4t)^3}{12}-\frac{w(2t)^3}{12}\Big)=20\,E\,w\,t^3$$
> **C) Rayon pour $M=0.2\,Ewt^2$.** $\rho=\dfrac{\langle EI\rangle}{M}=\dfrac{20Ewt^3}{0.2Ewt^2}=100\,t$.
> **D) Déformations extrêmes.** $\varepsilon=-\dfrac{y-y_0}{\rho}$, $y\in[0,4t]$ : en $y=4t$ : $\varepsilon=-\dfrac{2t}{100t}=-0.02$ (compression max) ; en $y=0$ : $+0.02$ (traction max).
> **E) $E=100$ MPa, $t=10$ mm.** $\rho=1000$ mm. Candidats en traction (en dessous de $y_0=20$ mm) :
> B en $y=0$ : $\sigma=E_B\dfrac{20}{1000}=300\cdot0.02=6$ MPa ; A en $y=t=10$ mm (interface, côté A) : $\sigma=E_A\dfrac{10}{1000}=900\cdot0.01=9$ MPa.
> $\Rightarrow$ **traction max 9 MPa à l'interface A/B du bas** (côté A) ; côté B de cette interface : $3$ MPa (saut ×3).
> **F) Profil $\sigma_x(y)$** : droite de pente $E_B$ ou $E_A$ par morceaux : en haut $-6$ (face B), $-3$ (interface, côté B), $-9$ (interface, côté A, $y=3t$) ; $0$ en $y=2t$ ; $+9$ (A, $y=t$), $+3$ (B, $y=t$), $+6$ (B, $y=0$). Max en traction en $y=t$ (point $p_2$), max en compression en $y=3t$ (point $p_1$) : **les maxima sont aux interfaces**, pas aux faces.

> [!example] Série 7.3 : section à deux couches, $\kappa$ donnée
> $E_1=300$ GPa (haut, $h/4$), $E_2=100$ GPa (bas, $3h/4$), largeur $b$, $\kappa=\dfrac{8}{h}\cdot10^{-4}$. a) $\sigma_x(y)$ ; b) $\lvert\sigma\rvert_{max}$.
> **Axe neutre** (origine en bas) :
> $$y_0=\frac{E_2\frac{3}{4}b h\cdot\frac{3h}{8}+E_1\frac14bh\cdot\frac{7h}{8}}{E_2\frac34bh+E_1\frac14bh}=\frac{5}{8}h$$
> **Contrainte** : $\sigma_x=-E(y)\,\kappa\,(y-y_0)$ (on donne $\kappa$, donc pas besoin de $\langle EI\rangle$) :
> bas ($y=0$, $E_2$) : $+E_2\kappa\frac58h=\mathbf{+50}$ MPa ;
> interface côté $E_2$ ($y=\frac34h$) : $-E_2\kappa\frac h8=-10$ MPa ; côté $E_1$ : $-E_1\kappa\frac h8=-30$ MPa ;
> haut ($y=h$, $E_1$) : $-E_1\kappa\frac38h=\mathbf{-90}$ MPa.
> $\boxed{\lvert\sigma\rvert_{max}=90\ \mathrm{MPa}}$ en haut, en **compression**. (Répartition : la droite avec une cassure et deux pentes $E_2$ et $E_1$ de la fig. 0.2 de la série.)
> (Complément) $\langle EI\rangle=\dfrac{425}{32}bh^3$ GPa, soit $M=\kappa\langle EI\rangle$.

> [!example] Série 7.4 : plaque agglomérée recouverte de fibre de verre
> Largeur 5 cm, parois B (fibre de verre, $E_B=27.5$ GPa) de 0.25 cm en haut et en bas, panneau central A (aggloméré, $E_A=10$ GPa) de 1 cm ; $h=2t_B+t_A=1.5$ cm ; $M=28$ N·m. $\sigma_A,\sigma_B$ maximales.
> Symétrie, donc $y_0=0$ (origine au milieu) ; $I_A=\dfrac{w\,t_A^3}{12}=0.417\ \mathrm{cm^4}$, $I_B=\dfrac w{12}(h^3-t_A^3)=0.990\ \mathrm{cm^4}$ (le B n'est pas un bloc plein : différence). Pas de Steiner (tout autour de $y_0=0$).
> $$\langle EI\rangle=E_AI_A+E_BI_B=313.8\ \mathrm{N\,m^2},\qquad \sigma_A=\frac{M\,E_A}{\langle EI\rangle}\frac{t_A}2,\qquad\sigma_B=\frac{M\,E_B}{\langle EI\rangle}\frac h2$$
> $$\boxed{\sigma_A=4.46\ \mathrm{MPa},\qquad\sigma_B=18.4\ \mathrm{MPa}}\quad(\rho=11.2\ \mathrm m)$$
> Précision : $\sigma_A$ est la contrainte dans A à l'**interface** ($y=t_A/2$) ; $\sigma_B$ est à la face extérieure. Au côté B de l'interface : $12.3$ MPa (saut).
> **Question inversée** (verre au centre, aggloméré dehors) : la solution du cours ne donne que la première partie ; (Complément) $\langle EI\rangle=213.5\ \mathrm{N\,m^2}$, $\rho=7.63$ m ; verre à l'interface $18.0$ MPa (**max**), aggloméré à l'interface $6.56$ MPa, aggloméré à la face $9.83$ MPa. Le max passe à l'interface, dans le matériau raide placé au centre.

> [!example] Examen 2022, Q2a : $\langle EI\rangle$ d'une section en losange (triangles $E_1$ et $E_2=2E_1$)
> Poutre composite de longueur $L$, encastrée en A, support fixe en B ($x=4L/5$, bloque $y$), force répartie $f$ [N/m] vers le haut. Section : deux triangles de base $b$ et de hauteur $a$ collés par leur base : triangle du haut (vert, $E_1$, de $y=a$ à $y=2a$, pointe en haut) et triangle du bas (bleu, $E_2=2E_1$, de $y=0$ à $y=a$, pointe en bas). Axe neutre donné $y_0=\dfrac{8a}9$ du bas. Indice : triangle, $I_z=\dfrac{a^3b}{36}$ autour de son centroïde.
> Q2a : $\langle EI_{z,y_0}\rangle$ en fonction de $a,b,E_1$.
> **Contrôle de $y_0$** : $A_1=A_2=ab/2$, $\bar y_1=a+\frac a3=\frac{4a}3$, $\bar y_2=\frac{2a}3$ : $y_0=\dfrac{E_1\frac{4a}{3}+2E_1\frac{2a}3}{E_1+2E_1}=\dfrac{8a}9$ ✓.
> **Méthode 1 : Steiner.**
> $$I_{z,y_0,1}=\frac{a^3b}{36}+\frac{ab}2\Big(\frac{4a}3-\frac{8a}9\Big)^2=\frac{a^3b}{36}+\frac{ab}2\frac{16a^2}{81}=\frac{41}{324}a^3b$$
> $$I_{z,y_0,2}=\frac{a^3b}{36}+\frac{ab}2\Big(\frac{2a}3-\frac{8a}9\Big)^2=\frac{a^3b}{36}+\frac{ab}2\frac{4a^2}{81}=\frac{17}{324}a^3b$$
> $$\boxed{\langle EI_{z,y_0}\rangle=E_1\frac{41}{324}a^3b+2E_1\frac{17}{324}a^3b=\frac{75}{324}E_1a^3b=\frac{25}{108}E_1a^3b}$$
> **Méthode 2 : intégrale** $I_{z,y_0,i}=\int(y-y_0)^2W(y)\,dy$ avec $W=2b-\frac bay$ pour $a<y<2a$ (triangle du haut) et $W=\frac bay$ pour $0<y<a$ : donne les mêmes $\frac{41}{324}$ et $\frac{17}{324}\,a^3b$.
> Remarque : $\langle EI\rangle$ ne dépend de la forme que par $E_iI_i$ ; on gagne du temps avec Steiner (valeurs de $I$ propres données par l'indice).

> [!example] Examen 2022, Q2c : contrainte maximale à l'encastrement
> Q2c : en $x=0$, trouver $\lvert\sigma_x\rvert_{max}$ en fonction de $a,f,L,E_1,\langle EI\rangle$ ; traction ou compression ?
> **Moments** (cités, voir [[13_Poutres_Hyperstatiques]]) : réaction en B : $B_y=\dfrac{43fL}{80}$ ; à l'encastrement $A_x=0$, $A_y=-\dfrac{37fL}{80}$, $M_A=\dfrac{7fL^2}{100}$. En $x=0$ : $M_z(0)=\dfrac{7fL^2}{100}>0$ (poutre fléchie « concave vers le haut » à l'encastrement : fibres du bas tendues). Section A en flexion pure. (L'autre extremum de $M_z$ à $x=\frac{37L}{80}$ vaut $-\frac{473}{12800}fL^2\approx-0.037fL^2$, de valeur absolue plus faible que $0.07fL^2$ : le max est bien en $x=0$.)
> **Déformation** : $\varepsilon_x(y)=-\dfrac{M_A}{\langle EI\rangle}(y-y_0)=-\dfrac{7fL^2}{100\langle EI\rangle}\Big(y-\dfrac{8a}9\Big)$.
> **Contrainte** (matériau du lieu) : $\sigma_x=E_2\varepsilon_x$ pour $0\le y<a$ (bleu, $E_2=2E_1$) ; $E_1\varepsilon_x$ pour $a<y\le2a$.
> $$\sigma_x(y)=\begin{cases}-\dfrac{7E_1fL^2}{50\langle EI\rangle}\Big(y-\dfrac{8a}9\Big)&0\le y<a\\[2mm]-\dfrac{7E_1fL^2}{100\langle EI\rangle}\Big(y-\dfrac{8a}9\Big)&a<y\le2a\end{cases}$$
> **Candidats** ($E\lvert y-y_0\rvert$, en unités $E_1a$) : bas $y=0$ : $2\cdot\frac89=\frac{16}9$ ; interface côté bleu $y=a$ : $2\cdot\frac19=\frac29$ ; interface côté vert : $\frac19$ ; haut $y=2a$ : $\frac{10}9$. Le plus grand est le **bas**.
> $$\boxed{\lvert\sigma_x\rvert_{max}=\lvert\sigma_x(y=0)\rvert=\frac{28\,E_1\,a\,f\,L^2}{225\,\langle EI_{z,y_0}\rangle}}\qquad\Big(=\frac{336}{625}\frac{fL^2}{a^2b}\text{ avec }\langle EI\rangle=\tfrac{25}{108}E_1a^3b\Big)$$
> Calcul : $E_2M_A\,y_0/\langle EI\rangle=2E_1\cdot\frac{7fL^2}{100}\cdot\frac{8a}9/\langle EI\rangle=\frac{112}{900}=\frac{28}{225}$ ✓.
> **Traction**, car $y=0<y_0$ et $M_z>0$ : $\sigma_x(0)>0$.
> Autres valeurs (Complément), en $\frac{fL^2}{a^2b}$ : interface bleu $-\frac{42}{625}$ ; interface vert $-\frac{21}{625}$ ; haut $-\frac{42}{125}$ (compression).

> [!example] Examen 2025, Q2a, b, f : sandwich $E_1$ (cœur) / $E_2$ (peaux)
> **Énoncé reconstitué** (donnée reconstituée à partir de la solution manuscrite) : poutre de longueur $L$, appuis en A, B (au milieu) et C, moment $M_0$ à chaque extrémité (A et C), section de largeur $a$ : cœur carré $a\times a$ en $E_1=E$ pour $\lvert y\rvert\le a/2$, et deux peaux $a\times a$ (en $\frac a2<\lvert y\rvert<\frac{3a}2$) de module $E_2$ avec $E_1>E_2$, $E_2=E/26$ (déduit du résultat). $y$ vertical, origine au centre.
> **Q2a : axe neutre.** $y_0=\dfrac{E_1\iint_1y\,dA+2E_2\iint_2y\,dA}{E_1\iint_1dA+2E_2\iint_2dA}$ ; par **symétrie** de la section (forme et $E$) par rapport à l'axe $z$ : $\boxed{y_0=0}$. Aucun calcul : le numérateur est nul.
> **Q2b : rigidité.** Cœur : $I_{z,y_0,1}=\dfrac{a\cdot a^3}{12}=\dfrac{a^4}{12}$. Peau (carré $a\times a$, centre à la distance $a$) : Steiner $I_{z,y_0,2}=\dfrac{a^4}{12}+a^2\cdot a^2=\dfrac{13a^4}{12}$.
> $$\langle EI_{z,y_0}\rangle=E_1I_1+2E_2I_2=\frac{Ea^4}{12}+2\frac E{26}\frac{13a^4}{12}=\frac{Ea^4}{12}+\frac{Ea^4}{12}=\boxed{\frac{Ea^4}6}$$
> **Q2f : contrainte max.** Moment (venu de [[13_Poutres_Hyperstatiques]], on le cite) : $M_z(x)=M_0\Big(1-\dfrac{3x}L\Big)$ pour $0\le x\le\dfrac L2$ et $M_0\Big(\dfrac{3x}L-2\Big)$ pour $\dfrac L2\le x\le L$ ; $M_z(0)=M_z(L)=M_0$, $M_z(L/2)=-M_0/2$. Donc $\lvert M_z\rvert_{max}=M_0$ aux extrémités (A et C).
> $$\sigma_x(x,y)=-\frac{E(y)M_z(x)}{\langle EI\rangle}\,y$$
> Candidats en $x=0$ ($M=M_0$), avec $\langle EI\rangle=\dfrac{Ea^4}6$ :
> $y=\pm\dfrac a2$ (interface, **côté cœur** $E_1=E$) : $\sigma=\mp\dfrac{E\,M_0\,6}{E a^4}\dfrac a2=\mp\dfrac{3M_0}{a^3}$ ;
> $y=\pm\dfrac a2$ (interface, côté peau $E_2$) : $\mp\dfrac{3M_0}{26a^3}$ ;
> $y=\pm\dfrac{3a}2$ (faces extérieures, $E_2$) : $\mp\dfrac{9M_0}{26a^3}$.
> ```
>  y
> 3a/2 --  sigma = -9M0/(26a^3)  <=|            peau (E2 = E/26)
>  a/2 --  sigma = -3M0/(26a^3)  <|             interface, cote peau   (SAUT x26)
>  a/2 --  sigma = -3M0/a^3      <========|     interface, cote coeur  (E1 = E)
>   0  --         0                        |
> -a/2 --  sigma = +3M0/a^3               |========>   cote coeur
> -a/2 --  sigma = +3M0/(26a^3)           |>           cote peau
> -3a/2 --  sigma = +9M0/(26a^3)            |=>         peau
> ```
> Le max est dans le **cœur, à l'interface**, parce que $E_1>E_2$ : même cas que la slide p. 41.
> $$\boxed{\lvert\sigma_{max}\rvert=\frac{M_0\,(a/2)\,E}{Ea^4/6}=\frac{3M_0}{a^3}}\quad\text{en }y=\pm\frac a2$$
> (compression en $y=+a/2$, traction en $y=-a/2$ pour $M_0>0$ en $x=0$ et $x=L$ ; au milieu $M=-M_0/2$ renverse les signes mais $\lvert\sigma\rvert$ y vaut moitié.)

## Réflexes QCM

**Proportionnalités** (composite sandwich, toutes les couches changées ensemble)

| Si... | $y_0$ | $\langle EI\rangle$ | $\sigma_{max}$ à $M$ donné | $\sigma_{max}$ à $\kappa$ donné |
|---|---|---|---|---|
| tous les $E_i\times2$ | = | $\times2$ | = | $\times2$ |
| largeurs $\times2$ | = | $\times2$ | $\div2$ | = |
| épaisseurs (et positions) $\times2$ | $\times2$ | $\times8$ | $\div4$ | $\times2$ |
| largeur ET hauteur $\times2$ | $\times2$ | $\times16$ | $\div8$ | $\times2$ |
| $M\times2$ | = | = | $\times2$ | (sans objet) |

- Tous les $E_i$ multipliés par le même facteur : $y_0$ et la forme de $\sigma(y)$ ne changent pas ; $\rho$ est divisé par ce facteur à $M$ donné (la poutre se courbe moins).
- Axe neutre pondéré : doubler $E$ d'une seule couche déplace $y_0$ **vers** cette couche.
- À $M$ donné, $\varepsilon$ ne dépend que de $\langle EI\rangle$ : $\varepsilon\propto M/\langle EI\rangle$.
- Mono-matériau avec charge axiale : $y_0'-y_0=\dfrac{F_xI}{M_zA}\propto\dfrac{F_x}{M_z}$ ; section rectangulaire $\propto h^2$.
- Charge inclinée (p. 16) : $y_0'\propto\tan\alpha\cdot t^2/(x-L)$.

**Questions clicker du cours**

> [!question] p. 7-8 : une poutre encastrée en $x=0$ porte au bout $F_x=10$ N (vers $+x$) et $F_y=10$ N vers le bas. Où est l'axe neutre ?
> Choix : A. plus haut que le milieu ; B. au centre de la poutre ; C. plus bas que le milieu.
> **C : plus bas que le milieu.** La flexion due à $F_y$ (vers le bas) met le **haut** en traction et le **bas** en compression à l'encastrement ; la traction axiale ajoute le même $\sigma>0$ partout, ce qui annule la compression du bas : le zéro passe sous le milieu. (Sur la slide : $\sigma_{F_y}(y)$ + $\sigma_{F_x}$ = droite décalée vers le bas.) Réponses du vote : A 19 %, B 50 %, C 31 %.

> [!question] p. 20-21 : $\varepsilon_x$ dans une poutre composite, quel graphe est juste ?
> Choix : A. une droite $\varepsilon\propto(y-y_0)$, même pente pour tous les matériaux ; B. droites de pentes différentes par matériau ; C. droites avec discontinuité à l'interface.
> **A.** $\varepsilon=-(y-y_0)/\rho$ ne dépend pas du matériau : une droite, continue (les couches collées se déforment ensemble). Ce qui saute, c'est $\sigma$.

> [!question] p. 26-27 : peut-on déplacer la zone de contrainte max en tirant sur une poutre composite ?
> Choix : A. vrai ; B. faux.
> **A. Vrai** (70 % ont répondu vrai). Tirer ajoute une déformation uniforme $\varepsilon_N$ : $\varepsilon(y)$ se décale, $\sigma_i=E_i\varepsilon$ aussi. Le point où $\lvert\sigma\rvert$ est max passe d'une face à une autre (ou à une interface). Voir l'exemple chiffré avec $\varepsilon_N$ croissant.

**Vrai / faux**
- $\varepsilon_x(y)$ est continue aux interfaces d'un composite : **vrai**.
- $\sigma_x(y)$ est continue aux interfaces : **faux** (saut $E_1/E_2$).
- L'axe neutre d'un composite est le centroïde géométrique : **faux**, c'est le centroïde pondéré par $E$.
- Avec une charge axiale, l'axe neutre est toujours en $y_0$ : **faux** : $y_0'=y_0+F_xI/(M_zA)$.
- $y_0'$ peut sortir de la poutre : **vrai**.
- $\sigma_{max}$ d'un composite est toujours sur une face extérieure : **faux**, aussi aux interfaces (côté raide).
- $\sigma_{max}$ est toujours dans le matériau le plus raide : **faux** en général. C'est le cas aux examens 2022 et 2025 et en 7.2, mais une couche raide proche de l'axe neutre peut être moins chargée qu'une face souple éloignée : on compare toujours $E\lvert y-y_0\rvert$.
- $\langle EI\rangle=E_{moyen}\,I_{total}$ : **faux** sauf matériau unique.
- Steiner par couche pour $\langle EI\rangle$ : **oui**, avec $\bar y_i-y_0$ ($y_0$ du composite).
- Matériau raide à l'extérieur : **plus efficace** en flexion (bras de levier maximal).

## À mettre sur le formulaire

- $\sigma_x=\dfrac{F_x}{A}-\dfrac{M_z}{I_{z,y_0}}(y-y_0)$ ; $y_0'=y_0+\dfrac{F_xI_{z,y_0}}{M_zA}$ (rectangle : $+\dfrac{F_xh^2}{12M_z}$)
- Charge inclinée : $F_v=F_0\cos\alpha$, $F_h=F_0\sin\alpha$ ; $y_0'(x)=\dfrac{t^2\tan\alpha}{12(x-L)}$, diverge en $x=L$
- Composite : $\varepsilon_x=-\dfrac{y-y_0}{\rho}$ (continue) ; $\sigma_{x,i}=E_i\varepsilon_x$ (saute, rapport $E_1/E_2$)
- $y_0=\dfrac{\sum E_iQ_i}{\sum E_iA_i}$, $Q_i=A_i\bar y_i$
- $\langle EI_{z,y_0}\rangle=\sum E_i\,(I_{z,i}+A_i(\bar y_i-y_0)^2)$ ; $M_z=\langle EI\rangle/\rho$
- $\sigma_x=-\dfrac{E(y)M_z(x)}{\langle EI\rangle}(y-y_0)$ ; max de $\lvert M_z\rvert$ puis max de $E\lvert y-y_0\rvert$ (faces et 2 côtés des interfaces)
- Composite + axial (Complément) : $\sigma=E(y)[\varepsilon_N-\kappa(y-y_0)]$, $\varepsilon_N=N/\langle EA\rangle$, $y_0'=y_0+\dfrac{N\langle EI\rangle}{M\langle EA\rangle}$
- Triangle : $I=bh^3/36$, centroïde à $h/3$ de la base ; rectangle $bh^3/12$

> [!warning] Pièges
> - Oublier que $y_0$ de la flexion pure n'est **plus** l'axe neutre dès qu'il y a un effort axial.
> - Oublier le **signe** de $M_z$ dans $y_0'=y_0+F_xI/(M_zA)$ ($M_z<0$ à l'encastrement d'un porte-à-faux chargé vers le bas : $y_0'$ passe en dessous).
> - Prendre le centroïde géométrique au lieu du centroïde **pondéré par $E$**.
> - Mesurer les $\bar y_i$ depuis des origines différentes : une seule origine pour toutes les couches.
> - Steiner avec la distance au centroïde du **composite** : c'est $\bar y_i-y_0$ ($y_0$ pondéré), pas $\bar y_i-y_{centroïde}$.
> - Calculer $\sigma$ avec un seul $E$ : la contrainte se lit **avec le $E$ de la couche**.
> - Ne comparer que les faces extérieures : il faut aussi **les deux côtés de chaque interface**.
> - Prendre $\sigma$ continue (ou $\varepsilon$ discontinue) dans un schéma.
> - Cœur raide / peaux molles : le max est dans le cœur, à l'interface (2025).
> - Confondre le max de $\lvert M\rvert$ avec le max de $\lvert\sigma\rvert$ : multiplier par $E(y)(y-y_0)/\langle EI\rangle$ et comparer.
> - Résoudre seulement numériquement : zéro point à l'examen, donner l'expression analytique d'abord.
> - Unités : $\langle EI\rangle$ en N·m² (cm⁴ et GPa : $1\ \mathrm{GPa\,cm^4}=10\ \mathrm{N\,m^2}$).
> - Tension/compression : donner le signe avec la **justification** (position par rapport à $y_0$ et signe de $M_z$).

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 7.1 | Poutre à deux sections, moment $M_0$ (+ axial $F_0$) | $y_0$, $y_0'$, $\sigma_{max}$ par zone ; $\sigma_{max}=48M_0/h^3$ (cas I et III), $+4F_0/h^2$ (cas II) | normale |
| 7.2 | Sandwich B/A/B, moment pur | $y_0=2t$, $\langle EI\rangle=20Ewt^3$, $\rho=100t$, max aux interfaces (9 MPa) | ⭐ |
| 7.3 | Deux couches, $\kappa$ donnée | $y_0=5h/8$, $\sigma$ : $+50$, $-10$, $-30$, $-90$ MPa ; max $90$ MPa en compression | ⭐ |
| 7.4 | Plaque aggloméré + verre (question courte) | $\langle EI\rangle$ par différence de rectangles ; $\sigma_A=4.46$, $\sigma_B=18.4$ MPa | normale |

## Liens
- [[08_Forces_Internes_Poutres]]
- [[09_Flexion_Pure_Moment_Quadratique]]
- [[11_Fleche_Des_Poutres]]
- [[13_Poutres_Hyperstatiques]]
- [[05_Deformation_Axiale_Thermique_Energie]]
- [[_MICRO-200]]
