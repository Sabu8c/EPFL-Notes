---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-23
updated: 2026-12-23
lectures: [4]
source: ["Transformation et défaillance Semaine4 CdM I 2026 après cours.pdf", "Transformation et défaillance Semaine4 CdM I 2026.pdf", "Solutions CdM1 Série 4a.pdf", "Solutions CdM1 Série 4b.pdf", "Quiz CdM Parties 1_2.pdf", "Examen DBriand CdM I 2022 Solutions.pdf", "Examen DBriand CdM I 2023 Solutions.pdf", "Examen DBriand CdM I 2024 Solutions.pdf"]
tags: [transformation-des-contraintes, contraintes-principales, cercle-de-mohr, deformations, jauge, von-mises, facteur-de-securite]
---

# 06 — Transformation des contraintes, cercle de Mohr et défaillance

> [!info] Scope
> **Semaine 4** : propriétés des matériaux (courbe contrainte-déformation, limite d'élasticité, facteur de sécurité, concentration de contraintes), transformation des contraintes et déformations relatives dans le plan, contraintes principales, cisaillement maximal, cercle de Mohr, 3D, critères de défaillance (contrainte normale maximale, Von Mises).
> Pages PDF : intro p. 1-4, barre inclinée p. 5-8, transformation p. 9-32, exemple 4.0 p. 33-37, Mohr p. 38-48, 3D p. 49-50, défaillance p. 51-58, exemples 4.2-4.6 p. 59-77.
> **Séries** 4a et 4b. **Examens** : 2022 Q2, 2023 Q2, 2024 Q2 et Q3.
> **Prérequis** : [[02_Contraintes_Deformations_1D]], [[03_Deformations_3D_Loi_De_Hooke]], [[04_Contraintes_Planes_Reservoirs_Equilibre]].
> Les références « Partie I » (p. 5-20) renvoient au fichier **sans** « après cours » ; toutes les autres renvoient au fichier « après cours ».

## Intuition

> [!tip] 1. Le même point, des contraintes différentes
> L'état de contrainte en un point est **unique**, mais les nombres $\sigma_x,\sigma_y,\tau_{xy}$ dépendent de la face que tu regardes. Tourner le petit cube = changer de base. La physique ne change pas, les composantes oui (p. 9-11).

> [!tip] 2. Pourquoi s'en soucier
> Des contraintes nulles dans une direction peuvent être non nulles dans une autre, et **des contraintes plus élevées peuvent exister sur d'autres plans** (p. 10). Une barre en traction pure casse parfois en cisaillement à 45°.

> [!tip] 3. Deux orientations spéciales
> - **Axes principaux** : le cube ne subit que traction/compression, $\tau=0$. On y trouve $\sigma_{max}$ et $\sigma_{min}$.
> - **À 45° de là** : cisaillement maximal, et les deux contraintes normales valent la moyenne.

> [!tip] 4. Mohr : tout tient sur un cercle
> Chaque orientation du cube = un point $(\sigma,\tau)$ d'un même cercle. Tourner le cube de $\theta$ = tourner de $2\theta$ sur le cercle.

> [!tip] 5. Défaillance
> On résume l'état 3D en **un seul nombre** ($\sigma_{max}$ ou $\sigma_{VM}$) qu'on compare à la limite mesurée en traction simple.

> [!tip] 6. La courbe est la carte d'identité du matériau
> Raide = pente. Résistant = haut. Ductile = long. Tenace = grande aire sous la courbe.

> [!tip] 7. La force coule comme une rivière
> Partout où les lignes de force doivent se serrer (trou, encoche, boulon), la contrainte monte localement ; assez loin, l'écoulement redevient uniforme.

## Définitions & formules

### Partie I : courbe contrainte-déformation (S4, p. 5-9)

Plan de la partie (p. 5) : courbe, limite d'élasticité et facteur de sécurité, propriétés, concentration de contraintes. La p. 6 illustre des essais d'écrasement à la presse (boule et objets en verre, tête de club de golf, canette).

La courbe $\sigma$-$\varepsilon$ est obtenue **expérimentalement** (essai de traction). Trois familles de comportement (p. 7) :

| Comportement | Exemples | Allure de la courbe |
|---|---|---|
| Fragile (*brittle*) | verre, céramiques, béton en traction | presque droite puis rupture, très peu de déformation |
| Modérément ductile | alliage d'aluminium | partie linéaire, puis palier arrondi avant rupture |
| Non linéaire dès le départ | caoutchouc, polymères | courbe en S, raidissement à la fin |

```
 σ                 résistance ultime
 │               .--●--.
 │    yield    .'        ●  rupture
 │      ●-._.-'
 │     /
 │    /  ← pente = E (Hooke)
 │   /
 └──┴──────┴──────────────── ε
   élastique      plastique
```

| Point ou région (p. 8-9) | Définition |
|---|---|
| Région élastique | avant la limite d'élasticité ; la loi de Hooke ne décrit que sa partie **linéaire** |
| Limite d'élasticité, $\sigma_{yield}$ (*yield point*) | point où la non-linéarité apparaît |
| Région plastique | au-delà : un petit changement de contrainte donne une grande déformation |
| Résistance ultime (*ultimate tensile strength*) | contrainte **maximale** atteinte avant la rupture |
| Point de rupture (*fracture point*) | le matériau se rompt |

Le « point de défaillance » choisi **dépend de l'application** (p. 9).

> [!warning] Vocabulaire de la p. 9
> La diapo appelle « contrainte à la rupture » la contrainte **maximale** (*ultimate tensile strength*). Sur sa propre courbe, la contrainte au point de rupture est **plus basse** que ce maximum. Retenir : résistance ultime = maximum de la courbe.

> [!note] Complément (hors texte des diapos)
> La droite pointillée de la figure p. 8-9, parallèle à la partie linéaire et décalée sur l'axe $\varepsilon$, est la construction usuelle de la limite conventionnelle quand le *yield* n'est pas net.

### Partie I : résistance à la fracture, origine atomique (S4, p. 10)

Pour un matériau élastique fragile, la résistance idéale dépend de la force des **liaisons intermoléculaires**.

| | Résistance à la fracture |
|---|---|
| Théorie | $\approx10^{-1}E$ |
| Réalité | $10^{-2}E$ à $10^{-4}E$ |

L'écart vient des **défauts** (dislocations dans le cristal, micro-fissures, impuretés), qui concentrent les contraintes.

### Partie I : limite d'élasticité et facteur de sécurité (S4, p. 11-12)

En service, les charges diffèrent de celles du laboratoire, et matériaux et géométries différents demandent des critères différents. Le facteur de sécurité (*safety factor*) compare la limite d'élasticité (propriété du **matériau**) à la contrainte maximale ou équivalente dans la **pièce**.

**Dans ce cours** : régime linéaire seulement, donc défaillance = dépassement du *yield*. En projet (Conception de mécanismes II), il faudra tenir compte du domaine plastique des matériaux ductiles.

| Critère | Facteur de sécurité |
|---|---|
| Contrainte maximale | $FS=\sigma_{yield}/\sigma_{max}$ |
| Von Mises | $FS_{VM}=\sigma_{yield}/\sigma_{VM}$ |

Design robuste : $FS>2$ (p. 12). Contrainte admissible correspondante : $\sigma_{adm}=\sigma_{yield}/FS$. Détail des critères plus bas.

### Partie I : propriétés des matériaux (S4, p. 13-14)

| Propriété | Définition du cours | Sur la courbe |
|---|---|---|
| Rigidité (*stiffness*) | grande contrainte sans grande déformation | pente initiale raide, liée à $E$ |
| Élasticité | retrouve ses dimensions après retrait de la charge | région élastique |
| Fragilité (*brittleness*) | pas de déformation plastique avant une défaillance abrupte ; contraintes plus élevées possibles mais peu de déformation, comparé aux ductiles | rupture près du *yield* |
| Ductilité (*ductility*) | quantité de déformation **plastique** en **traction** avant rupture ; beaucoup de déformation, moins de contrainte que les fragiles | longue région plastique |
| Malléabilité (*malleability*) | quantité de déformation **plastique** en **compression** avant rupture | même idée, en compression |
| Résistance (*strength*) | contrainte maximale supportée avant défaillance ; dépend du matériau et de la situation | hauteur du *yield* ou de la rupture |
| Ténacité (*toughness*) | énergie requise pour fissurer ; permet d'encaisser des impacts, une partie de l'énergie étant **absorbée** | |
| Résilience (*resilience*) | encaisser un impact **sans dépasser la limite élastique** ; énergie emmagasinée puis **récupérée** | |

> [!note] Complément (hors diapos) : lecture en énergie
> L'aire sous la courbe est une énergie par unité de volume. Ténacité : aire jusqu'à la rupture. Résilience : aire jusqu'au *yield*, $\sigma_{yield}^2/(2E)$ si le comportement est linéaire (voir [[05_Deformation_Axiale_Thermique_Energie]]).

### Partie I : concentration de contraintes et Saint-Venant (S4, p. 15-16)

$\sigma=N/A$ suppose une contrainte uniforme : c'est vrai partout dans une barre **sauf près des extrémités**. Là, la distribution dépend de la façon dont $F$ est transmise. Charge répartie uniformément sur les bouts : même distribution qu'ailleurs. Cas réel (rivet, boulon) : concentrations localisées.

**Principe de Saint-Venant** : la manière dont la force est appliquée ne joue un rôle que **près du point d'application**. $\sigma=N/A$ est précise dans une barre prismatique à une distance des extrémités d'au moins la **largeur** $b$ de la barre.

```
F→ o════|═══════════════|════o ←F   (charges en réalité vers l'extérieur)
     ← b →  région valide  ← b →
```

Charge ponctuelle, pic de contrainte selon la distance au point d'application (figure p. 16, $\sigma_{av}=N/A$) :

| Distance | $\sigma_{max}/\sigma_{av}$ |
|---|---|
| $b/4$ | 2.75 |
| $b/2$ | 1.387 |
| $b$ | 1.027 (quasi uniforme) |

### Partie I : analogie avec un fluide et facteur K (S4, p. 17-19)

Les lignes de force internes se comportent comme les lignes de courant d'une rivière (p. 17) : pierre dans l'eau = barre avec un **trou** ; eau entre deux pierres = barre à **deux encoches**.

| Écoulement | Contrainte (p. 18) |
|---|---|
| accélère, lignes serrées | concentration positive : hausse locale (rouge) |
| ralentit | concentration négative : baisse locale (bleu) |

Les figures montrent aussi deux trous proches et un épaulement avec congé : le rouge est au bord des trous, au fond des encoches et au raccord.

Par Saint-Venant, le rapport entre contrainte maximale et nominale dépend de la **géométrie** (p. 19) :

$$\sigma_{max}=K\,\sigma_{nom}=K\frac{N}{A}$$

$K$ (facteur de concentration de contrainte, sans unité) se détermine expérimentalement ou numériquement et se lit dans des abaques et tableaux.

> [!note] Statut à l'examen
> La p. 19 précise : « pour information en tant qu'ingénieur (et donc **pas à l'examen**) ».

