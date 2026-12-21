---
type: lecture
area: EPFL
course: PHYS-201
status: active
date: 2026-10-12
updated: 2026-12-10
lectures: [5, 6]
source:
  - "2026_5_Cours_Electrostatique 1.pdf"
  - "2026_6_Cours_Electrostatique 2.pdf"
tags: [électrostatique, électromagnétisme, électrodynamique]
---

# Électrostatique — PHYS-201 (Modules 5 & 6)

> [!info] Portée de cette note
> Synthèse approfondie, dérivations pas-à-pas et implicatioons d'ingénierie des deux séminaires d'électrostatique **PHYS-201 (EPFL)** :
> - **Module 5** — Électrostatique 1 : champ $\mathbf{E}$, potentiel $V$, [[Loi de Gauss]], [[Conducteurs]], [[Capacité]].
> - **Module 6** — Électrostatique 2 : [[Dipôle électrique]], [[Diélectriques]], [[Énergie électrostatique]], [[Courant électrique]], [[Loi d'Ohm]], équations de [[Poisson et Laplace]].
> Chaque intuition est motivée *avant* le formalisme, et chaque résultat est validé contre les définitions du syllabus EPFL.

---

# Partie I — Module 5 : Électrostatique 1

## 1. Comment l'électrostatique s'emboîte dans Maxwell

> [!note] Les quatre équations de Maxwell (forme générale, électrodynamique)
> $$
> \nabla\cdot \mathbf{E} = \frac{\rho}{\varepsilon_0}, \hspace{4em} \nabla\cdot \mathbf{B} = 0,\qquad
> \nabla\times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t}, \hspace{4em} \nabla\times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0\varepsilon_0 \frac{\partial \mathbf{E}}{\partial t}
> $$

L'électrostatique n'est pas un monde parallèle, c'est **un cas particulier** de l'électrodynamique de Maxwell — celui où rien ne dépend du temps. Pour le voir proprement, il faut aussi les potentiels. En électrodynamique, le champ est construit à partir des potentiels scalaire $V$ et vecteur $\mathbf{A}$ :

$$
\mathbf{E} = -\nabla V - \frac{\partial \mathbf{A}}{\partial t}, \qquad \mathbf{B} = \nabla \times \mathbf{A}
$$

avec les potentiels eux-mêmes produits par les sources retardées :

$$
V(\mathbf{x},t) = \frac{1}{4\pi\varepsilon_0}\int_V \frac{\rho(\mathbf{x}', t')}{|\mathbf{x}-\mathbf{x}'|}\,dV', \qquad \mathbf{A}(\mathbf{x},t) = \frac{\mu_0}{4\pi}\int_V \frac{\mathbf{J}(\mathbf{x}', t')}{|\mathbf{x}-\mathbf{x}'|}\,dV'
$$

> [!tip] Pourquoi les définitions « statique » se réduisent à des contraintes de dérivées temporelles
> On dit que le régime est **électrostatique** (resp. magnétostatique) quand $\partial\rho/\partial t = 0$ (resp. $\partial\mathbf{J}/\partial t = 0$.
> La démonstration est tautologique mais instructive : si $\partial_t \rho = 0$ **partout**, alors $\partial_t V = 0$ partout (car $V$ est linéaire en $\rho$), donc $\partial_t \mathbf{E} = \nabla(-\partial_t V - \partial_t \mathbf{A}) = 0$ **et** $\partial_t \mathbf{B} = \nabla\times(\partial_t \mathbf{A})=0$. Les quatre équations deviennent alors statiques.

### 1.1 Réduction au cas statique — l'essentiel en une table

| | **Électrostatique** ($\partial_t\rho=0$) | **Magnétostatique** ($\partial_t\mathbf{J}=0$) |
|---|---|---|
| Loi de Gauss | $\nabla\cdot\mathbf{E}=\rho/\varepsilon_0$ | $\nabla\cdot\mathbf{B}=0$ |
| Champ « rotationnel » | $\nabla\times\mathbf{E}=0$ | $\nabla\times\mathbf{B}=\mu_0\mathbf{J}$ |
| Potentiel | $\mathbf{E}=-\nabla V$ | $\mathbf{B}=\nabla\times\mathbf{A}$ |
| Définition du potentiel | $V(\mathbf{x})=\frac{1}{4\pi\varepsilon_0}\int\frac{\rho(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|}dV'$ | $\mathbf{A}(\mathbf{x})=\frac{\mu_0}{4\pi}\int\frac{\mathbf{J}(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|}dV'$ |
| Conservation de la charge | $\nabla\cdot\mathbf{J}+\partial_t\rho=0 \xrightarrow{\text{statique}} \nabla\cdot\mathbf{J}=0$ | idem |

### 1.2 Deux problèmes « découplés » — et un couplage caché

En électrodynamique, $\mathbf{E}$ et $\mathbf{B}$ communiquent par les deux équations avec $\partial_t$. **Mais** dès qu'on passe au statique, ces deux équations « de couplage » disparaissent → $\mathbf{E}$ et $\mathbf{B}$ deviennent **indépendants**. C'est pour cela qu'on peut étudier l'électrostatique seule, sans parler du magnétisme.

> [!warning] Le couplage « caché »
> La séparation est un artefact du régime *statique* uniquement. Dès que les charges bougent (courant), le couplage $\mathbf{E}\leftrightarrow\mathbf{B}$ réapparaît et rien de ce qui suit n'est plus exact — c'est le programme de l'électrodynamique.

---

## 2. La taxonomie des problèmes : sommation vs valeur limite

> [!note] Les deux grandes familles de problèmes en électrostatique
> 1. **Problèmes de sommation** : $\rho(\mathbf{x})$ est **connu partout**. Le champ est obtenu par simple intégration (superposition) : $\mathbf{E} = \frac{1}{4\pi\varepsilon_0}\int \rho\, \frac{\mathbf{x}-\mathbf{x}'}{|\mathbf{x}-\mathbf{x}'|^3} dV'$.
> 2. **Problèmes de valeur limite** : $\rho$ **ne peut pas être prescrite** a priori car il y a de la matière qui se redistribue (la force de Lorentz déplace les charges jusqu'à l'équilibre). Il faut spécifier un **modèle de la matière** + des **conditions aux limites**, et résoudre des équations différentielles.

> [!tip] Pourquoi cette distinction est cruciale en ingénierie
> Tant qu'on est dans le vide avec des densités imposées (cas 1), tout est déterminé par des intégrales — trivial à calculer. Dès qu'une plaque métallique, un diélectrique ou un conducteur apparaît (cas 2), la répartition de charge est **inconnue d'avance**, et c'est là qu'interviennent [[Loi de Gauss]], Poisson-Laplace et les méthodes d'images.

---

## 3. Champ et potentiel dans le cas statique

> [!note] Équations maîtresses (forme intégrale + différentielle)
> $$
> \mathbf{E}(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\int_V \rho(\mathbf{x}')\frac{\mathbf{x}-\mathbf{x}'}{|\mathbf{x}-\mathbf{x}'|^3}\,dV', \qquad
> V(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\int_V \frac{\rho(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|}\,dV'
> $$
> $$
> \nabla\cdot\mathbf{E} = \frac{\rho}{\varepsilon_0}, \qquad \nabla^2 V = -\frac{\rho}{\varepsilon_0}, \qquad \mathbf{E} = -\nabla V
> $$

**Comment on obtient $\mathbf{E}$ depuis $\rho$.** On prend le gradient de $V$. Mathématiquement, puisque $|\mathbf{x}-\mathbf{x}'|^{-1}$ n'est jamais la « même » fonction de $\mathbf{x}$ aux deux positions, il faut manipuler avec soin :

$$
-\nabla_{\mathbf{x}} \left(\frac{1}{|\mathbf{x}-\mathbf{x}'|}\right) = \frac{\mathbf{x}-\mathbf{x}'}{|\mathbf{x}-\mathbf{x}'|^3}
$$

C'est la **seule** identité dont on a besoin. En l'injectant dans $V$ :

$$
\mathbf{E}(\mathbf{x}) = -\nabla V(\mathbf{x})
= -\frac{1}{4\pi\varepsilon_0}\int_V \rho(\mathbf{x}')\,\nabla_{\mathbf{x}}\left(\frac{1}{|\mathbf{x}-\mathbf{x}'|}\right)dV'
= \frac{1}{4\pi\varepsilon_0}\int_V\rho(\mathbf{x}')\frac{\mathbf{x}-\mathbf{x}'}{|\mathbf{x}-\mathbf{x}'|^3}\,dV'.
$$

> [!tip] Le point de référence à l'infini — et LE piège
> $V(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\int \rho/|\mathbf{x}-\mathbf{x}'|$ n'est valable que si on peut prendre **$V(\infty)=0$**, ce qui exige que la densité de charge s'annule à l'infini. Pour un **fil infini** ou un **plan infini** uniformément chargés (modèles planifiés pratiques), $\rho$ ne s'annule pas à l'infini → $\boxed{V(\infty)\neq 0}$ et cette formule de $V$ **n'est pas utilisable** (seul $\mathbf{E}$ l'est, via la loi de Gauss). C'est un piège d'examen récurrent.

### 3.1 Élément infinitésimal : notations volumique, surfacique, linéique, ponctuelle

Une distribution réelle peut être volumique, surfacique, linéique ou une collection de charges ponctuelles. On systématise ainsi :

| Type | Densité | Élément de charge | Unité |
|---|---|---|---|
| Volume $V$ | $\rho(\mathbf{x}')$ | $dq = \rho\,dV'$ | $\text{C/m}^3$ |
| Surface $S$ | $\sigma(\mathbf{x}')$ | $dq = \sigma\,dS'$ | $\text{C/m}^2$ |
| Ligne $L$ | $\lambda(\mathbf{x}')$ | $dq = \lambda\,d\ell'$ | $\text{C/m}$ |
| Charge ponctuelle | $q_i$ | $dq = q_i$ | $\text{C}$ |

Formules génériques (valables pour chaque représentation, remplaçant $dV'$ par $dS'$, $d\ell'$, etc.) :

$$
d\mathbf{E}(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\frac{dq(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|^2}\,\frac{\mathbf{x}-\mathbf{x}'}{|\mathbf{x}-\mathbf{x}'|},\qquad
dV(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\frac{dq(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|}
$$

Avec les sommes pour les charges ponctuelles :

$$
\mathbf{E}(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\sum_i q_i \frac{\mathbf{x}-\mathbf{x}_i}{|\mathbf{x}-\mathbf{x}_i|^3},\qquad
V(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\sum_i \frac{q_i}{|\mathbf{x}-\mathbf{x}_i|}
$$

### 3.2 Exemple détaillé : champ d'un fil infini uniformément chargé (calcul direct)

C'est l'exercice d'école de la **sommation directe** — on voit toute la puissance de la symétrie avant même d'utiliser Gauss. Fil sur l'axe $y$, densité linéique $\lambda$, point d'observation $P=(x,0,0)$. Élément $dq=\lambda dy$ en $(0,y,0)$, à distance $r=\sqrt{x^2+y^2}$.

Composantes (par symétrie, la composante $y$ s'annulera sur l'intégrale complète) :

$$
dE_x = \frac{1}{4\pi\varepsilon_0}\frac{\lambda\,dy}{x^2+y^2}\cos\theta, \qquad \cos\theta = \frac{x}{\sqrt{x^2+y^2}}
$$

Substitution trigonométrique $y = x\tan\theta \Rightarrow dy = \frac{x}{\cos^2\theta}d\theta$, et $\cos\theta = \frac{x}{r}$ :

$$
dE_x = \frac{\lambda}{4\pi\varepsilon_0 x}\cos\theta\,d\theta
$$

En intégrant de $-\pi/2$ à $+\pi/2$ (les extrémités à l'infini) :

$$
E_x(x,0,0) = \frac{\lambda}{4\pi\varepsilon_0 x}\int_{-\pi/2}^{\pi/2}\cos\theta\,d\theta
= \frac{\lambda}{2\pi\varepsilon_0 x}
\qquad\Longrightarrow\quad \boxed{\mathbf{E} = \frac{\lambda}{2\pi\varepsilon_0 x}\,\hat{\mathbf{x}}}
$$

> [!tip] Le décrochage en $1/x$ (et pas $1/x^2$)
> Un fil infini donne $E\propto 1/x$ — c'est L'effet de la géométrie étendue. On retrouvera ce résultat **plus facilement** avec [[Loi de Gauss]], preuve que la méthode la plus rapide est celle qui exploite la symétrie, pas celle qui déroule l'intégrale.

---

## 4. Potentiel et notion de champ conservatif

### 4.1 Potentiel depuis le champ

En électrostatique $\mathbf{E}=-\nabla V$. En intégrant de part et d'autre le long d'un chemin de $\mathbf{r}_0$ à $\mathbf{r}$ :

$$
\int_{\mathbf{r}_0}^{\mathbf{r}}\mathbf{E}\cdot d\boldsymbol{\ell} = -\int_{\mathbf{r}_0}^{\mathbf{r}} \nabla V\cdot d\boldsymbol{\ell} = -\big(V(\mathbf{r})-V(\mathbf{r}_0)\big)
\;\Longrightarrow\;
\boxed{V(\mathbf{r}) = V(\mathbf{r}_0) - \int_{\mathbf{r}_0}^{\mathbf{r}}\mathbf{E}\cdot d\boldsymbol{\ell}}
$$

> [!note] Notations et constantes additives
> - $V$ est souvent noté $\Phi$ ou $\varphi$ selon les auteurs.
> - $V$ est défini **à une constante près** (le choix de $V(\mathbf{r}_0)$).
> - On fixe généralement $V(\mathbf{r}_0)=0$ à l'infini (quand c'est possible — voir l'avertissement du §3).

### 4.2 Champ statique conservatif : les trois définitions équivalentes

Un champ vectoriel $\mathbf{F}$ est **conservatif** si l'une (donc toutes) des propriétés suivantes est vraie :

1. **Circulation nulle** sur toute courbe fermée : $\oint_C \mathbf{F}\cdot d\boldsymbol{\ell} = 0$
2. **Champ irrotationnel** (domaine simplement connexe) : $\nabla\times\mathbf{F} = \mathbf{0}$
3. **Dérive d'un gradient** : $\exists\, V,\ \mathbf{F} = \nabla V$

**Pourquoi $\mathbf{E}$ est conservatif en statique.** (i) de Maxwell intégrale : $\oint_C\mathbf{E}\cdot d\boldsymbol{\ell} = -\int_S \partial_t\mathbf{B}\cdot d\mathbf{s} = 0$ quand $\partial_t\mathbf{B}=0$. (ii) en forme différentielle : $\nabla\times\mathbf{E}=-\partial_t\mathbf{B}=0$. Les deux formulations donnent le même verdict : **la circulation du champ électrostatique est nulle sur toute boucle**.

> [!tip] Conséquence physique
> La conservation signifie que le travail du champ ne dépend **que des extrêmes** $\mathbf{r}_A\leftrightarrow\mathbf{r}_B$, pas du chemin — d'où l'existence d'une **énergie potentielle** $U = qV$. C'est le socle sur lequel repose tout le calcul des [[Énergie électrostatique]].

### 4.3 Rappel math : intégrale de ligne

**Champ vectoriel** $\mathbf{F}(x,y,z) = a\hat{\mathbf{x}} + b\hat{\mathbf{y}} + c\hat{\mathbf{z}}$ le long d'un arc paramétré $\mathbf{r}(t)$ (paramètre $t$, pas le temps) :

$$
\int_C \mathbf{F}\cdot d\boldsymbol{\ell} = \int_{t_1}^{t_2} \mathbf{F}\big(\mathbf{r}(t)\big)\cdot \dot{\mathbf{r}}(t)\,dt = \int_C a\,dx + b\,dy + c\,dz
$$

**Champ scalaire** $f$ : $\int_C f\,d\ell = \int_{t_1}^{t_2} f\big(\mathbf{r}(t)\big)\,|\dot{\mathbf{r}}(t)|\,dt$.

> [!warning] Le chemin compte pour un champ non conservatif
> En général $\int a\,dx + b\,dy + c\,dz \neq (\int a\,dx)+(\int b\,dy)+(\int c\,dz)$ terme à terme ; il faut exprimer le tout en fonction du même paramètre unique. L'indépendance du chemin n'est acquise **que** si $\mathbf{F}$ est conservatif.

### 4.4 Exemple : potentiel d'un champ uniforme

$\mathbf{E} = E_0\hat{\mathbf{x}}$ (constante). Entre $\mathbf{r}_A=(x_A,y_A,0)$ et $\mathbf{r}_B=(x_B,y_B,0)$ :

$$
V(\mathbf{r}_A) - V(\mathbf{r}_B) = \int_{\mathbf{r}_A}^{\mathbf{r}_B} \mathbf{E}\cdot d\boldsymbol{\ell}
= \int E_0\,dx = E_0(x_B - x_A)
$$

Les surfaces équipotentielles sont des **plans perpendiculaires à $\mathbf{E}$** (ici $x=\text{const}$). Le vérification par paramétrisation linéaire $\mathbf{r}(t)=(x_A+t(x_B-x_A),\,y_A+t(y_B-y_A),\,0)$ redonne le même $V$ — cohérence de la conservative.

---

## 5. Loi de Coulomb

### 5.1 Version intégrale générale (force entre deux distributions)

La force totale qu'une distribution $\rho'$ contenue dans $V'$ exerce sur une distribution $\rho$ contenue dans $V$ :

$$
\boxed{\mathbf{F} = \frac{1}{4\pi\varepsilon_0}\iint \rho(\mathbf{x})\,\rho'(\mathbf{x}')\,\frac{\mathbf{x}-\mathbf{x}'}{|\mathbf{x}-\mathbf{x}'|^3}\,dV\,dV'}
$$

(on part de $\mathbf{F}=\int\rho\,\mathbf{E}\,dV$ puis on injecte le champ produit par $\rho'$). **Note** : la force d'une distribution sur elle-même est par construction nulle dans cette écriture (on ne compte pas l'auto-interaction deux fois de la même façon).

### 5.2 Loi de Coulomb pour deux charges ponctuelles

Force sur $q_1$ due à $q_2$ (à distance $r$, $q_2$ au repos) :

$$
\boxed{\mathbf{F}_{12} = \frac{1}{4\pi\varepsilon_0}\frac{q_1 q_2}{r^2}\,\hat{\mathbf{r}} = \frac{1}{4\pi\varepsilon_0}\frac{q_1 q_2}{|\mathbf{x}_1-\mathbf{x}_2|^2}\frac{\mathbf{x}_1-\mathbf{x}_2}{|\mathbf{x}_1-\mathbf{x}_2|}}
$$

avec $\hat{\mathbf{r}} = (\mathbf{x}_1-\mathbf{x}_2)/|\mathbf{x}_1-\mathbf{x}_2|$. Troisième loi : $\mathbf{F}_{12}=-\mathbf{F}_{21}$ (action-réaction).

**Constantes :**

$$
\varepsilon_0 \approx 8.85\times10^{-12}\ \text{F/m}, \qquad
\frac{1}{4\pi\varepsilon_0} = k \approx 9\times10^9\ \text{N·m}^2/\text{C}^2
$$

**Champ produit par une seule charge $q_1$ en $P$** :

$$
\mathbf{E}(\mathbf{r}) = \frac{1}{4\pi\varepsilon_0}\frac{q_1}{r^2}\hat{\mathbf{r}}, \quad
\mathbf{F} = q_2\mathbf{E}
$$

### 5.3 Superposition

Le champ (et la force) d'un ensemble de charges est la **somme vectorielle** des contributions individuelles — c'est la conséquence de la **linéarité** de Maxwell :

$$
\mathbf{F}_1 = \sum_{i}\frac{1}{4\pi\varepsilon_0}\frac{q_1 q_i}{r_{1i}^2}\hat{\mathbf{r}}_{1i}, \qquad
\mathbf{E}_1 = \sum_i \frac{1}{4\pi\varepsilon_0}\frac{q_i}{r_{1i}^2}\hat{\mathbf{r}}_{1i}
$$

> [!note] Lignes de champ et superposition
> On **ne superpose jamais des lignes de champ** : on calcule le champ total (somme vectorielle), puis on dessine les lignes du champ résultant. Le principe de superposition n'est pas « manifeste » dans la représentation en lignes de champ.

### 5.4 Électrostatique vs gravitation

| | Gravitation | Électrostatique |
|---|---|---|
| Loi | $\mathbf{F}=G\frac{m_1 m_2}{r^2}\hat{\mathbf{r}}$ | $\mathbf{F}=k\frac{q_1 q_2}{r^2}\hat{\mathbf{r}}$ |
| Signe | toujours attractive | attractive **ou** répulsive |
| Charges | une seule espèce (masse > 0) | deux espèces ($\pm$) |
| Constante | $G \approx 6.7\times10^{-11}\ \text{N·m}^2/\text{kg}^2$ | $k \approx 9\times10^9\ \text{N·m}^2/\text{C}^2$ |

**Deux ordres de grandeur à retenir :**
- **Électron–proton** : $F_{\rm el}/F_{\rm grav} \approx 10^{39}$ — l'électrostatique domine complètement à l'échelle atomique.
- **Terre–Soleil** (avec $q\sim 10^{10}\,\text{C}$) : $F_{\rm el}/F_{\rm grav} \approx 10^{-32}$ — la gravitation domine à l'échelle astronomique (les corps sont quasi-neutres).

> [!tip] Pourquoi cette comparaison est-elle demandée à l'examen ?
> Elle illustre que la constante électrique est immense mais que **les charges nettes s'annulent** à grande échelle : la matière est neutre. Tout le comportement macroscopique électrique repose sur de **fines** différences de charge.

### 5.5 « Démonstrations » de la loi de Coulomb

Trois chemins indépendants convergent vers le même $\mathbf{F}_{12}$ :

1. **Depuis la force de Coulomb générale** : on pose $\rho(\mathbf{x})=\sum q_i\delta(\mathbf{x}-\mathbf{x}_i)$, on intègre, on obtient $|\mathbf{x}-\mathbf{x}'|\to r$, $\hat{\mathbf{r}}$ etc. ⇒ $F = q_1q_2/(4\pi\varepsilon_0 r^2)$.
2. **Depuis le potentiel** : $V=q_1/(4\pi\varepsilon_0|\mathbf{x}-\mathbf{x}'|)$, $\mathbf{E}=-\nabla V \Rightarrow E=q_1/(4\pi\varepsilon_0 r^2)\hat{\mathbf{r}}$, et $F=q_2E$.
3. **Depuis [[Loi de Gauss]] + symétrie sphérique** : $\oint_S\mathbf{E}\cdot d\mathbf{s}=q_1/\varepsilon_0=4\pi r^2 E \Rightarrow E=q_1/(4\pi\varepsilon_0 r^2)$.

> [!note] Propriétés des lignes de champ
> (1) Tangent = direction de $\mathbf{E}$ en chaque point. (2) Jamais croisées. (3) La densité de lignes (nombre par unité de surface) est proportionnelle à l'intensité de $E$. Les lignes partent des charges + et aboutissent aux charges $-$.

---

## 6. Flux et loi de Gauss

### 6.1 Définition du flux

Flux du champ $\mathbf{F}$ à travers la surface $S$ :

$$
\Phi = \int_S \mathbf{F}\cdot d\mathbf{s} = \int_S F\,ds\cos\theta = \int_S F_\perp \,ds
$$

### 6.2 Loi de Gauss — les deux formes

> [!example] Loi de Gauss (intégrale & isolée dans son rôle central)
> $$
> \oint_S \mathbf{E}\cdot d\mathbf{s} = \frac{1}{\varepsilon_0}\int_V \rho\,dV = \frac{Q_{\rm tot}}{\varepsilon_0}, \qquad \nabla\cdot\mathbf{E} = \frac{\rho}{\varepsilon_0}
> $$
> Énoncé des slides : *le flux de $\mathbf{E}$ à travers toute surface fermée $S$ égale la charge totale (libre + liée) contenue dans $V$, divisée par $\varepsilon_0$.*

Version avec le déplacement $\mathbf{D}$ (utile en présence de diélectriques) :

$$
\oint_S\mathbf{D}\cdot d\mathbf{s} = Q_f, \qquad \nabla\cdot\mathbf{D} = \rho_f
$$

où $Q_f$ est la charge **libre** seule (les charges liées de polarisation sont absorbées dans $\mathbf{D}$).

### 6.3 Le rôle décisif de la symétrie

> [!warning] Gauss est toujours vrai, mais pas toujours utile
> La loi de Gauss est **toujours** valable (c'est une équation de Maxwell), mais ne donne un calcul *simple* que si la distribution présente une **symétrie élevée** (rotation, translation, réflexion) permettant d'affirmer que $\mathbf{E}$ est perpendiculaire et constant sur la surface gaussienne choisie.

| Symétrie | Forme de $\rho$ | Champ | Surface gaussienne |
|---|---|---|---|
| Sphérique | $\rho(\mathbf{r})$, coord. sphériques | $\mathbf{E}=E(r)\hat{\mathbf{r}}$ | sphère centrée |
| Cylindrique | $\rho(r)$ (cyl. indép. de $\phi$) | $\mathbf{E}=E(r)\hat{\mathbf{r}}_c$ | cylindre coaxial |
| Planaire | $\rho(z)$ | $\mathbf{E}=E(z)\hat{\mathbf{z}}$ | « pilule » / parallélépipède |

> [!tip] Le flux de $\mathbf{E}$ ne dépend **ni** de la forme de la surface ni de la position de la charge à l'intérieur — seulement de la charge totale enveloppée. C'est ce qui rend toutes les surfaces gaussiennes « aussi égales que possible » lorsqu'on a la symétrie.

### 6.4 Exercices canoniques — les solutions que l'on doit savoir produire

#### (a) Fil infini uniformément chargé ($\lambda$)

Par symétrie cylindrique $\mathbf{E}=E(r)\hat{\mathbf{r}}_c$. Surface : cylindre de rayon $r$, longueur $\ell$. Seule la surface latérale contribue ($\mathbf{E}\perp$ bases ⇒ flux nul) :

$$
\oint \mathbf{E}\cdot d\mathbf{s} = E(r)\cdot 2\pi r\ell = \frac{\lambda\ell}{\varepsilon_0}
\;\Longrightarrow\;\boxed{E(r)=\frac{\lambda}{2\pi\varepsilon_0 r}}
$$

Retrouve exactement le §3.2 — mais en trois lignes au lieu de l'intégrale trigonométrique.

#### (b) Coquille sphérique mince uniformément chargée ($Q$, rayon $r_0$)

- **$r<r_0$** (à l'intérieur) : 0 charge enveloppée ⇒ $E(r)=0$.
- **$r>r_0$** : $\oint = 4\pi r^2 E = Q/\varepsilon_0$ ⇒ $E(r)=Q/(4\pi\varepsilon_0 r^2)$ — comme une charge ponctuelle pour tout observateur extérieur.

$$
\boxed{E_{\rm int}=0\ \ (rr_0)}
$$

#### (c) Sphère **isolante** uniformément chargée ($\rho$, rayon $r_0$)

- **$r<r_0$** : charge enveloppée $Q_{\rm enc}=\rho\frac{4}{3}\pi r^3$ ⇒ $E(r)=\frac{\rho r}{3\varepsilon_0} = \frac{Q}{4\pi\varepsilon_0}\frac{r}{r_0^3}$ — **croît linéairement** vers le bord.
- **$r>r_0$** : $E(r)=\frac{Q}{4\pi\varepsilon_0 r^2}$ — comme une charge ponctuelle $Q=\rho\frac{4}{3}\pi r_0^3$.

$$
\boxed{E(r)=\frac{\rho r}{3\varepsilon_0}\ (rr_0)}
$$

#### (d) Plan infini isolant uniformément chargé ($\sigma$)

Par symétrie $\mathbf{E}=E\,\hat{\mathbf{x}}$ pour $x>0$, $-\mathbf{E}$ pour $x<0$. Surface gaussienne : « pilule » avec deux faces d'aire $A$. Flux total $2EA = A\sigma/\varepsilon_0$ :

$$
\boxed{\mathbf{E} = \frac{\sigma}{2\varepsilon_0}\,\hat{\mathbf{x}}\ (x>0), \qquad \mathbf{E} = -\frac{\sigma}{2\varepsilon_0}\,\hat{\mathbf{x}}\ (x<0)}
$$

> [!note] Deux plans infinis **isolants** de charges opposées ($\pm\sigma$)
> Comme les plaques sont isolantes, la charge ne se redistribue pas et on peut **superposer** :
> - **Entre** les plans : $E = \sigma/(2\varepsilon_0)+\sigma/(2\varepsilon_0)=\sigma/\varepsilon_0$.
> - **À l'extérieur** : $E = \sigma/(2\varepsilon_0)-\sigma/(2\varepsilon_0)=0$.
> C'est le champ de condensateur à faces parallèles : uniforme et nul à l'extérieur.

> [!example] Plaque isolante d'épaisseur $d$ (densité volumique $\rho$)
> - $x\le-d/2$ ou $x\ge d/2$ : $E=\rho d/(2\varepsilon_0)$ (constante).
> - $-d/2<x<d/2$ : $E=\rho x/\varepsilon_0$ (croît linéairement).

---

## 7. Conducteurs et isolants

### 7.1 Modèle microscopique approximatif

> [!note] Conducteurs
> Ex : cuivre, or, aluminium. Un ou plusieurs électrons par atome sont **libres de se déplacer** dans le réseau d'ions positifs fixes.

> [!note] Isolants (diélectriques)
> Ex : verre, caoutchouc. Tous les électrons sont « en laisse » — attachés à un atome précis ; au mieux la molécule a un **dipôle électrique permanent** (voir [[Dipôle électrique]] et [[Diélectriques]]).

### 7.2 Théorème du conducteur parfait à l'équilibre électrique

Un **conducteur parfait** en équilibre (pas de mouvement de charges) vérifie, **à l'intérieur** du volume :

$$
\boxed{\mathbf{E}(\mathbf{r}) = \mathbf{0} \quad \text{et} \quad \rho(\mathbf{r}) = 0 \quad (\forall \mathbf{r}\ \text{dans le conducteur})}
$$

**Pourquoi $\mathbf{E}=0$ ?** Si $\mathbf{E}\neq 0$, la force de Coulomb $\mathbf{F}=q\mathbf{E}$ déplacerait les électrons libres. À l'équilibre, plus rien ne bouge ⇒ $\mathbf{E}=0$. **Pourquoi $\rho=0$ ?** Par Maxwell $\nabla\cdot\mathbf{E}=\rho/\varepsilon_0$ et $\mathbf{E}=0$ ⇒ $\rho=0$.

> [!warning] Attention aux nuances d'examen
> 1. $\mathbf{E}=0$ **à l'intérieur**, mais **pas** sur la surface.
> 2. $\rho=0$ **à l'intérieur**, mais l'excès de charge s'accumule en une **couche mince surfacique** (quelques couches atomiques).
> 3. **Juste à l'extérieur** d'un conducteur, $\mathbf{E}$ est **perpendiculaire** à la surface : sinon la composante tangentielle pousserait les charges le long de la surface. Avec $\mathbf{E}_\perp$, les charges restent confinées.
> (*Ces résultats concernent le champ macroscopique moyenné ; à l'échelle atomique, il existe de très forts champs même dans un bon conducteur.*)

### 7.3 Théorèmes d'équipotentialité et de Thomson

> [!example] Théorème de l'équipotentiel
> Dans un conducteur parfait à l'équilibre, $V(\mathbf{r}) = \text{constante}$ partout dans (et sur) le conducteur.
> *Démonstration* : $\mathbf{E}=-\nabla V=0$ à l'intérieur ⇒ $V$ uniforme. C'est la base de tout le calcul de [[Capacité]].

> [!example] Théorème de Thomson
> Pour un conducteur de forme et de taille fixes, les charges se répartissent **à la surface** de manière à **minimiser l'énergie potentielle** du système. (Démonstration longue — admise.)
> *Intuition* : la répulsion mutuelle pousse les charges le plus loin possible, mais ce qui compte vraiment est que l'énergie électrostatique d'un corps solide est minimale quand toute la charge est en surface — même si cela semble « gaspiller » le volume interne. C'est vrai quelle que soit la taille ou la forme.

### 7.4 Champ à la surface d'un conducteur chargé

Pour un conducteur de forme arbitraire avec densité de charge libre surfacique $\sigma$, appliquons Gauss sur une « pilule » traversant la surface (rayon de courbure local ≫ épaisseur de la surface gaussienne) :

- Dans le conducteur : $E=0$.
- Au voisinage immédiat, $\mathbf{E}$ est normal à la surface.

$$
EA = \frac{\sigma A}{\varepsilon_0}\;\Longrightarrow\; \boxed{E = \frac{\sigma}{\varepsilon_0}}
$$

> [!warning] Facteur 2 vs plan infini
> Même résultat que le plan infini chargé **sauf un facteur 2** : au plan, le flux se partage des deux côtés ($2E$), alors qu'au conducteur, le champ s'annule à l'intérieur et tout le flux sort d'un seul côté. Retenir : conducteur ⇒ $E=\sigma/\varepsilon_0$, plan isolant ⇒ $E=\sigma/(2\varepsilon_0)$.

### 7.5 Répartition des charges libres & effet de pointe

Les charges « libres » d'un conducteur se déplacent jusqu'à avoir $\mathbf{E}=0$ et $\rho=0$ à l'intérieur, tout l'excès en surface. Dans un conducteur neutre, les densités de charge $\pm$ en surface sont massivement compensées (seule une toute petite peau nette subsiste).

> [!example] Effet de pointe : champ plus fort près des pointes
> Deux sphères conductrices de rayons $r_1<r_2$ reliées (donc **même potentiel** $V_1=V_2=V$) :
> $$
> V = \frac{1}{4\pi\varepsilon_0}\frac{q_1}{r_1} = \frac{1}{4\pi\varepsilon_0}\frac{q_2}{r_2}, \qquad
> E_1 = \frac{q_1}{4\pi\varepsilon_0 r_1^2},\ E_2 = \frac{q_2}{4\pi\varepsilon_0 r_2^2}
> $$
> De $q_1/r_1 = q_2/r_2$ et $E_i \propto q_i/r_i^2$ : $E_1 r_1 = E_2 r_2$ d'où
> $$
> E_1 r_1 = E_2 r_2 \Rightarrow \frac{E_1}{E_2} = \frac{r_2}{r_1} > 1, \qquad \sigma_1>\sigma_2
> $$
> **Le champ (et la densité de charge) est maximal là où le rayon de courbure est minimal** — c'est l'effet de pointe (décharge couronne, paratonnerres).

### 7.6 Induction électrostatique & cage de Faraday

> [!note] Conducteur neutre dans un champ externe $\mathbf{E}_{\rm ext}$
> Le champ externe exerce $\mathbf{F}=q\mathbf{E}$ sur les électrons libres qui se **réarrangent** jusqu'à créer, en surface, un champ interne **égal et opposé** au champ externe, de sorte que le champ **total à l'intérieur du volume** soit nul. Après équilibre : $\mathbf{E}=0$ et $\rho=0$ dans le volume ; $\sigma\neq0$ non uniforme en surface ; le champ extérieur total est **modifié**.

**Cage de Faraday** — conséquence de l'induction : le champ est nul dans le conducteur **et dans toute cavité fermée**, l'extérieur étant écranté.

### 7.7 Coquille métallique neutre autour d'une charge — les deux exemples classiques

> [!example] Charge $q$ **au centre** d'une coquille sphérique métallique neutre
> - **Charge totale induite** : par Gauss appliqué dans le métal (où $E=0$), la surface intérieure doit porter $-q$ ; pour que la coquille reste neutre, la surface extérieure porte $+q$. Donc $Q_-=-q$, $Q_+=+q$.
> - **Distribution** : par symétrie sphérique, uniforme.
> - **Champ** :
> $$
> E(r)=\frac{1}{4\pi\varepsilon_0}\frac{q}{r^2}\ (r<r_{\rm in}),\quad
> E(r)=0\ (r_{\rm in}<r<r_{\rm out}),\quad
> E(r)=\frac{1}{4\pi\varepsilon_0}\frac{q}{r^2}\ (r>r_{\rm out})
> $$
> Le métal **blinde** totalement l'intérieur (champ nul dans la paroi), mais l'extérieur « voit » la charge comme si elle était libre au centre.

> [!example] Charge $q$ **décentrée** dans la coquille
> - Charges totales induites : **inchangées** ($Q_-=-q$, $Q_+=+q$).
> - **Distribution** : sur la paroi interne, la charge $-q$ n'est **pas uniforme** (bloquée en position d'équilibre entre l'attraction de $q$ et la répulsion entre les charges induites) ; sur la surface **externe**, elle reste **uniforme** — car le champ dans la paroi étant nul, la distribution interne ne peut pas « informer » la surface externe.

### 7.8 Quatre situations à retenir (tableau récapitulatif)

| Conducteur (parfait, équilibre) | $\mathbf{E}_{\rm ext}$ appliqué | $\rho_{int}$ | $\mathbf{E}_{int}$ | $\sigma_{surf}$ | $\mathbf{E}_{surf}$ | $\rho_{ext}$ | $\mathbf{E}_{ext}$ |
|---|---|---|---|---|---|---|---|
| Neutre | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| Neutre | $\neq 0$ (induction) | $0$ | $0$ | $\neq0$ | $\neq0$ | $0$ | $\neq0$ |
| Chargé | $0$ | $0$ | $0$ | $\neq0$ | $\neq0$ | $0$ | $\neq0$ |
| Chargé | $\neq0$ | $0$ | $0$ | $\neq0$ | $\neq0$ | $0$ | $\neq0$ |

---

## 8. Plaques conductrices (métalliques) — opposées et distribuées

### 8.1 Deux plaques métalliques infinies de charges opposées

Les plaques étant **métalliques**, les charges sont **mobiles** et se répartissent sur les **surfaces internes** uniquement (elles s'attirent). Le champ :

- **Entre les plaques** : $E=\sigma/\varepsilon_0$ , uniforme.
- **À l'extérieur** : $E=0$.

### 8.2 Distribution générale sur deux plaques chargées $Q_1$, $Q_2$

Le problème général : deux plaques conductrices de charges $Q_1$ et $Q_2$, quatre surfaces avec densités $\sigma_1,\sigma_2,\sigma_3,\sigma_4$. Conditions : (i) champ nul dans chaque conducteur, (ii) $Q_1=(\sigma_1+\sigma_2)A$, $Q_2=(\sigma_3+\sigma_4)A$.

Résultat classique :

$$
\sigma_1 = \frac{Q_1-Q_2}{2A},\quad \sigma_2 = \frac{Q_1+Q_2}{2A},\quad
\sigma_3 = -\frac{Q_1+Q_2}{2A},\quad \sigma_4 = \frac{Q_2-Q_1}{2A}
$$

Si $Q_2=-Q_1$ (charges opposées de même module) : $\sigma_1=\sigma_4=0$, $\sigma_2=-\sigma_3=Q_1/A$ → toute la charge sur les faces internes, $E_{\rm int}=\sigma_2/\varepsilon_0$, nul à l'extérieur.

---

## 9. Capacité

### 9.1 Auto-capacité (condensateur à un conducteur)

> [!note] Définition
> L'**auto-capacité** d'un conducteur isolé est le rapport de sa charge totale à sa différence de potentiel avec une surface conductrice à l'infini :
> $$
> \boxed{C \equiv \frac{Q}{V}}
> $$
> C'est une **quantité purement géométrique** (dépend de la forme et de la taille, pas de la charge). Dégend du théorème de l'équipotentiel ($V$ constant dans le conducteur) et de $\oint_S \mathbf{E}\cdot d\mathbf{s}=Q/\varepsilon_0$.

> [!example] Sphère conductrice isolée
> $V = \frac{Q}{4\pi\varepsilon_0 r_0} \Rightarrow \boxed{C = 4\pi\varepsilon_0 r_0}$
> Valeurs :
> - $r_0=1\,\mu\text{m}$ ⇒ $C\approx 10^{-15}\,\text{F} = 1\,\text{fF}$
> - $r_0=1\,\text{mm}$ ⇒ $C\approx 10^{-13}\,\text{F}=0.1\,\text{pF}$
> - $r_0=1\,\text{m}$ ⇒ $C\approx 10^{-10}\,\text{F}$
> - $r_0\approx 6.3\times10^6\,\text{m}$ (Terre) ⇒ $C\approx 10^{-3}\,\text{F}$ (capacité de la Terre, quelques mF !)

### 9.2 Capacité mutuelle (condensateur à deux conducteurs)

$$
\boxed{C \equiv \frac{Q}{V}} , \quad V = \text{différence de potentiel entre les deux conducteurs},\ Q = \text{charge sur l'un d'eux}
$$

> [!example] Condensateur à faces parallèles
> Entre les plaques : $E = \sigma/\varepsilon_0 = Q/(\varepsilon_0 A)$, $V=Ed = Qd/(\varepsilon_0 A)$ :
> $$
> C = \frac{Q}{V} = \frac{\varepsilon_0 A}{d}
> $$

> [!example] Condensateur sphérique
> Champ $E(r)=Q/(4\pi\varepsilon_0 r^2)$ entre rayons $R_a<r<R_b$, potentiel $V(r)=\frac{Q}{4\pi\varepsilon_0}\left(\frac{1}{r}-\frac{1}{R_b}\right)+\dots$
> $$
> \Delta V = \frac{Q}{4\pi\varepsilon_0}\left(\frac{1}{R_a}-\frac{1}{R_b}\right) \Rightarrow
> C = 4\pi\varepsilon_0\frac{R_a R_b}{R_b-R_a}
> $$

> [!tip] Matrice de capacité
> Pour $N$ conducteurs on généralise en une **matrice de capacité** $C_{ij}$ (discutée plus loin dans le cours) : $Q_i = \sum_j C_{ij}V_j$. C'est le formalisme pour les systèmes multi-conducteurs.

---

# Partie II — Module 6 : Électrostatique 2

## 10. Matériaux diélectriques : les dipôles microscopiques

### 10.1 Structure moléculaire

> [!note] Les deux types de molécules
> - **Molécule polaire** (dipôle permanent) : barycentre des charges $\pm$ distincts même sans champ. Ex : $H_2O$ (géométrie coudée), $NH_3$.
> - **Molécule apolaire** (pas de dipôle permanent) : barycentres $\pm$ confondus en champ nul. Ex : $CO_2$ (linéaire symétrique), $CH_4$.
> - Les matériaux **diélectriques** sont composés de tels dipôles microscopiques ; les **matériaux magnétiques** (analogie) de dipôles magnétiques microscopiques.

### 10.2 Induction et alignement sous $\mathbf{E}$

Deux mécanismes de polarisation quand $\mathbf{E}\neq0$ :

1. **Molécules apolaires** → le champ **déforme** la distribution électronique, créant un **dipôle électrique induit** dans la direction de $\mathbf{E}$.
2. **Molécules polaires** → le champ **oriente** les dipôles permanents dans sa direction.

```
Champ nul (E=0)          Champ non nul (E) : dipôles induits/orientés
  apolaire :            apolaire :
    (+) (-)  → E       (--)⊕(--) → alignés
  polaire (aléatoire)   polaire :
    ↑  ↓  ↑             → → → → (alignés avec E)
```

> [!warning] L'agitation thermique s'oppose à l'alignement
> Le champ doit dominer l'énergie thermique : le paramètre clé est
> $$
> \frac{\text{Énergie potentielle électrique}}{\text{Énergie thermique}} = \frac{pE}{k_B T}
> $$
> Si $pE \ll k_B T$, l'orientation est faiblement « polluée » par le désordre thermique ($T$ élevé ⇒ moins d'alignement). C'est ce qui rend la polarisation **dépendante de la température** et **non linéaire** pour les molécules polaires.

## 11. Multipôles électriques

> [!note] Développement en multipôles
> Pour une distribution de charge localisée (charge totale $Q$, confinée dans une sphère de rayon $R$) vue depuis un point $|\mathbf{r}|\gg R$ :
> $$
> \frac{1}{|\mathbf{r}-\mathbf{r}'|} = \frac{1}{r}\left[1 - \mathbf{r}'\cdot\nabla\left(\frac1r\right)+\frac12 \sum_{ij}r_i' r_j' \frac{\partial^2}{\partial r_i\partial r_j}\!\left(\frac1r\right)+\dots\right]
> $$
> donc
> $$
> V(\mathbf{r}) = \frac{1}{4\pi\varepsilon_0}\left[\frac{Q}{r} + \frac{\mathbf{p}\cdot\hat{\mathbf{r}}}{r^2} + \frac12\sum_{ij}\frac{Q_{ij}}{r^3}\hat r_i\hat r_j + \dots\right]
> $$
> - **Monopôle** : $Q=\int\rho\,dV = \sum_\alpha q_\alpha$ (charge totale).
> - **Dipôle** : $\mathbf{p} = \int \mathbf{r}'\rho(\mathbf{r}')\,dV' = \sum_\alpha q_\alpha\mathbf{r}_\alpha$.
> - **Quadrupôle** : $Q_{ij} = \int(3r_i' r_j' - r'^2\delta_{ij})\rho\,dV'$.

> [!tip] Le dipôle domine dès que $Q=0$
> Le décrochage des multipôles est rapide : monopôle en $1/r$, dipôle en $1/r^2$, quadrupôle en $1/r^3$… Pour une distribution **neutre** ($Q=0$), le terme dominant est le **dipôle**. C'est la justification microscopique des [[Diélectriques]].

## 12. Potentiel et champ d'un dipôle électrique

### 12.1 Deux charges $\pm q$ séparées de $\mathbf{a}$, $|\mathbf{x}|\gg|\mathbf{a}|$

On définit le **moment dipolaire** $\mathbf{p}=q\mathbf{a}$ (pointant de $-q$ vers $+q$). Par superposition :

$$
V(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\left(\frac{q}{|\mathbf{x}-\mathbf{a}/2|}-\frac{q}{|\mathbf{x}+\mathbf{a}/2|}\right)
$$

En développant pour $x\gg a$ on trouve l'expression **axiomatiquement en coordonnées sphériques** :

$$
\boxed{V(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\frac{\mathbf{p}\cdot\hat{\mathbf{r}}}{r^2} = \frac{1}{4\pi\varepsilon_0}\frac{p\cos\theta}{r^2}}
$$

Puis $\mathbf{E}=-\nabla V$ en sphériques :

$$
E_r = -\frac{\partial V}{\partial r} = \frac{1}{4\pi\varepsilon_0}\frac{2p\cos\theta}{r^3},\quad
E_\theta = -\frac{1}{r}\frac{\partial V}{\partial\theta} = \frac{1}{4\pi\varepsilon_0}\frac{p\sin\theta}{r^3},\quad
E_\phi = 0
$$

Soit, en vecteur (expression valable en tout point de l'axe et au-delà) :

$$
\boxed{\mathbf{E}(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\frac{3(\mathbf{p}\cdot\hat{\mathbf{r}})\hat{\mathbf{r}}-\mathbf{p}}{r^3}}
$$

> [!note] Décrochage
> Le dipôle décroît en $V\propto 1/r^2$ et $E\propto 1/r^3$ — **plus vite** que la charge ponctuelle ($1/r$ et $1/r^2$). C'est une signature de la neutralité de la distribution à grande distance.

### 12.2 Flux & dépendance d'origine

- **Flux de $\mathbf{E}$ d'un dipôle** : $\oint_S \mathbf{E}\cdot d\mathbf{s} = 0$ (charge totale nulle — Gauss).
- **Origine des coordonnées** : si $Q=0$, $\mathbf{p}=\sum q_\alpha \mathbf{r}_\alpha$ est **indépendant de l'origine** ; si $Q\neq0$, $\mathbf{p}$ **dépend de l'origine** (car changer l'origine de $\mathbf{a}$ décale tous les $\mathbf{r}_\alpha$). Seule la charge totale $Q=0$ rend le dipôle bien défini intrinsèquement.

> [!warning] $\oint\mathbf{E}\cdot d\mathbf{s}=0$ n'implique pas $\mathbf{E}=0$
> Le flux nul sur une surface n'est pas le champ nul en tout point : un dipôle enfermé dans la surface donne un flux nul mais un champ non nul. (Le flux sur une surface fermée mesure les **sources** nettes, pas le champ local.)

## 13. Dipôle dans un champ externe $\mathbf{E}$ — force, couple, énergie

> [!note] Hypothèse « champ lentement variable »
> On restreint au cas où $\mathbf{E}$ varie lentement à l'échelle de la distribution : développement de Taylor à deux termes autour d'un point de référence de la distribution.

On obtient trois résultats majeurs (**déduction sans démonstration complète dans le cours, mais directement utilisables**) :

**Force** (sur une distribution neutre, $Q=0$) :
$$
\mathbf{F} = (\mathbf{p}\cdot\nabla)\mathbf{E}
$$
*Intuition* : dans un **champ uniforme**, $\mathbf{F}=(\mathbf{p}\cdot\nabla)\mathbf{E}=0$ (un dipôle ne translate pas dans un champ uniforme ; il s'alligne seulement).

**Couple** (par rapport au centre du dipôle) :
$$
\boldsymbol{\tau} = \mathbf{p}\times\mathbf{E}
$$
Le couple tend à **aligner $\mathbf{p}$ sur $\mathbf{E}$**.

**Énergie potentielle** :
$$
\boxed{U_E = -\mathbf{p}\cdot\mathbf{E} = -pE\cos\theta}
$$
Le minimum d'énergie est obtenu pour $\mathbf{p}\parallel\mathbf{E}$ (aligné) ; le maximum pour $\mathbf{p}\perp$…, position instable en $\mathbf{p}\parallel-\mathbf{E}$.

> [!tip] Force vs couple — le piège fréquent
> Dans un champ **homogène**, un dipôle **ne subit pas de force nette** (les forces $+q\mathbf{E}$ et $-q\mathbf{E}$ s'annulent : $F_+ + F_- = q\mathbf{E} - q\mathbf{E}=0$) mais un **couple** $\mathbf{p}\times\mathbf{E}$. Une **force** n'apparaît que dans un champ **non uniforme**, via $(\mathbf{p}\cdot\nabla)\mathbf{E}$. C'est ainsi qu'un diélectrique est **attiré** vers les régions de champ fort.

### Deux charges dans un champ uniforme — exemple

Le couple sur deux charges $\pm q$ placées à $\pm\mathbf{a}/2$ : $\boldsymbol{\tau}=\mathbf{r}_+\times\mathbf{F}_+ + \mathbf{r}_-\times\mathbf{F}_- = (\mathbf{a}/2)\times(q\mathbf{E}) + (-\mathbf{a}/2)\times(-q\mathbf{E}) = \mathbf{a}\times q\mathbf{E} = \mathbf{p}\times\mathbf{E}$.

## 14. Susceptibilité, permittivité, constante diélectrique

### 14.1 Les relations constitutives

Dans un diélectrique, on définit la **polarisation** $\mathbf{P}$ (moment dipolaire par unité de volume), et le champ de **déplacement** $\mathbf{D}$ :

$$
\boxed{\mathbf{D} = \varepsilon_0\mathbf{E} + \mathbf{P}}
$$

Pour un **matériau linéaire**, on a de plus :

$$
\mathbf{P} = \varepsilon_0\chi_e \mathbf{E}
$$
où $\chi_e$ est la **susceptibilité électrique** (sans dimension). On en déduit :

$$
\mathbf{D} = \varepsilon_0(1+\chi_e)\mathbf{E} = \varepsilon_0\varepsilon_r\mathbf{E} = \varepsilon\mathbf{E}
$$

avec la **permittivité** $\varepsilon=\varepsilon_0\varepsilon_r$, et la **constante diélectrique relative** :

$$
\varepsilon_r = 1+\chi_e
$$

> [!note] Signe de $\chi_e$ vs ambiance magnétique (analogie)
> - Diélectriques : $\chi_e > 0$ toujours (le champ **réduit** le champ total interne).
> - Magnétiques : $\chi_m>0$ (para/ferro), $\chi_m<0$ (dia) — les deux signes existent.

> [!warning] Matériaux linéaires seulement
> Tout ce cadre (§14-15) suppose $\mathbf{P}\propto\mathbf{E}$ (réponse **linéaire**). Pour les milieux polaires à fort champ, ou non linéaires, ces relations ne tiennent plus (énergie et forces perdent leur sens simple, voir §19).

### 14.2 Valeurs typiques de $\varepsilon_r$ (à 300 K)

| Matériau | $\varepsilon_r$ |
|---|---|
| Vide | $1$ |
| Air | $1.00054$ |
| Plexiglas | $3.5$ |
| Verre | $3$ – $10$ |
| Quartz | $4.5$ |
| $H_2O$ | $80$ |

## 15. Champ électrique dans un isolant diélectrique

### 15.1 Équations pour $\mathbf{E}$ et $\mathbf{D}$ ; charges liées

Les équations de Maxwell en présence de matière :

$$
\nabla\cdot\mathbf{E} = \frac{\rho_{\rm tot}}{\varepsilon_0} = \frac{\rho_f+\rho_b}{\varepsilon_0}, \qquad
\nabla\cdot\mathbf{D} = \rho_f
$$

où $\rho_f$ = charges **libres**, $\rho_b$ = charges **liées** (de polarisation). À la surface, la densité de charge **liée** est :

$$
\boxed{\sigma_b = \mathbf{P}\cdot\hat{\mathbf{n}} = \varepsilon_0(\varepsilon_r-1)\,\mathbf{E}\cdot\hat{\mathbf{n}} = \varepsilon_0\chi_e\,\mathbf{E}\cdot\hat{\mathbf{n}}}
$$

> [!note] Pourquoi $D$ est-il plus commode ?
> $\mathbf{D}$ n'« voit » que les charges **libres** qui sont **imposées** (ex. plaques d'un condensateur), alors que $\mathbf{E}$ « voit » aussi les charges liées induites dans le matériau — qui sont souvent inconnues a priori. Dans beaucoup de géométries à symétrie, on calcule d'abord $\mathbf{D}$ depuis $\rho_f$ par Gauss, puis $\mathbf{E}=\mathbf{D}/(\varepsilon_0\varepsilon_r)$.

### 15.2 Exemples : condensateur à faces parallèles

#### (a) Plaques métalliques infinies dans le **vide** ($\varepsilon_r=1$)

$$
\oint \mathbf{E}\cdot d\mathbf{s} = \frac{1}{\varepsilon_0}\int\rho\,dV \Rightarrow E = \frac{\sigma}{\varepsilon_0}
$$

#### (b) Avec un **diélectrique** ($\varepsilon_r$) — par $\mathbf{E}$

En incluant les charges liées $\sigma_b$ :

$$
E = \frac{\sigma-\sigma_b}{\varepsilon_0} = \frac{\sigma-\varepsilon_0(\varepsilon_r-1)E}{\varepsilon_0}
\;\Longrightarrow\;\boxed{E = \frac{\sigma}{\varepsilon_0 \varepsilon_r}}
$$

#### (c) Avec un **diélectrique** — par $\mathbf{D}$ (chemin plus simple)

Par Gauss pour $\mathbf{D}$, en ne comptant que les charges libres $\sigma$ :

$$
D = \sigma \;\Longrightarrow\; \mathbf{E} = \frac{\mathbf{D}}{\varepsilon_0\varepsilon_r} = \frac{\sigma}{\varepsilon_0\varepsilon_r}
$$

> [!example] Conclusion Physique majeure
> $$
> E_{\text{dans le diélectrique}} = \frac{E_{\text{dans le vide}}}{\varepsilon_r}
> $$
> La polarisation crée des charges liées qui **écrantent** le champ : le champ interne est **réduit d'un facteur $\varepsilon_r$** par rapport au vide.

### 15.3 Écrantage du champ dans un diélectrique (charge ponctuelle)

Pour une charge ponctuelle $q$ plongée dans un diélectrique infini de constante $\varepsilon_r$, Gauss sur $\mathbf{D}$ (charges libres $q$) donne :

$$
\oint \mathbf{D}\cdot d\mathbf{s} = q \Rightarrow 4\pi r^2 D = q \Rightarrow
\mathbf{D} = \frac{q}{4\pi r^2}\hat{\mathbf{r}}, \qquad
\mathbf{E} = \frac{1}{\varepsilon_0\varepsilon_r}\frac{q}{4\pi r^2}\hat{\mathbf{r}}
$$

Le champ est donc **réduit** (écranté) par $\varepsilon_r$. La différence avec le vide est… le dipôle de polarisation induit.

### 15.4 Sphère diélectrique traversée (ou chargée) — champ de part et d'autre d'un interface

Condition de passage à un interface diélectrique (argument de Gauss ) :

$$
\varepsilon_r E_{\text{dans}} = \varepsilon_{\rm out} E_{\text{out}} \quad \text{(composantes normales de } \mathbf{D}\text{)}, \qquad
E_{\parallel,\text{dans}} = E_{\parallel,\text{out}}
$$

(Résultat général : $D_n$ continue s'il n'y a pas de charge libre de surface ; la composante tangentielle de $E$ est continue — pas de discontinuité de curl.)

> [!tip] Sphère dans un champ uniforme
> Une sphère diélectrique placée dans un champ homogène **distord** le champ alentour : le champ se concentre hors de la sphère et est réduit à l'intérieur (d'autant plus que $\varepsilon_r$ est grand). Le calcul analytique est faisable avec une modélisation adaptée (voir Série 6).

## 16. Énergie potentielle électrostatique

### 16.1 Énergie d'une charge dans un champ stationnaire

Déplaçons quasi-statiquement une charge $q$ de $\mathbf{r}_A$ à $\mathbf{r}_B$ contre la force électrique $q\mathbf{E}$. Travail fourni :

$$
W = \int_{\mathbf{r}_A}^{\mathbf{r}_B} \mathbf{F}_{\rm ext}\cdot d\boldsymbol{\ell} = -\int \mathbf{F}_E\cdot d\boldsymbol{\ell} = -q\int \mathbf{E}\cdot d\boldsymbol{\ell} = -q(V(\mathbf{r}_B)-V(\mathbf{r}_A)) = U(\mathbf{r}_B)-U(\mathbf{r}_A)
$$

D'où l'**énergie potentielle électrostatique** :

$$
\boxed{U_E(\mathbf{r}) = qV(\mathbf{r}) \qquad [\text{unités : } \text{C·V}=\text{J}]}
$$

> [!tip] Analogie gravitationnelle & unités commodes
> Une charge dans un champ $\mathbf{E}$ possède une énergie potentielle parce que le champ exerce une force sur elle : il a fallu du travail pour l'y amener — exactement comme une masse dans le champ gravitationnel.
> **Volts & électronvolts** : $[\text{V}]=\text{V}$, $[q]=\text{C}$, $[W]=[U_E]=\text{J}$ ; et $1\,\text{eV} = 1.6\times10^{-19}\,\text{C·V} = 1.6\times10^{-19}\,\text{J}$.

### 16.2 Énergie d'une charge $q$ dans le champ d'une charge ponctuelle $Q$

Potentiel de la charge source :

$$
V(r) = \frac{1}{4\pi\varepsilon_0}\frac{Q}{r}\ (\text{avec } V(\infty)=0)
\;\Longrightarrow\;
\boxed{U_E(r) = qV(r) = \frac{1}{4\pi\varepsilon_0}\frac{qQ}{r}}
$$

Signes : $Q>0,q>0$ ⇒ répulsion ⇒ énergie positive ; $Q<0,q>0$ ⇒ attraction ⇒ énergie négative (système lié).

### 16.3 Assembler un système de $N$ charges ponctuelles

Par définition, $U_E$ d'un assemblage = **travail total** pour amener les charges depuis l'infini (dispersées) jusqu'à leur position, de façon quasi-statique (aucun effet dissipatif).

- 1ère charge : $W_1=0$ (champ nul partout — une charge ne s'exerce pas de force sur elle-même). $U_{E,1}=0$.
- 2ème : $W_2 = q_2(V_2 - V(\infty)) = \frac{1}{4\pi\varepsilon_0}\frac{q_1 q_2}{r_{12}}$.
- 3ème : $W_3 = q_3\left(V_{1,2}\right) = \frac{1}{4\pi\varepsilon_0}\left(\frac{q_1 q_3}{r_{13}}+\frac{q_2 q_3}{r_{23}}\right)$.

En sommant :

$$
\boxed{U_E = \frac{1}{2}\sum_{i}\sum_{j\neq i}\frac{1}{4\pi\varepsilon_0}\frac{q_i q_j}{|\mathbf{r}_i-\mathbf{r}_j|} = \frac{1}{2}\sum_i q_i V_i}
$$

où $V_i$ est le potentiel dû à **toutes les autres** charges. Pour une distribution continue :

$$
U_E = \frac12\int_V \rho(\mathbf{r}) V(\mathbf{r})\,dV
$$

> [!warning] Le facteur $1/2$ et le piège de l'auto-énergie
> Dans la double somme, les termes $i=j$ doivent être **omis** — ce sont des « auto-énergies infinies » non physiques (énergie d'une charge ponctuelle avec elle-même). Le facteur $1/2$ ne survient que parce qu'on comptait chaque paire deux fois en sommant sur tous les $i\neq j$. Pour une distribution continue, le « défaut » disparaît : la charge au point $\mathbf{r}$ est infinitésimale, sa contribution au potentiel en $\mathbf{r}$ est nulle.

### 16.4 Densité d'énergie du champ

En utilisant $\rho=\varepsilon_0\nabla\cdot\mathbf{E}$ et le théorème de la divergence (sur un volume très grand, le terme de bord s'annule) :

$$
U_E = \frac12\int_V \rho V\,dV = \frac{\varepsilon_0}{2}\int_\Omega V\,\nabla\cdot\mathbf{E}\,dV = \frac{\varepsilon_0}{2}\int_V |\mathbf{E}|^2\,dV
$$

$$
\boxed{U_E = \int_V u_E\,dV, \qquad u_E = \frac{\varepsilon_0 E^2}{2} \equiv \text{densité d'énergie électrostatique}}
$$

En présence de diélectrique linéaire, on généralise :

$$
u_E = \frac12\,\mathbf{E}\cdot\mathbf{D} = \frac12\,\varepsilon_0\varepsilon_r E^2
$$

> [!warning] Incohérence apparente (fréquemment piégée)
> $U_E=\frac12\int\rho V\,dV$ peut être **négatif** (systèmes de charges signes opposés), tandis que $u_E=\frac12\varepsilon_0E^2$ est **toujours positive**. Pas de contradiction : les deux sont corrects mais ne représentent **pas la même énergie** :
> - $\frac12\sum q_iV_i$ exclut l'auto-énergie (pose des charges ponctuelles « prêtes à l'emploi » qu'on déplace) → peut être négatif, adapté aux charges ponctuelles.
> - $\frac12\int\varepsilon_0E^2dV$ inclut l'énergie de **fabrication** des distributions (il faut de l'énergie pour concentrer la charge) → toujours positive.
> Pour une charge ponctuelle isolée, $\frac12\int\varepsilon_0E^2dV$ diverge (infini) ; on préfère donc $\frac12\sum q_iV_i$ car les charges (électrons) sont données, on ne les assemble pas.

### 16.5 Énergie dans un diélectrique — deux interprétations

Pour des diélectriques, l'énergie totale peut être vue de deux façons :

1. **Apporter toutes les charges (libres + liées) une à une et les coller** : le travail de polarisation (étirement/torsion des molécules) **n'est pas** inclus. ⇒ $U_E=\frac12\int\varepsilon_0\varepsilon_r E^2 dV$.
2. **Apporter les charges libres, le diélectrique répond seul** : le travail de polarisation **est inclus**. ⇒ $U_E=\frac12\int\mathbf{E}\cdot\mathbf{D}\,dV$.

> [!note] Condition de linéarité
> Les formules $U_E=\frac12\int\rho V dV$ et $U_E=\frac12\int\mathbf{E}\cdot\mathbf{D}\,dV$ ne sont valables que si le **matériau est linéaire** ($\mathbf{D}=\varepsilon\mathbf{E}$). Pour les systèmes non linéaires ou dissipatifs, l'énergie potentielle **perd son sens** : le travail dépend du chemin, pas seulement de l'état final.

## 17. Exemples de calcul d'énergie électrostatique

### 17.1 Sphère isolante uniformément chargée, $\varepsilon_r=1$

Champ $E(r)=\frac{Q r}{4\pi\varepsilon_0 R^3}\ (r<R)$, $=\frac{Q}{4\pi\varepsilon_0 r^2}\ (r>R)$ :

$$
U_E = \int\frac{\varepsilon_0 E^2}{2}dV = \frac{3Q^2}{20\pi\varepsilon_0 R}=\frac35\frac{Q^2}{4\pi\varepsilon_0 R}
$$

### 17.2 Sphère isolante, $\varepsilon_r>1$

Le même calcul avec $\mathbf{E}=\mathbf{D}/(\varepsilon_0\varepsilon_r)$ dans le matériau donne une énergie contenant l'énergie de polarisation, **plus grande** : $U_E^*>U_E$. La différence $U_E^*-\frac12\int\varepsilon_0E^2$ = énergie investie dans la **déformation des molécules** (polarisation).

### 17.3 Distribution sur sphère conductrice — approche incrémentale

En déposant des charges une à une : $dW = V\,dq = \frac{q}{4\pi\varepsilon_0 R}dq$, donc

$$
W = \int_0^Q \frac{q}{4\pi\varepsilon_0 R}dq = \frac{Q^2}{8\pi\varepsilon_0 R} = \frac12 \frac{Q^2}{C} = \frac12 QV
$$

(ou directement $U_E=\int \frac12\varepsilon_0E^2 dV = Q^2/(8\pi\varepsilon_0 R)$.)

### 17.4 Système de $N$ conducteurs

$$
U_E = \frac12\sum_{i=1}^N Q_i V_i = \frac12\sum_{ij} C_{ij}V_i V_j
$$

### 17.5 Condensateur avec diélectrique — expressions équivalentes

Dans le diélectrique $E=\sigma/(\varepsilon_0\varepsilon_r)$, $D=\sigma$ :

$$
U_E = \frac12\int \mathbf{E}\cdot\mathbf{D}\,dV = \frac12\varepsilon_0\varepsilon_r E^2 (Ad) = \frac12\frac{Q^2}{C} = \frac12 CV^2 = \frac12 QV
$$

> [!example] Les trois formes équivalentes (à connaître)
> $$
> U_E = \frac12\frac{Q^2}{C} = \frac12 CV^2 = \frac12 QV
> $$

## 18. Forces sur les plaques et sur le diélectrique

### 18.1 Force sur les plaques métalliques d'un condensateur

Le condensateur chargé **et isolé** ($Q=\text{const}$) : on déplace la plaque de $dx$, le travail externe modifie l'énergie $U_E=Q^2/(2C)$ :

$$
dU_E = F\,dx \Rightarrow F = -\frac{dU_E}{dx}\Big|_{Q} = -\frac{Q^2}{2C^2}\frac{dC}{dx}
$$

Avec $C=\varepsilon_0\varepsilon_r A/x$ ($x$ = distance entre plaques), $\frac{dC}{dx} = -C/x$ :

$$
F = \frac{Q^2}{2C x} = \frac12\varepsilon_0\varepsilon_r A\frac{V^2}{x^2} \quad (\text{vers l'intérieur, } -x)
$$

**Cas connecté à une source ($V=\text{const}$)** : il faut aussi compter le travail fourni par la source ($V\,dQ$), ce qui **double** formellement mais redonne la **même force** :

> [!tip] Résultat universel
> $$
> F = \frac{1}{2}\varepsilon_0\varepsilon_r A \frac{V^2}{x^2} = \frac{Q^2}{2\varepsilon_0\varepsilon_r A}
> $$
> La force sur la plaque métallique **ne dépend pas** de la manière dont on maintient $Q$ ou $V$ constant — c'est une propriété du système, et elle est **toujours attractive** (vers l'intérieur du condensateur).

### 18.2 Force sur le diélectrique partiellement inséré

Condensateur à plaques de surface $A = \ell w$, diélectrique inséré sur une longueur $x$, construit en deux blocs (partie vide + partie diélectrique) :

$$
C(x) = \varepsilon_0\frac{w x}{d} + \varepsilon_0\varepsilon_r\frac{w(\ell-x)}{d} = \frac{\varepsilon_0 w}{d}\big(\varepsilon_r \ell - (\varepsilon_r-1)x\big)
$$

**Cas $Q$ const** : $F = -\frac{dU_E}{dx}\big|_Q = -\frac{Q^2}{2 C^2(x)}\frac{dC}{dx}$, avec $\frac{dC}{dx} = -\varepsilon_0 w(\varepsilon_r-1)/d<0$, d'où :

$$
F = \frac{Q^2(\varepsilon_r-1)\varepsilon_0 w}{2d\,C^2(x)} \ (> 0, \text{vers l'intérieur})
$$

**Cas $V$ const** : le calcul avec travail de la source redonne la **même force** :

$$
F = \frac12 V^2 \frac{dC}{dx}\Big|_{|V|} = -\frac12 V^2\frac{\varepsilon_0 w(\varepsilon_r-1)}{d} \quad (\text{signe : attire le diélectrique vers l'intérieur})
$$

> [!example] Conclusions physiques
> (1) **Les matériaux diélectriques sont attirés** vers les régions de champ fort — par **orientation des dipôles** (polarisation). Les conducteurs y sont aussi attirés, mais par **redistribution des charges**.
> (2) Si le champ était **parfaitement homogène**, il n'y aurait **aucune force** sur le diélectrique. La force provient du **champ non homogène** dans la **région de bords** (fringing).
> (3) Dans la réalité, ajouter le poids : $F_{\rm me,tot} = F_{\rm me} + mg$.

### 18.3 Force — couple sur un dipôle : récapitulatif

| Grandeur | Expression | Régime |
|---|---|---|
| Force | $\mathbf{F}=(\mathbf{p}\cdot\nabla)\mathbf{E}$ | nul si champ uniforme |
| Couple | $\boldsymbol{\tau}=\mathbf{p}\times\mathbf{E}$ | aligne $\mathbf{p}$ sur $\mathbf{E}$ |
| Énergie | $U_E=-\mathbf{p}\cdot\mathbf{E}$ | $\min$ si $\mathbf{p}\|\mathbf{E}$ |

## 19. Courant électrique

> [!note] Définition
> Le **courant** est le flux de charge à travers une surface $A$ :
> $$
> I = \frac{dQ}{dt} = nqv A, \qquad \mathbf{J}=nq\mathbf{v}_d,\qquad I=\int_A \mathbf{J}\cdot d\mathbf{s}
> $$
> . Unités : $[I]=\text{A}=\text{C/s}$ ; $[\mathbf{J}]=\text{A/m}^2$. $q$ = charge mobile, $n$ = densité de porteurs $[\text{m}^{-3}]$, $\mathbf{v}_d$ = **vitesse de dérive**.

> [!example] Ordres de grandeur
> - 1 A = 1 C/s ⇒ environ $6\times10^{18}$ électrons/seconde ($e\approx1.6\times10^{-19}\,\text{C}$).
> - Dans un fil de cuivre ($n\approx8.5\times10^{28}\,\text{el/m}^3$, section $1\,\text{mm}^2$, $I=10\,\text{A}$) : $J=I/A\approx10^7\,\text{A/m}^2$, $v_d = J/(ne)\approx 1\,\text{mm/s}$ — **extrêmement lent**.

**Conservation de la charge** :

$$
\frac{\partial\rho}{\partial t} + \nabla\cdot\mathbf{J} = 0 , \qquad \text{stationnaire : } \nabla\cdot\mathbf{J}=0
$$

> [!warning] Statique ≠ stationnaire
> Un courant **stationnaire** ($\partial\mathbf{J}/\partial t=0$) implique $\nabla\cdot\mathbf{J}=0$ mais **présente quand même** $\mathbf{E}\neq0$ dans le conducteur (champ qui pousse les charges). Ce n'est **pas** un régime électrostatique : charges en dérive, pas en équilibre. (Rappels : conducteur électrostatique ⇒ $\mathbf{E}=0$, $\mathbf{J}=0$.)

## 20. Loi d'Ohm — modèle de Drude

### 20.1 Modèle de Drude (dérivation microscopique)

Électron libre, entre deux collisions avec les ions fixes : $\mathbf{F}=q\mathbf{E}=m\mathbf{a}\Rightarrow \mathbf{v}=\mathbf{v}(0)+\frac{q}{m}\mathbf{E}t$. En moyennant sur l'ensemble (vitesse initiale aléatoire $\langle\mathbf{v}(0)\rangle=0$) sur un temps moyen $\tau$ entre collisions :

$$
\boxed{\mathbf{v}_d = \frac{q}{m}\tau\,\mathbf{E}}
$$

La **collision** fournit une force de « frottement visqueux » : la vitesse de dérive atteint une valeur limite proportionnelle à $\mathbf{E}$. En injectant dans $\mathbf{J}=nq\mathbf{v}_d$ :

$$
\mathbf{J} = \frac{nq^2\tau}{m}\mathbf{E}
$$

### 20.2 Conductivité, résistivité — loi d'Ohm locale

$$
\boxed{\mathbf{J} = \sigma\,\mathbf{E}} \quad (\text{loi d'Ohm locale})
$$

avec

$$
\sigma = \frac{nq^2\tau}{m}\;[\text{S/m}], \qquad \rho = \frac{1}{\sigma}=\frac{m}{nq^2\tau}\;[\Omega\cdot\text{m}]
$$

> [!warning] Piège de notation (très fréquent à l'examen)
> Ne pas confondre :
> - $\rho$ **résistivité** ($\Omega\cdot\text{m}$) et $\rho$ **densité volumique de charge** ($\text{C/m}^3$) ;
> - $\sigma$ **conductivité** ($\text{S/m}$) et $\sigma$ **densité surfacique de charge** ($\text{C/m}^2$).

### 20.3 Loi d'Ohm globale

Pour un conducteur homogène de longueur $\ell$, section $A$ : $\mathbf{J}=\sigma\mathbf{E}$ avec $\mathbf{E}=V/\ell$ :

$$
I = JA = \sigma E A = \sigma\frac{V}{\ell}A = \frac{V}{R}, \qquad R = \frac{\ell}{\sigma A} = \rho\frac{\ell}{A}
$$

$$
\boxed{V = RI, \qquad R = \rho\frac{\ell}{A}}
$$

### 20.4 Quelques chiffres de dérive / agitation

- Vitesse d'agitation thermique à 300 K : $v_{\rm th}\approx10^5\,\text{m/s}$ (énorme !) ; le **libre parcours moyen** est légèrement supérieur à la distance interatomique (~$10^{-9}\,\text{m}$) ⇒ $\tau\sim10^{-14}\,\text{s}$.
- Vitesse de dérive typique : $v_d\sim$ **mm/s** — d'où $\langle v\rangle=0$ mais $\langle v^2\rangle\neq0$.

### 20.5 Limites de la loi d'Ohm

> [!warning] Loi d'Ohm ≠ conséquence de Maxwell
> La loi d'Ohm est le résultat de la **phénoménologie du transport** (Drude), **pas** une conséquence mathématique des équations de Maxwell + Lorentz. Elle est valide :
> - dans les **métaux** (généralement) ;
> - dans les semi-conducteurs, avec nuances (diode/pn : **non valide**).
> En présence de champ magnétique, $\mathbf{J}$ devient un tenseur (effet Hall) : $J_i = \sum_j\sigma_{ij}E_j$.

### 20.6 Résistivité vs température

> [!tip] La distinction basse / haute température
> - **Basse température** (< ~20 K) : la résistance vient des collisions avec les **impuretés** (défauts) — pratiquement constante.
> - **Haute température** (> ~20 K) : la résistance vient des collisions avec les **ions du réseau** (vibrations, phonons) — **augmente avec $T$**.
> Les **supraconducteurs** (ex : Hg sous ~4 K) présentent $R\to0$ : le graphique métal/supraconducteur montre une chute brutale en dessous d'une température critique.

## 21. Équations de Poisson et de Laplace

### 21.1 Établissement

En statique, $\mathbf{E}=-\nabla V$ et $\nabla\cdot\mathbf{E}=\rho/\varepsilon_0$ donnent :

$$
\boxed{\nabla^2 V = -\frac{\rho}{\varepsilon_0}} \quad (\text{Poisson}), \qquad
\boxed{\nabla^2 V = 0} \quad (\text{Laplace, si } \rho=0)
$$

> [!note] Quand les utiliser
> Si $\rho$ est **partout** connue, $V=\frac{1}{4\pi\varepsilon_0}\int\rho/|\mathbf{r}-\mathbf{r}'|dV'$ suffit — Poisson/Laplace **inutiles**. En revanche, dans les **problèmes de valeur limite** (région bornée, $\rho$ inconnue en distribution mais potentiel ou champ connu sur les frontières), Poisson/Laplace deviennent l'outil central.

### 21.2 Conditions aux limites — problèmes bien posés

| Type | Spécification |
|---|---|
| **Dirichlet** | $V$ imposé sur toute la surface fermée |
| **Neumann** | $\partial V/\partial n$ (i.e. $\mathbf{E}$ normal) imposé sur toute la surface |

### 21.3 Théorèmes d'unicité (à citer en examen)

1. **Laplace** : si $V$ donné sur $S$, la solution dans $\Omega$ est **unique**.
2. **Poisson** : si $V$ donné sur $S$ **et** $\rho$ donné dans $\Omega$, la solution est **unique**.
3. Volume bordé par des conducteurs, $\rho$ spécifiée : champ **unique** si la charge totale de chaque conducteur est donnée.
4. Si $\rho=0$ dans $\Omega$, $V$ **n'a ni maxima ni minima** à l'intérieur (les extrêmes sont sur la frontière).
5. Si $\rho=0$ dans $\Omega$, $V$ au centre d'une sphère = **moyenne** de $V$ sur la sphère (propriété de moyenne).

## 22. Méthode des images

> [!tip] L'idée
> Pour des conditions aux limites données, la solution de Poisson est **unique**. On peut donc remplacer un **problème difficile** (conducteur + charge) par un **problème équivalent** (charges images dans le vide) qui impose les **mêmes conditions aux limites**, tant qu'on ne s'intéresse pas à l'intérieur du conducteur.

### 22.1 Charge $q$ au-dessus d'un plan conducteur mis à la terre

BC : $V(x,y,0)=0$ sur le plan ; $V\to0$ loin. Problème équivalent : la charge **image** $-q$ placée symétriquement de l'autre côté du plan reproduit exactement $V=0$ sur le plan.

**Potentiel total dans le demi-espace** :

$$
V_{\rm tot}(\mathbf{x}) = \frac{1}{4\pi\varepsilon_0}\left[\frac{q}{\sqrt{x^2+(z-d)^2}} - \frac{q}{\sqrt{x^2+(z+d)^2}}\right]
$$

(aussitôt : $z=0\Rightarrow V=0$ ✓)

**Force sur $q$** (le plan attire) — soit par la force entre $q$ et $-q$ à distance $2d$, soit par $F=qE$ du champ image :

$$
\boxed{F = -\frac{1}{4\pi\varepsilon_0}\frac{q^2}{4d^2}\hat{\mathbf{z}}}
$$

### 22.2 Charge $q$ à distance $a$ du centre d'une sphère conductrice mise à la terre (rayon $R$)

Image : charge $q' = -\frac{R}{a}q$ située à $a' = \frac{R^2}{a}$ du centre.

$$
V(\mathbf{r}) = \frac{1}{4\pi\varepsilon_0}\left(\frac{q}{|\mathbf{r}-\mathbf{a}|} + \frac{q'}{|\mathbf{r}-\mathbf{a}'|}\right), \qquad
q'=-\frac{R}{a}q,\quad a'=\frac{R^2}{a}
$$

> [!warning] Limite de la méthode
> La configuration « équivalente » (position et valeur de l'image) peut être **très difficile à trouver** dans les géométries générales. La méthode des images n'est pratique qu'en symétrie simple (plan, sphère, cylindre).

## 23. Applications en microtechnique (microtechnique appliquée)

> [!example] Électrostatique au service de la micro-ingénierie
> Les principes ci-dessus sous-tendent des dispositifs réels :
> - **Écrans tactiles** capacitifs (détection de variation de capacité au toucher).
> - **Moteurs piézo-électriques** pour le positionnement micro/nanométrique, avec **capteurs de position capacitifs** (1/2/3 axes).
> - **Capteurs d'empreintes digitales** capacitifs (mesure du contraste diélectrique du doigt).
> - **Accéléromètres & gyromètres** MEMS capacitifs (déformation différentielle de peignes interdigités → variation de $C$).

---

# Résumé synthétique des formules-clés

| Concept                 | Formule                                                                                                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Champ (sommation)       | $\mathbf{E}(\mathbf{x})=\frac{1}{4\pi\varepsilon_0}\int\rho\frac{\mathbf{x}-\mathbf{x}'}{\|\mathbf{x}-\mathbf{x}'\|^3}dV'$ | |
| Potentiel               | $V(\mathbf{x})=\frac{1}{4\pi\varepsilon_0}\int\frac{\rho(\mathbf{x}')}{\|\mathbf{x}-\mathbf{x}'\|}dV'$   |
| Relation $E$–$V$        | $\mathbf{E}=-\nabla V$ ; $\nabla^2V=-\rho/\varepsilon_0$                                                                                                                          |
| Loi de Gauss            | $\oint_S\mathbf{E}\cdot d\mathbf{s}=Q_{\rm enc}/\varepsilon_0$ ; $\nabla\cdot\mathbf{E}=\rho/\varepsilon_0$                                                                       |
| Loi de Coulomb          | $\mathbf{F}=\frac{1}{4\pi\varepsilon_0}\frac{q_1q_2}{r^2}\hat{\mathbf{r}}$ ; $\varepsilon_0\approx8.85\times10^{-12}$F/m                                                          |
| Fil infini              | $E=\lambda/(2\pi\varepsilon_0 r)$                                                                                                                                                 |
| Plan isolant            | $E=\sigma/(2\varepsilon_0)$                                                                                                                                                       |
| Sphère conductrice      | $E=0\ (r<R)$, $E=Q/(4\pi\varepsilon_0r^2)\ (r>R)$                                                                                                                                 |
| Conducteur parfait      | $\mathbf{E}=0$, $\rho=0$ ; $V=\text{const}$ ; $E_{\rm surf}=\sigma/\varepsilon_0$                                                                                                 |
| Capacité                | $C=Q/V$ ; faces parallèles $C=\varepsilon_0 A/d$ ; sphère $C=4\pi\varepsilon_0 r$                                                                                                 |
| Dipôle                  | $V=\frac{p\cos\theta}{4\pi\varepsilon_0 r^2}$, $E\propto 1/r^3$ ; $U=-\mathbf{p}\cdot\mathbf{E}$, $\boldsymbol\tau=\mathbf{p}\times\mathbf{E}$                                    |
| Relations constitutives | $\mathbf{D}=\varepsilon_0\mathbf{E}+\mathbf{P}=\varepsilon_0\varepsilon_r\mathbf{E}$ ; $\varepsilon_r=1+\chi_e$                                                                   |
| Écrantage               | $E_{\rm diel}=E_{\rm vide}/\varepsilon_r$ ; $\sigma_b=\mathbf{P}\cdot\hat{\mathbf{n}}$                                                                                            |
| Énergie du champ        | $u_E=\frac12\varepsilon_0E^2$ ; condensateur $U=\frac12\frac{Q^2}{C}=\frac12CV^2$                                                                                                 |
| Courant / Ohm           | $I=\int\mathbf{J}\cdot d\mathbf{s}$ ; $\mathbf{J}=\sigma\mathbf{E}$ ; $V=RI$, $R=\rho\ell/A$ ; $\sigma=nq^2\tau/m$                                                                |
| Poisson/Laplace         | $\nabla^2V=-\rho/\varepsilon_0$, $\nabla^2V=0$                                                                                                                                    |

> [!note] Chemin d'apprentissage conseillé
> 1. Maîtriser le couple $\mathbf{E}=-\nabla V$ + Gauss.
> 2. Connaître par cœur les 4 résultats de symétrie (fil, plan, sphère, coquille).
> 3. Comprendre le passage charges libres/liées → $\mathbf{D}$ pour les diélectriques.
> 4. Traiter l'énergie par densité $u=\frac12\varepsilon_0E^2$ et $U=\frac12CV^2$.
> 5. Reconnaître Poisson-Laplace en problème de valeur limite et savoir évoquer la méthode des images.

---

# Concepts liés (wikilinks Obsidian)
[[Loi de Gauss]] · [[Potentiel électrique]] · [[Champ électrique]] · [[Conducteurs]] · [[Capacité]] · [[Dipôle électrique]] · [[Diélectriques]] · [[Polarisation]] · [[Déplacement électrique]] · [[Énergie électrostatique]] · [[Courant électrique]] · [[Loi d'Ohm]] · [[Modèle de Drude]] · [[Équations de Maxwell]] · [[Poisson et Laplace]] · [[Méthode des images]] · [[Force de Coulomb]] · [[Condensateur]]