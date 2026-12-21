---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-21
updated: 2026-12-21
chapters: [4]
source: ["Analyse_Avancée_Pour_Ingénieurs_----_(I_Analyse_vectorielle).pdf"]
tags: [green, circulation, flux, divergence-plan, aire, identites-de-green, laplacien]
---

# 04 — Théorème de Green

> [!info] Scope
> Chapitre 4 du livre (pp. 39-52) : domaines réguliers du plan et orientation positive du bord, Théorème de Green (Thm 4.2), théorème de la divergence dans le plan (Cor. 4.3), calcul d'aires par intégrale curviligne (Cor. 4.4), identités de Green (Ex. 4.7, hors énoncé mais très utiles).
> Examen : calcul d'une intégrale de ligne fermée via une intégrale double (et inversement), orientation correcte du bord (avec trous), aire par $\frac12\oint(x\,dy-y\,dx)$, flux sortant $=\iint\operatorname{div}$. Les identités de Green et l'unicité du problème de Dirichlet sont des applications à connaître au moins en lecture.
> Prérequis : [[01_Operateurs_Differentiels]], [[02_Integrales_Curvilignes]], [[03_Champs_Derivant_Potentiel]], [[08_Appendice_Topologie_Courbes_Surfaces]] (normale extérieure, orientation).

## Intuition

> [!tip] Le théorème en une phrase
> **Circulation le long du bord = somme des petits tourbillons à l'intérieur.** Chaque petit carré a une circulation $\operatorname{rot}F\,dA$ ; en additionnant les carrés voisins, les arêtes internes sont parcourues deux fois en sens opposés et s'annulent : il ne reste que le bord extérieur.

> [!tip] Rotationnel scalaire en 2D
> Pour $F=(F_1,F_2)$ : $\operatorname{rot}F=\partial_{x_1}F_2-\partial_{x_2}F_1$ (un nombre, la composante $e_3$ du rotationnel 3D). Positif = le champ tourne dans le sens anti-horaire.

> [!tip] La version "flux" : Green avec le champ tourné
> Tourner $F$ de $90^\circ$ transforme circulation en flux sortant : $\operatorname{div}F$ intégrée sur $\Omega$ $=$ ce qui sort par le bord. Ce n'est pas un nouveau théorème : c'est Green appliqué à $\Phi=(-F_2,F_1)$ (Ex. 4.8).

> [!tip] Lien avec le chapitre 3
> Si $\operatorname{rot}F=0$ sur tout $\Omega$ (sans trou), Green donne $\oint=0$ : c'est la preuve que $\operatorname{rot}F=0\Rightarrow$ potentiel en domaine simplement connexe. Avec un trou, Green ne s'applique pas à tout le disque bouché car $F$ n'y est pas $C^1$ : d'où le $2\pi$ de $(-y,x)/(x^2+y^2)$.

## Définitions & formules

**Définition 4.1 (domaine régulier).** $\Omega\subset\mathbb R^2$ est un domaine régulier si
$\Omega=\Omega_0\setminus\bigcup_{j=1}^m\overline{\Omega_j}$ où $\Omega_0,\dots,\Omega_m$ sont des ouverts bornés, $\overline{\Omega_j}\subset\Omega_0$, les $\Omega_j$ ($j\ge1$) sont deux à deux disjoints, et $\partial\Omega_j=\Gamma_j$ sont des courbes simples fermées régulières par morceaux. Autrement dit : une forme extérieure $\Gamma_0$ avec $m$ trous $\Gamma_1,\dots,\Gamma_m$ (éventuellement $m=0$).

**Orientation positive de $\partial\Omega=\Gamma_0\cup\cdots\cup\Gamma_m$ :** le sens de parcours laisse $\Omega$ **à gauche**.

| Composante du bord | Sens de parcours positif |
| --- | --- |
| $\Gamma_0$ (bord extérieur) | anti-horaire |
| $\Gamma_j$, $j\ge1$ (trous) | **horaire** (donc $-\Gamma_j$ si $\Gamma_j$ est parcouru anti-horairement) |

Par conséquent, si l'on parcourt chaque $\Gamma_j$ en anti-horaire : $\displaystyle\oint_{\partial\Omega}=\oint_{\Gamma_0}-\sum_{j\ge1}\oint_{\Gamma_j}$.