### Partie I : constriction et faciès de rupture (S4, p. 20)

La **constriction** (striction, *necking*) précède la rupture des matériaux **ductiles** : effet de Poisson combiné à la concentration de contraintes.

| Éprouvette après essai de traction uniaxiale | Aspect |
|---|---|
| (a) ductile | constriction visible |
| (b) ductile rompu | rupture dans la zone amincie |
| (c) fragile rompu (verre, pierre, fonte) | cassure nette, sans amincissement |

La diapo écrit « acier fonte » : l'exemple fragile est la **fonte** (l'acier de construction courant est ductile).

### Barre en traction : section inclinée (S4, p. 5-6)

On coupe la barre par un plan dont la **normale fait un angle $\theta$ avec l'axe** de la barre. La force $F$ se décompose en $N=F\cos\theta$ (normale au plan) et $V=F\sin\theta$ (dans le plan). La section inclinée est plus grande : $A/\cos\theta$.

```
        normale au plan
F ◄──┤====\==========├──► F      N = F cosθ
           \  θ                  V = F sinθ
            \                    aire = A / cosθ
```

$$\sigma_\theta=\frac{F}{A}\cos^2\theta \qquad \tau_\theta=-\frac{F}{A}\cos\theta\sin\theta$$

| | Valeur max | Où |
|---|---|---|
| Normale | $\sigma_{max}=F/A$ | $\theta=0$ (section droite) |
| Cisaillement | $\lvert\tau_{max}\rvert=\dfrac{F}{2A}=\dfrac{\sigma_{max}}{2}$ | $\theta=45^\circ$ |