**Théorème 4.2 (Green).** $\Omega$ domaine régulier, $\partial\Omega$ orienté positivement, $F\in C^1(\overline\Omega;\mathbb R^2)$ :
$$\iint_\Omega\operatorname{rot}F\,dx_1dx_2=\iint_\Omega\Big(\frac{\partial F_2}{\partial x_1}-\frac{\partial F_1}{\partial x_2}\Big)dx_1dx_2=\oint_{\partial\Omega}F\cdot dl.$$
Hypothèse cruciale : $F$ de classe $C^1$ **sur tout $\Omega$, trous exclus mais bord compris** (pas de singularité dans $\overline\Omega$).

**Corollaire 4.3 (divergence dans le plan).** Mêmes hypothèses, $\nu$ normale extérieure unité sur $\partial\Omega$ :
$$\iint_\Omega\operatorname{div}F\,dx_1dx_2=\iint_\Omega\Big(\frac{\partial F_1}{\partial x_1}+\frac{\partial F_2}{\partial x_2}\Big)dx_1dx_2=\oint_{\partial\Omega}(F\cdot\nu)\,dl.$$
Pour une courbe positivement orientée $\gamma=(\gamma_1,\gamma_2)$ : $\nu=\dfrac{(\gamma_2',-\gamma_1')}{\|\gamma'\|}$ (tangente tournée de $90^\circ$ vers la droite, donc vers l'extérieur), et $dl=\|\gamma'\|dt$. Vérification : cercle anti-horaire $\gamma'=(-\sin\theta,\cos\theta)\Rightarrow\nu=(\cos\theta,\sin\theta)$.

**Corollaire 4.4 (aire).** Avec $F=(-x_2,x_1)$, $G_1=(0,x_1)$, $G_2=(-x_2,0)$ (rot $=2,1,1$) :
$$\operatorname{aire}(\Omega)=\frac12\oint_{\partial\Omega}(x_1\,dx_2-x_2\,dx_1)=\oint_{\partial\Omega}x_1\,dx_2=-\oint_{\partial\Omega}x_2\,dx_1.$$
Pour $\partial\Omega=\{\gamma(t),t\in[a,b]\}$ : $\;\operatorname{aire}=\frac12\int_a^b(\gamma_1\gamma_2'-\gamma_1'\gamma_2)dt=\int_a^b\gamma_1\gamma_2'\,dt=-\int_a^b\gamma_1'\gamma_2\,dt$.

**Identités de Green (Ex. 4.7).** $u,v\in C^2(\overline\Omega)$, $\Delta=\partial_{x}^2+\partial_{y}^2$, $\partial_\nu u=\operatorname{grad}u\cdot\nu$ :

| Identité | Formule | Origine |
| --- | --- | --- |
| Formule du flux du laplacien | $\iint_\Omega\Delta u=\oint_{\partial\Omega}\partial_\nu u\,dl$ | Cor. 4.3 avec $F=\operatorname{grad}u$ ($\operatorname{div}\operatorname{grad}=\Delta$) |
| 1re identité | $\iint_\Omega[v\Delta u+\operatorname{grad}u\cdot\operatorname{grad}v]=\oint_{\partial\Omega}v\,\partial_\nu u\,dl$ | Cor. 4.3 avec $F=v\operatorname{grad}u$, et $\operatorname{div}(v\operatorname{grad}u)=v\Delta u+\operatorname{grad}u\cdot\operatorname{grad}v$ (Thm 1.2) |
| 2e identité | $\iint_\Omega(u\Delta v-v\Delta u)=\oint_{\partial\Omega}[u\,\partial_\nu v-v\,\partial_\nu u]dl$ | différence de deux copies de la 1re |

**Application (Ex. 4.10, lecture).** Unicité du problème de Dirichlet $\Delta u=f$ dans $\Omega$, $u=\varphi$ sur $\partial\Omega$ : si $u,v$ sont solutions, $w=u-v$ vérifie $\Delta w=0$, $w|_{\partial\Omega}=0$ ; 1re identité avec $u=v=w$ : $0=\oint w\,\partial_\nu w-\iint\|\operatorname{grad}w\|^2=-\iint\|\operatorname{grad}w\|^2$, donc $\operatorname{grad}w=0$, $w$ constant, nul au bord, donc $w\equiv0$.

## Méthode