Hypothèses : charge centrée, contrainte uniforme sur la section (loin des points d'application), régime linéaire élastique.

### Tenseur et conventions (S4, p. 11-13)

$$\tilde\sigma=\begin{pmatrix}\sigma_x&\tau_{xy}&\tau_{xz}\\ \tau_{xy}&\sigma_y&\tau_{yz}\\ \tau_{xz}&\tau_{yz}&\sigma_z\end{pmatrix}$$

- Symétrique ($\tau_{xy}=\tau_{yx}$). Unité : Pa (en pratique MPa).
- $\sigma>0$ : traction ; $\sigma<0$ : compression.
- $\tau_{xy}>0$ : sur la face $+x$ (droite), la flèche pointe vers $+y$ (haut) ; sur la face $+y$ (dessus), vers $+x$ (droite).
- **$\theta>0$ dans le sens antihoraire**, de $x$ vers $x'$.
- **Contrainte plane** : $\sigma_z=\tau_{xz}=\tau_{yz}=0$.

```
              ↑ σy
          ────┼───→ τxy
        ↓   ┌───┐   ↑ τxy
   σx ←─────│   │─────→ σx
            └───┘
          ←───┼────
              ↓ σy           (tout positif sur ce dessin)
```

### Transformation dans le plan : les deux démonstrations (S4, p. 14-18)

**Méthode 1, équilibre d'un prisme** (p. 14-16). On coupe un coin : face inclinée d'aire $\Delta A$, face verticale $\Delta A\cos\theta$, face horizontale $\Delta A\sin\theta$. On écrit $\sum F_{x'}=0$ et $\sum F_{y'}=0$ (contrainte × aire = force), puis on simplifie par $\Delta A$ :

$$\sigma_{x'}=\sigma_x\cos^2\theta+\sigma_y\sin^2\theta+2\tau_{xy}\sin\theta\cos\theta$$
$$\sigma_{y'}=\sigma_y\cos^2\theta+\sigma_x\sin^2\theta-2\tau_{xy}\sin\theta\cos\theta$$
$$\tau_{x'y'}=(\sigma_y-\sigma_x)\sin\theta\cos\theta+\tau_{xy}(\cos^2\theta-\sin^2\theta)$$

**Méthode 2, matrice de rotation** (p. 17) : $\tilde\sigma'=R\,\tilde\sigma\,R^{-1}$ avec

$$R=\begin{pmatrix}\cos\theta&\sin\theta&0\\-\sin\theta&\cos\theta&0\\0&0&1\end{pmatrix},\qquad R^{-1}=R(-\theta)=R^{T}$$

### Équations finales en $2\theta$ (S4, p. 18-19) — à connaître par cœur

Avec $\cos^2\theta=\frac{1+\cos2\theta}{2}$ et $\sin^2\theta=\frac{1-\cos2\theta}{2}$ :

$$\boxed{\sigma_{x'}=\frac{\sigma_x+\sigma_y}{2}+\frac{\sigma_x-\sigma_y}{2}\cos2\theta+\tau_{xy}\sin2\theta}$$
$$\boxed{\sigma_{y'}=\frac{\sigma_x+\sigma_y}{2}-\frac{\sigma_x-\sigma_y}{2}\cos2\theta-\tau_{xy}\sin2\theta}$$
$$\boxed{\tau_{x'y'}=-\frac{\sigma_x-\sigma_y}{2}\sin2\theta+\tau_{xy}\cos2\theta}$$

- **Invariant** : $\sigma_{x'}+\sigma_{y'}=\sigma_x+\sigma_y$ (ton meilleur contrôle).
- $\sigma_{y'}$ = $\sigma_{x'}$ évalué en $\theta+90^\circ$.

### Contraintes principales et cisaillement maximal (S4, p. 20-21, 31-32)

$$\sigma_{ave}=\frac{\sigma_x+\sigma_y}{2},\qquad R=\sqrt{\left(\frac{\sigma_x-\sigma_y}{2}\right)^2+\tau_{xy}^2}$$
$$\boxed{\sigma_{max,min}=\sigma_{ave}\pm R}\qquad\boxed{\tau_{max,min}=\pm R=\pm\frac{\sigma_1-\sigma_2}{2}}$$
$$\boxed{\tan2\theta_p=\frac{2\tau_{xy}}{\sigma_x-\sigma_y}}\qquad\theta_s=\theta_p\pm45^\circ$$

| Orientation | Normales | Cisaillement |
|---|---|---|
| $\theta_p$ (axes principaux) | $\sigma_1,\sigma_2$ extrémales | $0$ |
| $\theta_p\pm45^\circ$ | les deux égales à $\sigma_{ave}$ | $\pm R$ |

- Si $\tau_{xy}=0$, les axes $x,y$ sont **déjà** principaux.
- La valeur absolue du cisaillement max est la même sur les deux faces : le matériau se moque du sens du cisaillement (p. 21).

> [!warning] Quel axe correspond à $\sigma_1$ ?
> $\arctan$ donne **une** direction principale, pas forcément celle de $\sigma_1$. Injecte $\theta_p$ dans $\sigma_{x'}$ pour savoir. Règle : $\theta_p$ (entre $-45^\circ$ et $45^\circ$) pointe vers $\sigma_1$ si $\sigma_x>\sigma_y$, vers $\sigma_2$ si $\sigma_x<\sigma_y$ (ajouter alors $90^\circ$). Si $\sigma_x=\sigma_y$ et $\tau_{xy}\ne0$, les axes principaux sont à $\pm45^\circ$.

### Méthode des valeurs propres (S4, p. 24-25, 49)

Le tenseur est symétrique, donc diagonalisable. Contraintes principales = **valeurs propres**, axes principaux = **vecteurs propres** (orthogonaux).

$$\det(\tilde\sigma-\lambda I)=0\;\Rightarrow\;\lambda^2-(\sigma_x+\sigma_y)\lambda+(\sigma_x\sigma_y-\tau_{xy}^2)=0$$
$$\tilde\sigma\begin{pmatrix}a\\b\end{pmatrix}=\lambda\begin{pmatrix}a\\b\end{pmatrix},\qquad\theta_p=\arctan(b/a)$$

Avantage : chaque angle est associé sans ambiguïté à sa contrainte. Marche aussi en 3D.

### Déformations relatives dans le plan (S4, p. 30-31)

Même rotation, $\tilde\varepsilon'=R\tilde\varepsilon R^{-1}$, à une condition **IMPORTANTE** :

$$\tilde\varepsilon=\begin{pmatrix}\varepsilon_x&\varepsilon_{xy}\\\varepsilon_{xy}&\varepsilon_y\end{pmatrix}\quad\text{avec}\quad\boxed{\varepsilon_{xy}=\gamma_{xy}/2}$$

$$\varepsilon_{x'}=\frac{\varepsilon_x+\varepsilon_y}{2}+\frac{\varepsilon_x-\varepsilon_y}{2}\cos2\theta+\frac{\gamma_{xy}}{2}\sin2\theta$$
$$\varepsilon_{y'}=\frac{\varepsilon_x+\varepsilon_y}{2}-\frac{\varepsilon_x-\varepsilon_y}{2}\cos2\theta-\frac{\gamma_{xy}}{2}\sin2\theta$$
$$\frac{\gamma_{x'y'}}{2}=-\frac{\varepsilon_x-\varepsilon_y}{2}\sin2\theta+\frac{\gamma_{xy}}{2}\cos2\theta$$

$$\varepsilon_{max,min}=\frac{\varepsilon_x+\varepsilon_y}{2}\pm\sqrt{\left(\frac{\varepsilon_x-\varepsilon_y}{2}\right)^2+\left(\frac{\gamma_{xy}}{2}\right)^2}\qquad\gamma_{max}=\pm\sqrt{(\varepsilon_x-\varepsilon_y)^2+\gamma_{xy}^2}$$

Lien avec les contraintes (matériau isotrope linéaire, contrainte plane, voir [[03_Deformations_3D_Loi_De_Hooke]]) :
$\varepsilon_x=\frac{\sigma_x-\nu\sigma_y}{E}$, $\varepsilon_y=\frac{\sigma_y-\nu\sigma_x}{E}$, $\varepsilon_z=-\frac{\nu(\sigma_x+\sigma_y)}{E}$, $\gamma_{xy}=\tau_{xy}/G$, $G=\frac{E}{2(1+\nu)}$. Les axes principaux des contraintes et des déformations coïncident.

**Jauge de déformation** : collée à l'angle $\theta$, elle mesure seulement $\varepsilon_{x'}$, avec facteur de jauge $GF=\dfrac{\Delta R/R}{\varepsilon_{x'}}$.

### Cercle de Mohr (S4, p. 38-42, 46)

| | Cercle de Mohr des contraintes |
|---|---|
| Centre | $(\sigma_{ave},0)$ |
| Rayon | $R=\sqrt{\left(\frac{\sigma_x-\sigma_y}{2}\right)^2+\tau_{xy}^2}=\tau_{max}$ |
| Normales extrêmes | $\sigma_{ave}\pm R$ |

```
   τ<0 en haut (rotation horaire)
             │        .-""-.  τ_min = -R
             │      /   B     \          B = (σy, -τxy)
   ──────────┼─────●─────C─────●──────→ σ
             │    σ2\        A/σ1        A = (σx, +τxy)
             │       '-....-'  τ_max = +R
             ▼ τ>0 VERS LE BAS
```

**Convention du cours** : axe $\tau$ positif **vers le bas** ; un cisaillement qui fait tourner l'élément en sens antihoraire est positif. Avec cela, une rotation antihoraire de $\theta$ du cube = rotation **antihoraire de $2\theta$** sur le cercle.

On peut reconstruire tout l'état si l'on connaît **deux** informations parmi : $\sigma_{max}$, $\sigma_{min}$, $\tau_{max}$, $\sigma_{ave}$, $(\sigma,\tau)$ sur un plan, $(\sigma,\tau)$ sur un second plan (p. 40).

**Cas particuliers** (p. 41) :

| État | Centre | Rayon | Remarque |
|---|---|---|---|
| Traction uniaxiale $\sigma$ | $\sigma/2$ | $\sigma/2$ | cercle tangent à l'axe $\tau$ |
| Biaxial (membrane) $\sigma_x,\sigma_y$ | $\sigma_{ave}$ | $\lvert\sigma_x-\sigma_y\rvert/2$ | |
| Biaxial égal $\sigma_x=\sigma_y$ | $\sigma$ | $0$ | point : aucun cisaillement dans le plan |
| Cisaillement pur $\tau$ (torsion) | $0$ | $\lvert\tau\rvert$ | $\sigma_{1,2}=\pm\tau$ à $45^\circ$ |

La p. 42 est une animation (Wikipedia) : les deux points d'un même diamètre parcourent le cercle quand l'élément tourne ($\sigma_m=15$, $\sigma_n=-10$, $\tau=10$ N/mm²).

### 3D : axes principaux et cisaillement maximal (S4, p. 49-50)

On peut toujours diagonaliser : $\tilde\sigma'=\mathrm{diag}(\sigma_1,\sigma_2,\sigma_3)$, avec $\sigma_1\ge\sigma_2\ge\sigma_3$. Dans ces axes, **aucun cisaillement**.

$$\tau_{max,1}=\frac{\lvert\sigma_2-\sigma_3\rvert}{2},\quad\tau_{max,2}=\frac{\lvert\sigma_1-\sigma_3\rvert}{2},\quad\tau_{max,3}=\frac{\lvert\sigma_1-\sigma_2\rvert}{2}$$

Le maximum absolu est $(\sigma_1-\sigma_3)/2$ (trois cercles de Mohr, le plus grand compte).

> [!warning] À retenir (p. 50)
> Une contrainte principale **nulle compte**. En contrainte plane, si $\sigma_1,\sigma_2$ sont de même signe, le vrai $\tau_{max}$ est $\lvert\sigma\rvert_{max}/2$, plus grand que le $R$ du plan.

### Défaillance, ductile et fragile (S4, p. 52-53)

**Défaillance** : tout changement dans un composant qui l'empêche de remplir sa fonction.

| Ductile | Fragile |
|---|---|
| grande déformation plastique entre limite élastique (*yield*) et fracture | *yield* ≈ fracture |
| défaillance = *yield* (ou seuil défini en plastique) | défaillance = fracture (ou seuil de déformation en linéaire) |

Courbe contrainte-déformation : pente linéaire $=E$, **limite d'élasticité** (*yield strength*, apparition de la non-linéarité), écrouissage (*strain hardening*), résistance ultime (*ultimate strength*), striction (*necking*), fracture.

$$\boxed{FS=\frac{\sigma_{yield}}{\sigma_{max}}}\qquad\text{design robuste : }FS\ge2$$

### Critère de la contrainte normale maximale (S4, p. 54, 58)

$$\max(\lvert\sigma_1\rvert,\lvert\sigma_2\rvert,\lvert\sigma_3\rvert)=\sigma_U\qquad(\text{dans ce cours }\sigma_U=\sigma_{yield})$$

- Zone sûre en 2D : le **carré** $\lvert\sigma_1\rvert,\lvert\sigma_2\rvert\le\sigma_U$.
- Limite identique en traction et en compression. Avec $\sigma_{yield}=100$ MPa : défaillance si $\sigma>100$ ou $\sigma<-100$ MPa.
- Classement : en 2D $\sigma_1\ge\sigma_2$ (ex. $-10$ est plus grand que $-150$) ; en 3D $\sigma_1\ge\sigma_2\ge\sigma_3$. Pour $FS$, prends la plus grande **valeur absolue**.
- Variante cisaillement (p. 8, série 4b) : $FS=\tau_{yield}/\tau_{max}$.

### Von Mises (S4, p. 55-57)

Critère pour matériaux **ductiles**, dérivé de l'énergie de déformation.

$$\boxed{\sigma_{VM}=\frac{1}{\sqrt2}\sqrt{(\sigma_1-\sigma_2)^2+(\sigma_2-\sigma_3)^2+(\sigma_1-\sigma_3)^2}}\qquad FS_{VM}=\frac{\sigma_{yield}}{\sigma_{VM}}$$

En contrainte plane ($\sigma_3=0$) :
$$\sigma_{VM}=\sqrt{\sigma_1^2-\sigma_1\sigma_2+\sigma_2^2}=\sqrt{\sigma_x^2-\sigma_x\sigma_y+\sigma_y^2+3\tau_{xy}^2}=\sqrt{\sigma_{ave}^2+3R^2}$$

- Zone sûre 2D : une **ellipse** inclinée à 45° passant par $\pm\sigma_Y$ sur les axes. (L'hexagone gris de la p. 56 est un autre critère, non étudié.)
- Structures complexes : calculer $\sigma_{VM}$ à tous les points critiques, surtout aux concentrations de contraintes ; les logiciels FEM le donnent directement.

```
 σ2                        carré   : contrainte normale max
  │   ┌──────┐             ellipse : Von Mises
  │  (│      │)            même signe      : ellipse déborde du carré
──┼──(│──────│)── σ1       signes opposés  : ellipse rentre dans le carré
  │  (└──────┘)
```

## Méthodes

> [!abstract] 1. Contraintes sur un plan donné (joint collé, fil du bois)
> 1. Écrire $\sigma_x,\sigma_y,\tau_{xy}$ **avec les signes**.
> 2. $x'$ = **normale** au plan étudié ; mesurer $\theta$ de $x$ vers $x'$, antihoraire positif.
> 3. Normale au plan : $\sigma_{x'}$ ; cisaillement parallèle au plan : $\tau_{x'y'}$.
> 4. Contrôle : $\sigma_{x'}+\sigma_{y'}=\sigma_x+\sigma_y$.

> [!abstract] 2. Principales, $\tau_{max}$ et angles
> 1. $\sigma_{ave}$, puis $R$.
> 2. $\sigma_{1,2}=\sigma_{ave}\pm R$ ; $\tau_{max}=R$.
> 3. $\theta_p$ par $\tan2\theta_p$ ; vérifier à quel $\sigma$ il correspond.
> 4. $\theta_s=\theta_p\pm45^\circ$, avec $\sigma=\sigma_{ave}$ sur ces faces.
> 5. Dessiner le cube tourné avec ses flèches.
> 6. Si la question porte sur la 3D : ajouter $\sigma_3=0$ et prendre $(\sigma_{max}-\sigma_{min})/2$.

> [!abstract] 3. Cercle de Mohr
> 1. Axes : $\sigma$ horizontal, $\tau$ positif vers le bas.
> 2. Placer $A(\sigma_x,\tau_{xy})$ et $B(\sigma_y,-\tau_{xy})$.
> 3. La droite $AB$ coupe l'axe $\sigma$ au centre $\sigma_{ave}$ ; tracer le cercle.
> 4. Lire $\sigma_{1,2}$, $R$ ; l'angle de $CA$ à l'axe $\sigma$ est $2\theta_p$.
> 5. Plan à $\theta$ : tourner $CA$ de $2\theta$ dans le même sens.

> [!abstract] 4. État inconnu à partir d'infos partielles (examen 2024 Q2)
> Utiliser les deux invariants :
> $$\sigma_x+\sigma_y=\sigma_1+\sigma_2,\qquad\left(\tfrac{\sigma_x-\sigma_y}{2}\right)^2+\tau_{xy}^2=\left(\tfrac{\sigma_1-\sigma_2}{2}\right)^2$$
> Choisir le signe de $\tau_{xy}$ cohérent avec le dessin de $\theta_p$.

> [!abstract] 5. Jauge de déformation (examen 2022 Q2, série 4b.3)
> 1. $\theta$ = angle de la jauge depuis $x$ ; $\varepsilon_{x'}=(\Delta R/R)/GF$.
> 2. Exprimer $\varepsilon_x,\varepsilon_y$ par Hooke à partir des charges ; $\gamma_{xy}=\tau_{xy}/G$.
> 3. Injecter dans $\varepsilon_{x'}$ et isoler l'inconnue ($\sigma_y$, $\gamma_{xy}$, couple $T$, ...).
> 4. Sens inverse ($x'y'\to xy$) : mêmes formules avec $-\theta$.

> [!abstract] 6. Charge maximale ou facteur de sécurité
> 1. Diagramme de corps libre, efforts internes **par segment** ($N$, $T$), voir [[01_Statique_Diagrammes_Des_Forces]].
> 2. $\sigma_x=N/A$ ; $\tau_{xy}=Tr/I_p$ en surface, $I_p=\pi r^4/2$ (voir [[07_Torsion]]).
> 3. Choisir le critère demandé : $\sigma_{max}$, $\tau_{max}$ ou $\sigma_{VM}$.
> 4. Poser critère $=\sigma_{yield}/FS$ (ou $\tau_{yield}/FS$) et isoler **analytiquement** l'inconnue.
> 5. S'il y a deux limites (normale et cisaillement), calculer les deux charges et garder la **plus petite**.

> [!abstract] 7. 3D
> 1. $\det(\tilde\sigma-\lambda I)=0$. Si une ligne/colonne n'a qu'un terme diagonal, cette contrainte est déjà principale et le déterminant se factorise.
> 2. Vecteurs propres ; le troisième $=\vec v_1\times\vec v_2$.
> 3. Trier $\sigma_1\ge\sigma_2\ge\sigma_3$, puis $\tau_{max}=(\sigma_1-\sigma_3)/2$, $\sigma_{VM}$, $FS_{VM}$.

> [!abstract] 8. Matériau et validité de $N/A$ (Partie I, p. 11-16)
> 1. Ductile ou fragile ? Identifier la limite pertinente (dans ce cours : $\sigma_{yield}$).
> 2. Le point étudié est-il à plus d'une largeur $b$ des points d'application ? Sinon $N/A$ sous-estime le pic.
> 3. Trou, encoche, épaulement : contrainte locale $K\,N/A$ (information, pas à l'examen).
> 4. $FS=\sigma_{yield}/\sigma_{max}$, à comparer à 2.

> [!note] À l'examen
> Les examens 2022-2024 sont des problèmes ouverts : expression analytique puis valeur numérique. « Résoudre des systèmes uniquement numériquement ne rapporte aucun point. »

## Exemples

> [!example] Barre circulaire, deux limites (p. 7-8)
> $D=0.02$ m, $\sigma_{yield}=10$ MPa, $\tau_{yield}=1$ MPa, $FS=2$. $F_{max}$ ?
> $A=\pi r^2=\pi\cdot10^{-4}$ m².
> Normale : $F=A\,\sigma_{yield}/FS=1571$ N.
> Cisaillement : $\tau_{max}=F/2A$ à 45°, donc $F=2A\,\tau_{yield}/FS=314$ N.
> **Réponse : 0.314 kN** (le cisaillement domine).

> [!example] Exemple 4.0 (p. 33-37)
> $\sigma_x=20$, $\sigma_y=10$, $\tau_{xy}=12$ MPa.
> **a)** $(20-\lambda)(10-\lambda)-144=0\Rightarrow\lambda^2-30\lambda+56=0\Rightarrow\sigma_1=28$, $\sigma_2=2$ MPa.
> Vecteur propre de 28 : $8a=12b$, donc $(3,2)$ ; $\theta_p=\arctan(2/3)=33.7^\circ$. Celui de 2 : $(-2,3)$.
> **b)** $\tau_{max}=(28-2)/2=13$ MPa ; $\sigma=15$ MPa sur ces faces. $\theta_s=-11.3^\circ$ ($\tau=+13$) ou $78.7^\circ$ ($\tau=-13$).
> **c)** $\theta=45^\circ$ ($\cos2\theta=0$, $\sin2\theta=1$) : $\sigma_{x'}=15+12=27$, $\sigma_{y'}=3$, $\tau_{x'y'}=-5$ MPa. Contrôle : $27+3=30$.

> [!example] Exemples 4.1 et 4.2 (p. 43-45 et 59-65)
> $\sigma_x=50$, $\sigma_y=-10$, $\tau_{xy}=40$ MPa (même état pour les deux).
> $\sigma_{ave}=20$, $R=\sqrt{30^2+40^2}=50$ : $\sigma_1=70$, $\sigma_2=-30$ MPa, $\tau_{max}=50$ MPa avec $\sigma=20$ MPa.
> Vecteur propre de 70 : $-20a+40b=0$, donc $(2,1)$, $\theta_p=26.57^\circ$ ; $\theta_s=71.6^\circ$ et $-18.4^\circ$.
> Mohr : $A=(50,40)$ sous l'axe, $B=(-10,-40)$ au-dessus, centre $(20,0)$, $2\theta_p=53.1^\circ$.
> **En 3D** (p. 65) : le polynôme a une racine nulle : $\sigma_1=70$, $\sigma_2=0$, $\sigma_3=-30$, $\tau_{max}=50$ MPa (inchangé car signes opposés).

> [!example] Exemple 4.3 (p. 66) : la 3D change tout
> $\sigma_x=\sigma_y=30$, $\tau_{xy}=-20$ MPa. 2D : $\sigma_1=50$, $\sigma_2=10$, $\tau_{max}=20$ MPa ($\sigma_1$ à $-45^\circ$).
> 3D avec $\sigma_3=0$ : $\tau_{1,2}=20$, $\tau_{2,3}=5$, $\tau_{1,3}=25$. **$\tau_{max}=25$ MPa > 20 MPa**.

> [!example] Exemple 4.4 (p. 67-70)
> $\sigma_x=-25$, $\sigma_y=60$ MPa, $\tau_{xy}=0$ ; élément incliné selon une pente 1/2 ($\tan\theta=1/2$, $\theta=26.6^\circ$).
> **a)** $\tau=0$ donc déjà principal : $\sigma_1=60$ (axe $y$), $\sigma_2=-25$ (axe $x$).
> **b)** $\tau_{max}=85/2=42.5$ MPa à 45°, avec $\sigma=17.5$ MPa.
> **c)** $\cos^2\theta=4/5$, $\sin^2\theta=1/5$, $\sin\theta\cos\theta=2/5$ :
> $\sigma_{x'}=-25\cdot\tfrac45+60\cdot\tfrac15=-8$ MPa
> $\sigma_{y'}=60\cdot\tfrac45-25\cdot\tfrac15=43$ MPa
> $\tau_{x'y'}=(60+25)\cdot\tfrac25=34$ MPa

> [!warning] Erreurs sur les diapos de l'exemple 4.4
> p. 70 annonce $32$, $53$ et $14$ MPa : **faux**. Les bonnes valeurs sont $-8$, $43$, $34$ MPa (contrôle : $-8+43=35=\sigma_x+\sigma_y$, alors que $32+53=85$).
> p. 69 écrit $\tau_{x'y'}=+\frac{\sigma_x-\sigma_y}{2}\sin2\theta+\dots$ : il manque le signe $-$.

> [!example] Exemple 4.5 (p. 71-73) : 3D et Von Mises
> $\sigma_x=20$, $\sigma_y=-40$, $\sigma_z=100$, $\tau_{xy}=-40$ MPa.
> $(100-\lambda)\left[(20-\lambda)(-40-\lambda)-1600\right]=0$, soit $\lambda^2+20\lambda-2400=0$ pour le bloc.
> $\sigma_1=100$, $\sigma_2=40$, $\sigma_3=-60$ MPa.
> Axes : $z$ pour 100 ; $(2,-1,0)$ pour 40 ($-26.6^\circ$) ; $(1,2,0)$ pour $-60$ ($63.4^\circ$).
> $\sigma_{VM}=\frac{1}{\sqrt2}\sqrt{60^2+160^2+100^2}=140$ MPa. ($\tau_{max}=80$ MPa.)

> [!example] Exemple 4.6 (p. 74-77), valeurs corrigées
> $\sigma_x=\sigma_y=-25$, $\tau_{xy}=30$ MPa, $\sigma_{yield}=120$ MPa.
> $\sigma_{1,2}=-25\pm30$ : $\sigma_1=5$, $\sigma_2=-55$ MPa.
> $\sigma_{VM}=\sqrt{5^2-5\cdot(-55)+55^2}=\sqrt{3325}=57.7$ MPa.
> $FS=120/55=2.18$ ; $FS_{VM}=120/57.7=2.08$.

> [!warning] Erreurs sur les diapos de l'exemple 4.6
> - L'énoncé change d'une page à l'autre : $\tau=20$ et $\sigma_{yield}=100$ (p. 74), $\tau=30$ et 100 (p. 75), $\tau=30$ et 120 (p. 76), $\sigma_x=\sigma_y=+25$, $\tau=20$ et 120 (p. 77). Les calculs utilisent $-25$, $30$, $120$.
> - p. 76 : $\sigma_{VM}=52.7$ MPa est faux, c'est **57.7 MPa**.
> - p. 77 : $120/55=2.18$ (pas 2.22) et $FS_{VM}=2.08$ (pas 2.27). Von Mises est donc ici le critère le plus sévère.

> [!example] Examen 2024 Q3 : traction + torsion, contrainte normale max
> Barre pleine $R=1$ cm, encastrée en A ; force axiale $F$ en B (mi-longueur), couple $T=50$ N·m en C ; $\sigma_{yield}=250/\pi$ MPa ; $FS=2$.
> Efforts : AB a $N=F$ et $T$ ; BC a seulement $T$. Donc AB est critique.
> $\sigma_x=\dfrac{F}{\pi R^2}$, $\sigma_y=0$, $\tau=\dfrac{TR}{I_p}=\dfrac{2T}{\pi R^3}=31.83$ MPa.
> $\tau_{max,AB}=\sqrt{(F/2A)^2+\tau^2}$ ; $\tau_{max,BC}=\tau$.
> Critère : $\sigma_a=\dfrac{\sigma_{yield}}{FS}=\dfrac{\sigma_x}{2}+\sqrt{\left(\dfrac{\sigma_x}{2}\right)^2+\tau^2}$. En isolant la racine puis en élevant au carré :
> $$\sigma_x=\sigma_a-\frac{\tau^2}{\sigma_a}\quad\Rightarrow\quad F=\pi R^2\left(\sigma_a-\frac{\tau^2}{\sigma_a}\right)$$
> $\sigma_a=39.79$ MPa, $\sigma_x=14.32$ MPa, **$F=4500$ N**.

> [!example] Examen 2023 Q2 : déformations puis angle de défaillance
> **Partie 1.** À $\theta=60^\circ$ : $\varepsilon_{x'}=0.001$, $\varepsilon_{y'}=0.003$, $\gamma_{x'y'}=0$. On revient à $xy$ avec $-60^\circ$ :
> $\varepsilon_x=0.002+(-0.001)\cos(-120^\circ)=0.0025$, $\varepsilon_y=0.0015$, $\gamma_{xy}=-(\varepsilon_{x'}-\varepsilon_{y'})\sin(-120^\circ)=-0.00173$.
> $x'y'$ est principal ($\gamma=0$) : $\tau_{max}$ à $60\pm45=15^\circ$ et $105^\circ$.
> **Partie 2.** $\sigma_x=10$, $\sigma_y=24$, $\tau_{xy}=8$ MPa, $\tau_{yield}=20$ MPa, $SF=2$.
> $\sigma_{1,2}=17\pm\sqrt{113}=27.63$ et $6.37$ MPa. $\theta_p=\tfrac12\arctan\frac{16}{-14}=-24.41^\circ$ (c'est la direction de $\sigma_2$ !).
> Depuis les axes principaux : $\lvert\tau_{x'y'}\rvert=R\lvert\sin2\alpha\rvert=\tau_{yield}/SF$, donc $\alpha=\tfrac12\arcsin\dfrac{\tau_{yield}/SF}{R}=35.09^\circ$.
> $\theta=\theta_p+\alpha=$ **$10.68^\circ$** : premier angle, en tournant depuis $0$, où la défaillance commence. Sur un tour : 8 solutions de $\lvert\tau\rvert=10$ MPa ($10.68^\circ$, $30.50^\circ$, puis tous les $90^\circ$).

> [!warning] Solution 2023
> Elle écrit $\alpha=\tfrac12\arcsin\frac{\tau_{yield}}{\sigma_1-\sigma_2}$. Le résultat n'est juste que parce que $SF=2$. Formule générale : $\arcsin\frac{\tau_{yield}/SF}{(\sigma_1-\sigma_2)/2}$.

> [!example] Examen 2022 Q2 : jauge sur un arbre (traction + couple)
> Rayon $c=5$ cm, $F=20$ kN, $E=20$ GPa, $G=10$ GPa, $\nu=0.3$, jauge à $20^\circ$ de l'axe, $\varepsilon_{x'}=0.0004$. $T$ ?
> $\varepsilon_x=\dfrac{F}{\pi c^2E}=1.273\cdot10^{-4}$, $\varepsilon_y=-\nu\varepsilon_x=-3.82\cdot10^{-5}$.
> $$\gamma_{xy}=\frac{2}{\sin2\theta}\left(\varepsilon_{x'}-\frac{\varepsilon_x+\varepsilon_y}{2}-\frac{\varepsilon_x-\varepsilon_y}{2}\cos2\theta\right)=9.09\cdot10^{-4}$$
> $$T=\frac{G\gamma_{xy}I_p}{c},\quad I_p=\frac{\pi c^4}{2}=9.82\cdot10^{-6}\text{ m}^4\;\Rightarrow\;T\approx1785\text{ N·m}$$
> (Les données $E$, $G$, $\nu$ de l'énoncé ne vérifient pas $G=E/2(1+\nu)$ ; on utilise les valeurs données.)

> [!example] Série 4b.2 : joint collé
> Section $50\times80$ mm², joint à $25^\circ$ de l'horizontale, traction verticale $F$ ; $\sigma_{adm}=800$ kPa, $\tau_{adm}=600$ kPa. La normale au joint est à $\theta=25^\circ$ de la charge.
> $$F_\sigma=\frac{\sigma_{adm}A}{\cos^2\theta}=3.90\text{ kN},\qquad F_\tau=\frac{\tau_{adm}A}{\sin\theta\cos\theta}=6.27\text{ kN}$$
> **$F_{max}=3.90$ kN** (traction sur le joint).

> [!example] Série 4a.6 : cisaillement admissible avec Von Mises
> $\sigma_x=27$, $\sigma_y=-45$ MPa, $\sigma_{yield}=150$ MPa, $FS\ge2$.
> $\sigma_{VM}^2=\sigma_{ave}^2+3R^2\le(\sigma_{yield}/FS)^2$, donc
> $$\tau_{xy,max}=\sqrt{\frac13\left(\frac{\sigma_{yield}^2}{FS^2}-\sigma_{ave}^2\right)-\left(\frac{\sigma_x-\sigma_y}{2}\right)^2}=23.5\text{ MPa}$$

## Réflexes QCM

**Questions posées en cours**

| Question | Réponse | Pourquoi |
|---|---|---|
| p. 7 : $F_{max}$ de la barre, $FS=2$ (1.57 / 0.628 / 3.14 / 0.157 / 0.314 kN) | **E : 0.314 kN** | le cisaillement à 45° ($F/2A$) atteint sa limite avant la traction |
| p. 22 : $\sigma_x=40$, $\sigma_y=20$ MPa, $\tau_{max}$ dans le plan ? | **A : 10 MPa** | $(40-20)/2$ ; en 3D ce serait 20 MPa |
| p. 26 : $\sigma_x=\sigma_y=24$, $\tau_{xy}=-13$ MPa | **A : 37, 11, ±13 MPa** | $24\pm13$ ; $\sigma_x=\sigma_y$ donc ces faces sont déjà celles du $\tau_{max}$ |
| p. 28 : $\sigma_x=10$, $\sigma_y=30$, $\tau=0$ : axes du cisaillement max ? | **C : diagonales à ±45°** | $\tau=0$ donc $x,y$ principaux |
| p. 47 : cercle avec $\sigma_{min}=20$, $\sigma_{ave}=50$ MPa | **D : $\tau_{max}=30$, $\sigma_{max}=80$ MPa** | $R=50-20$ ; $\sigma_{max}=\sigma_{ave}+R$ (la p. 48 écrit par erreur $\sigma_{max}+R$) |

**Partie I** : aucune question posée en cours dans les p. 1-20. Auto-contrôle (questions de révision, pas du cours) :

| Question | Réponse |
|---|---|
| Rigide signifie-t-il résistant ? | Non : rigidité = pente $E$, résistance = contrainte maximale supportée |
| Ductilité ou malléabilité ? | Plastique en traction ou en compression |
| Ténacité ou résilience ? | Énergie pour fissurer, ou énergie élastique récupérable |
| Hooke vaut-il jusqu'à la rupture ? | Non, seulement dans la région linéaire |
| Pourquoi la résistance réelle est-elle très inférieure à $E/10$ ? | Défauts qui concentrent les contraintes |
| À une distance $b$ d'une charge ponctuelle ? | $\sigma_{max}\approx1.027\,N/A$, donc $N/A$ valable |

**Contrôles instantanés**

- $\sigma_{x'}+\sigma_{y'}$ constant.
- $\sigma_1\ge$ toute $\sigma_{x'}\ge\sigma_2$, et $\lvert\tau\rvert\le R$.
- Ajouter la même contrainte à $\sigma_x$ et $\sigma_y$ : le cercle glisse, $R$ et $\theta_p$ inchangés.
- Toutes les charges ×2 : contraintes ×2, angles inchangés, $FS$ divisé par 2.
- Diamètre d'une barre ×2 : contrainte axiale ÷4, charge max ×4. Cisaillement de torsion ÷8 ([[07_Torsion]]).
- Traction pure : $\tau_{max}=\sigma/2$ à 45°. Cisaillement pur : $\sigma=\pm\tau$ à 45°.
- Von Mises : uniaxial $\sigma_{VM}=\lvert\sigma\rvert$ ; équibiaxial $=\lvert\sigma\rvert$ ; cisaillement pur $=\sqrt3\,\lvert\tau\rvert$ (donc $\tau_{yield}\approx0.577\,\sigma_{yield}$) ; hydrostatique $=0$.
- Principales de même signe : $\sigma_{VM}\le\lvert\sigma\rvert_{max}$. Signes opposés : $\sigma_{VM}\ge\lvert\sigma\rvert_{max}$.
- La densité d'énergie de déformation ne change pas quand on tourne les axes (série 4a.3 : 4750 J/m³ avant et après).
- Barre bloquée chauffée : compression $E\alpha\Delta T$, et cisaillement $E\alpha\Delta T/2$ à 45° (série 4b.4).

**Pièges classiques** : « informations insuffisantes » (p. 28) est rarement la bonne réponse ; « $\tau_{max}$ » seul peut vouloir dire dans le plan ou absolu : lire l'énoncé.

## À mettre sur le formulaire

- $\sigma_{x'}$, $\sigma_{y'}$, $\tau_{x'y'}$ en $2\theta$ ; $\theta>0$ antihoraire.
- $\sigma_{1,2}=\sigma_{ave}\pm R$ ; $\tau_{max}=R$ ; $\tan2\theta_p=2\tau_{xy}/(\sigma_x-\sigma_y)$ ; $\theta_s=\theta_p\pm45^\circ$.
- Déformations : mêmes formules avec $\gamma/2$ ; $GF=(\Delta R/R)/\varepsilon$.
- Mohr : $A(\sigma_x,\tau_{xy})$, $B(\sigma_y,-\tau_{xy})$, $\tau+$ vers le bas, angle $2\theta$.
- 3D : $\det(\sigma-\lambda I)=0$ ; $\tau_{max}=(\sigma_1-\sigma_3)/2$.
- Barre inclinée : $\sigma=\frac FA\cos^2\theta$, $\tau=-\frac FA\sin\theta\cos\theta$.
- $\sigma_{VM}$ 3D, 2D, et $\sqrt{\sigma^2+3\tau^2}$ (traction + torsion).
- $FS=\sigma_{yield}/\sigma_{max}$ ; $FS_{VM}=\sigma_{yield}/\sigma_{VM}$ ; robuste si $\ge2$.
- Rigidité, résistance, ductilité (traction), malléabilité (compression), ténacité, résilience.
- Saint-Venant : $\sigma=N/A$ valable à une distance $\ge b$ des charges.
- Traction + torsion, critère normal : $\sigma_x=\sigma_a-\tau^2/\sigma_a$.

> [!warning] Pièges
> - Oublier les signes (compression, sens des flèches de $\tau$).
> - Utiliser $\theta$ là où il faut $2\theta$, ou prendre l'angle du **plan** au lieu de celui de sa **normale**.
> - Mettre $\gamma_{xy}$ au lieu de $\gamma_{xy}/2$ dans les formules de transformation.
> - Attribuer $\theta_p$ à la mauvaise contrainte principale.
> - Oublier $\sigma_3=0$ pour le $\tau_{max}$ absolu.
> - Contrainte plane : $\sigma_z=0$ mais $\varepsilon_z\ne0$.
> - $FS$ avec la contrainte en valeur signée au lieu de la plus grande valeur absolue.
> - Calculatrice en radians alors que les angles sont en degrés.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 4a.1 | rotation d'un élément ($-25^\circ$, $+10^\circ$) | signes de $\theta$ ; rés. $(-37.5,\,57.5,\,-25.4)$ et $(-30.1,\,50.1,\,35.9)$ MPa | normale |
| 4a.2 | fil du bois à $15^\circ$ | choisir $\theta=-15^\circ$ ; $\tau=-0.6$, $\sigma=-3.84$ MPa | normale |
| 4a.3 | principales, $\tau_{max}$, rotation, énergie | méthode complète ; 40, $-10$, 25 MPa, $18.4^\circ$ | ⭐ |
| 4a.4 | tenseur 3D, Von Mises | valeurs propres ; 30, 10, 0 MPa, $\sigma_{VM}=26.5$, $FS=9.45$ | normale |
| 4a.5 | axes principaux et de cisaillement | angles et dessin ; 31.25, $-49.25$, 40.25 MPa, $-13.3^\circ$ | normale |
| 4a.6 | $\tau_{xy}$ max avec Von Mises | résolution analytique inverse ; 23.5 MPa | ⭐ |
| 4b.1 | $\sigma_y$ à la rupture en cisaillement | inverser $R$ ; $\sigma_y=-84.6$ ou $204.6$ MPa | normale |
| 4b.2 | joint collé | plan incliné, deux limites ; 3.90 kN | normale |
| 4b.3 | jauge inclinée | transformation + Hooke ; $\tau_{max}=32.1$ MPa | ⭐ |
| 4b.4 | barre chauffée et chargée | thermique + 45° ; 150 K, 100 K, 2 kN, 0.1 mm | ⭐ |
| 4b.5 | Von Mises et $FS$ | $\sigma_{VM}=244.9$ MPa ($FS=1.29$) ; 326.9 MPa (plastifie) | normale |
| 4b.6 | pointe AFM revêtue (section variable) | relève surtout de [[05_Deformation_Axiale_Thermique_Energie]] | *optionnelle* |

> [!warning] Remarques sur les corrigés
> - 4b.1 : la réponse vaut pour le cisaillement **dans le plan**. Avec le $\tau_{max}$ absolu ($\sigma_3=0$), la borne haute devient $\sigma_y\approx145.6$ MPa au lieu de 204.6.
> - 4b.5 (a) : le corrigé donne $\sigma_{VM}=244.65$ MPa ; la valeur est 244.9 MPa (conclusion inchangée).
> - Examen 2024 Q2 : la variante écrit $\tau_{max}=\sigma_1-\sigma_2$ ; il faut $(\sigma_1-\sigma_2)/2$. Résultats : $\sigma_y=-10$ MPa, $\tau_{xy}=\pm38.7$ MPa, $\theta_p=\pm32.8^\circ$.

Le quiz de fin de semestre n'a pas de question propre à Mohr ; sa question 3 (arbre creux) utilise $\tau_{max}=\tau_{yield}/FS$, voir [[07_Torsion]].

## Liens

- [[02_Contraintes_Deformations_1D]]
- [[03_Deformations_3D_Loi_De_Hooke]]
- [[04_Contraintes_Planes_Reservoirs_Equilibre]]
- [[05_Deformation_Axiale_Thermique_Energie]]
- [[07_Torsion]]
- [[_MICRO-200]]