> [!abstract] A. Calculer $\oint_{\partial\Omega}F\cdot dl$ par Green
> 1. Vérifier que $\Omega$ est un domaine régulier et que $F$ est $C^1$ sur $\overline\Omega$ (**aucune singularité dans $\Omega$**, en particulier dans les trous).
> 2. Calculer $\operatorname{rot}F=\partial_xF_2-\partial_yF_1$.
> 3. Choisir les coordonnées : polaires pour disque/couronne/secteur ($dx\,dy=r\,dr\,d\theta$) ; cartésiennes pour triangle, région entre deux graphes.
> 4. Évaluer l'intégrale double. **Bord orienté positivement implicitement** : la valeur obtenue est la circulation anti-horaire sur $\Gamma_0$ moins celle sur les trous.
>
> Souvent plus court que la paramétrisation directe si $\operatorname{rot}F$ est simple (constant, impair en $x$ ou $y$...).

> [!abstract] B. Fermer un chemin ouvert
> Pour $\int_\Gamma F\cdot dl$ sur une courbe **non fermée** : ajouter un segment $S$ pour fermer le contour, appliquer Green sur la région enfermée, et soustraire $\int_SF\cdot dl$. Choisir $S$ sur un axe où $F$ est simple.

> [!abstract] C. Vérifier le théorème (calculer les deux côtés)
> 1. Côté gauche : $\iint\operatorname{rot}F$ (polaires si possible).
> 2. Côté droit : paramétrer **chaque** composante du bord, dans le bon sens ; couronne : $\oint_{\Gamma_{ext}}$ (anti-horaire) $-$ $\oint_{\Gamma_{int}}$ (anti-horaire).
> 3. Comparer. Utile pour contrôler l'orientation et les signes.

> [!abstract] D. Aire d'un domaine
> Choisir un champ de rot constant : $F=(-y,x)$ (rot $=2$, facteur $\frac12$) ou $G_1=(0,x)$ (rot $=1$). Paramétrer $\partial\Omega$ **anti-horairement**, calculer $\oint x\,dy$ ou $\frac12\oint(x\,dy-y\,dx)$. Un parcours horaire donne $-$aire.

> [!abstract] E. Flux sortant (forme divergence)
> 1. Calculer $\operatorname{div}F=\partial_xF_1+\partial_yF_2$.
> 2. $\oint_{\partial\Omega}F\cdot\nu\,dl=\iint_\Omega\operatorname{div}F$.
> Pour calculer directement : paramétrer, $\nu=(\gamma_2',-\gamma_1')/\|\gamma'\|$, $dl=\|\gamma'\|dt$, donc $F\cdot\nu\,dl=(F_1\gamma_2'-F_2\gamma_1')dt$ : **la norme se simplifie**.

## Exemples

> [!example] Ex. 4.5 — Vérification sur le disque
> $\Omega=\{x^2+y^2<1\}$, $F=(y^2,x)$.
> - $\operatorname{rot}F=\partial_xF_2-\partial_yF_1=1-2y$. En polaires : $\int_0^1\!\!\int_0^{2\pi}(1-2r\sin\theta)\,r\,d\theta\,dr=\pi-0=\pi$ (le terme en $\sin\theta$ s'intègre à $0$).
> - Bord : $\gamma(\theta)=(\cos\theta,\sin\theta)$, $\gamma'=(-\sin\theta,\cos\theta)$ : $\int_0^{2\pi}(\sin^2\theta\cdot(-\sin\theta)+\cos\theta\cdot\cos\theta)d\theta=0+\pi=\pi$ ($\int\sin^3=0$ par symétrie). ✓.

> [!example] Ex. 4.6 — Couronne (domaine avec trou)
> $\Omega=\{1<x^2+y^2<4\}$, $F=(x^2y,2xy)$. $\operatorname{rot}F=2y-x^2$.
> - Double intégrale : $\int_1^2\!\!\int_0^{2\pi}(2r\sin\theta-r^2\cos^2\theta)\,r\,d\theta\,dr=-\pi\int_1^2r^3dr=-\pi\cdot\frac{15}4=-\dfrac{15\pi}4$ (car $\int\sin\theta=0$, $\int\cos^2\theta=\pi$).
> - Bord : $\partial\Omega=\Gamma_0-\Gamma_1$, $\Gamma_0$ cercle de rayon 2, $\Gamma_1$ cercle de rayon 1, tous deux anti-horaires.
>   - $\Gamma_0$ : $F=(8\cos^2\theta\sin\theta,\,8\sin\theta\cos\theta)$, $\gamma'=(-2\sin\theta,2\cos\theta)$ ; $F\cdot\gamma'=-16\cos^2\theta\sin^2\theta+16\cos^2\theta\sin\theta$, intégrale $=-16\cdot\frac\pi4=-4\pi$.
>   - $\Gamma_1$ : $F=(\cos^2\theta\sin\theta,\,2\sin\theta\cos\theta)$, $\gamma'=(-\sin\theta,\cos\theta)$ ; $F\cdot\gamma'=-\cos^2\theta\sin^2\theta+2\cos^2\theta\sin\theta$, intégrale $=-\frac\pi4$.
>   - Total : $-4\pi-(-\frac\pi4)=-\dfrac{15\pi}4$ ✓.
>
> (Utile : $\int_0^{2\pi}\cos^2\theta\sin^2\theta\,d\theta=\frac\pi4$ car $\cos^2\sin^2=\frac14\sin^22\theta$.)

> [!example] Ex. 4.2 (corrigé) — Couronne avec rot constant
> $\Omega=\{1<x^2+y^2<4\}$, $F=(x+y,y^2)$, $\operatorname{rot}F=0-1=-1$. $\iint=-\text{aire}=-3\pi$. Bord : $\oint_{\Gamma_0}=-4\pi$, $\oint_{\Gamma_1}=-\pi$ (circulations anti-horaires : seul $\oint y\,dx=-\pi r^2$ contribue), donc $-4\pi-(-\pi)=-3\pi$ ✓. Réflexe : $\operatorname{rot}$ constant $c$ $\Rightarrow$ circulation $=c\cdot\operatorname{aire}$.

> [!example] Ex. 4.3 — Forme divergence sur un triangle
> $\Omega$ triangle de sommets $(0,0),(1,0),(0,1)$, $u=y+e^x$. $\operatorname{grad}u=(e^x,1)$, $\Delta u=e^x$.
> - $\iint_\Omega\Delta u=\int_0^1\!\!\int_0^{1-x}e^x\,dy\,dx=\int_0^1(1-x)e^xdx=[(2-x)e^x]_0^1=e-2$.
> - Bord (anti-horaire, $\partial_\nu u=\operatorname{grad}u\cdot\nu$) :
>   - $\Gamma_1$: $(t,0)$, $\nu=(0,-1)$, $dl=dt$ : $\int_0^1(e^t,1)\cdot(0,-1)dt=-1$.
>   - $\Gamma_2$: $(1-t,t)$, $\gamma'=(-1,1)$, $\nu=\frac1{\sqrt2}(1,1)$, $dl=\sqrt2\,dt$ : $\int_0^1(e^{1-t}+1)dt=e$.
>   - $\Gamma_3$: $(0,1-t)$, $\nu=(-1,0)$ : $\int_0^1(1,1)\cdot(-1,0)dt=-1$.
>   - Somme : $-1+e-1=e-2$ ✓. (Avec Cor. 4.3, la 2e partie se déduit de la 1re sans calcul.)

> [!example] Aire d'une ellipse (application du Cor. 4.4)
> $\gamma(t)=(a\cos t,b\sin t)$, $t\in[0,2\pi]$ (anti-horaire), $\gamma'=(-a\sin t,b\cos t)$.
> $\operatorname{aire}=\frac12\int_0^{2\pi}(\gamma_1\gamma_2'-\gamma_1'\gamma_2)dt=\frac12\int_0^{2\pi}(ab\cos^2t+ab\sin^2t)dt=\pi ab$.
> Contrôle avec $\oint x\,dy=\int a\cos t\cdot b\cos t\,dt=ab\pi$ ✓.

> [!example] Ex. 4.4 (a) (corrigé) — Disque décentré
> $A=\{x^2+(y-1)^2<1\}$, $F=(-x^2y,xy^2)$, $\operatorname{rot}F=y^2+x^2$. Centre $(0,1)$ : $x=r\cos\theta$, $y=1+r\sin\theta$.
> $\iint(x^2+y^2)=\int_0^1\!\!\int_0^{2\pi}[r^2\cos^2\theta+1+2r\sin\theta+r^2\sin^2\theta]\,r\,d\theta\,dr=\int_0^1(r^3\pi+2\pi r+r^3\pi)dr=\frac\pi4+\pi+\frac\pi4=\dfrac{3\pi}2$. La circulation (paramétrée par $(\cos\theta,1+\sin\theta)$) vaut aussi $\frac{3\pi}2$.

## Réflexes QCM

- **Signe/orientation** : anti-horaire sur le bord extérieur, horaire sur les trous. Si l'énoncé donne le sens horaire, mettre un signe $-$.
- $\operatorname{rot}F$ constant $=c$ : $\oint=c\cdot\operatorname{aire}(\Omega)$. $\operatorname{div}F$ constante $=c$ : flux sortant $=c\cdot\operatorname{aire}$.
- Symétries pour annuler l'intégrale double : $\iint x\,dA=0$ si $\Omega$ symétrique en $x\to-x$ ; $\iint\sin\theta\,dA=0$ sur disque centré.
- Si $F=\operatorname{grad}f$ ($f\in C^2$ sans singularité) : $\operatorname{rot}F=0$, circulation fermée $=0$.
- Si $F=(-y,x)$ : circulation anti-horaire $=2\cdot$aire ; flux $=0$ ($\operatorname{div}=0$).
- Champ $F$ singulier en $0$ et courbe qui entoure $0$ : Green sur le disque plein est **interdit**. On l'applique à la région entre la courbe et un petit cercle autour de $0$ ($\Rightarrow$ la circulation ne dépend pas de la courbe si $\operatorname{rot}F=0$).
- Circulation $\leftrightarrow$ rot $\leftrightarrow$ composante normale : **rot** pour la circulation $\oint F\cdot dl$, **div** pour le flux $\oint F\cdot\nu\,dl$. Ne pas intervertir.
- $\nu$ : tangente $(a,b)\mapsto$ normale extérieure $(b,-a)/\sqrt{a^2+b^2}$ pour parcours positif.
- Laplacien : $\iint\Delta u=\oint\partial_\nu u$ (flux du gradient).

> [!warning] Pièges
> - **Oublier le signe $-$ pour les trous** (ou le sens horaire). Dans Ex. 4.6, utiliser deux cercles anti-horaires et soustraire.
> - **Appliquer Green à un champ singulier dans $\Omega$** : $(-y,x)/(x^2+y^2)$ sur le disque $\Rightarrow$ $\iint\operatorname{rot}=0\ne2\pi$ : faux car $F$ n'est pas $C^1$ en $0$.
> - $\operatorname{rot}F=\partial_xF_2-\partial_yF_1$ : l'ordre (et pas $\partial_yF_1-\partial_xF_2$). Erreur fréquente sur le signe du résultat.
> - Jacobien oublié en polaires ($dx\,dy=r\,dr\,d\theta$), ou centre mal pris pour un disque décentré.
> - La normale $\nu$ doit être **unitaire et extérieure** ; si l'on utilise $\gamma'$ sans normaliser, il faut aussi garder $\|\gamma'\|$ dans $dl$ (ils se simplifient).
> - Formule d'aire avec parcours horaire : résultat négatif.
> - Hypothèse de régularité $C^1$ (resp. $C^2$ pour les identités de Green avec $\Delta u$) sur $\overline\Omega$ : à vérifier jusqu'au bord.

## Liens

- [[01_Operateurs_Differentiels]] : $\operatorname{div}(v\operatorname{grad}u)=v\Delta u+\operatorname{grad}u\cdot\operatorname{grad}v$ (Thm 1.2).
- [[02_Integrales_Curvilignes]] : calcul de $\oint F\cdot dl$ et de $\oint F\cdot\nu\,dl$.
- [[03_Champs_Derivant_Potentiel]] : Green explique pourquoi $\operatorname{rot}F=0$ suffit sans trou.
- [[06_Theoreme_De_La_Divergence]] : généralisation du Cor. 4.3 à $\mathbb R^3$ (flux).
- [[07_Theoreme_De_Stokes]] : généralisation de Green aux surfaces de $\mathbb R^3$.
- [[08_Appendice_Topologie_Courbes_Surfaces]] : orientation du bord, normale extérieure.
- [[_MATH-203]]
