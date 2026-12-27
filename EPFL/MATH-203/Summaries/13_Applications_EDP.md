---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-22
updated: 2026-12-22
chapters: [18]
source: ["Analyse_Avancee_Pour_Ingenieurs_ed4.pdf"]
tags: [edp, separation-des-variables, equation-de-la-chaleur, equation-des-ondes, equation-de-laplace, dirichlet, neumann, coordonnees-polaires, application-conforme, transformee-de-fourier, dalembert]
---

# 13 — Applications aux équations aux dérivées partielles

> [!info] Scope
> Chapitre 18 du livre (pp. 285-324) : équation de la chaleur (Ex. 18.1 barre finie, Ex. 18.3 barre infinie), équation des ondes (Ex. 18.4), Laplace dans un rectangle (Ex. 18.5), dans un disque (Ex. 18.6), dans un domaine simplement connexe (Ex. 18.7 par application conforme, Ex. 18.8 par transformée de Fourier), Lemme 18.2, exercices 18.1-18.17 et corrigés.
> Examen : la **séparation des variables** (trouver $\lambda$, les modes, la série, puis les coefficients par projection sur la base trigonométrique) pour chaleur/ondes/Laplace (rectangle, disque, couronne), avec conditions Dirichlet ou Neumann. Les cas à données polynomiales trigonométriques se terminent par identification des coefficients (pas d'intégrale). Application conforme et transformée de Fourier (demi-plan) : à connaître en méthode. Convergence et unicité : admises par le livre (non rigoureux), pour lecture.
> Prérequis : [[09_Series_De_Fourier]] (séries en sinus/cosinus), [[10_Transformees_De_Fourier]], [[12_Applications_EDO]] (Ex. 17.2, 17.3, 17.4 : EDO et valeurs propres), [[01_Operateurs_Differentiels]] (Laplacien en polaires), [[04_Theoreme_De_Green]] (unicité de Dirichlet), [[08_Appendice_Topologie_Courbes_Surfaces]] (simplement connexe). Application conforme : théorème de Riemann (Thm 13.5 du livre, analyse complexe, ch. 13).

## Intuition

> [!tip] Séparer = diagonaliser
> On cherche d'abord des solutions « à variables séparées » $u=v(x)w(t)$ : $v$ est un **mode propre** de l'opérateur en $x$ (conditions aux limites comprises), $w$ est l'évolution de ce mode. Par linéarité (Lemme 18.2) on superpose tous les modes, puis la condition initiale/au bord dit **quels poids** donner : ce sont les coefficients de Fourier de la donnée.

> [!tip] Trois comportements types
> - **Chaleur** : chaque mode meurt en $e^{-a^2\lambda t}$, les hautes fréquences d'abord. Dès $t>0$ la solution est $C^\infty$ et $u\to0$ ($t\to\infty$) : l'équation lisse.
> - **Ondes** : chaque mode oscille ($\cos,\sin$ de $c\sqrt\lambda\,t$), rien ne s'amortit, pas de gain de régularité (la solution est seulement $C^2$ pour les hypothèses de l'Ex. 18.4).
> - **Laplace** (régime stationnaire) : pas de temps ; les modes en $x$ sont oscillants et ceux en $y$ sont hyperboliques ($\cosh,\sinh$) ; dans le disque, le mode $n$ vaut $r^n\cos n\theta$ (harmonique). Solution $C^\infty$ à l'intérieur.

> [!tip] Où part le signe de $\lambda$
> Avec $\frac{v''}{v}=-\lambda$ et conditions aux limites homogènes en $x$, seul $\lambda>0$ ($\lambda=(n\pi/L)^2$) donne des $v\neq0$ (Dirichlet) ; $\lambda=0$ s'ajoute pour Neumann et pour la périodicité. Le « $-$ » dans $-\lambda$ est une convention qui rend ce $\lambda$ positif.

> [!tip] Laplace dans un domaine quelconque
> Le Laplacien est invariant par application conforme (ch. 9 du livre, Ex. 9.10) : on **transporte** le problème sur le disque unité (où on sait le résoudre), puis on **ramène** la solution. Sur un demi-plan, la transformée de Fourier en $x$ fait un mur : $e^{-|\alpha|y}$ réalise la décroissance en $y$.

## Définitions & formules

### Les problèmes et leurs modes (tableau de synthèse)

| Problème | Séparation $u=v\,w$ | Modes en $x$ | Partie conjuguée | Série |
| --- | --- | --- | --- | --- |
| Chaleur $u_t=a^2u_{xx}$ ($x\in(0,L)$, Dirichlet) | $\frac{v''}{v}=\frac{w'}{a^2w}=-\lambda$ | $\lambda_n=(\frac{n\pi}{L})^2$, $v_n=\sin\frac{n\pi x}{L}$, $n\ge1$ | $w_n=e^{-a^2(\frac{n\pi}{L})^2t}$ | $\sum\alpha_n\sin\frac{n\pi x}L\,e^{-a^2(\frac{n\pi}L)^2t}$ |
| Ondes $u_{tt}=c^2u_{xx}$ (Dirichlet) | $\frac{v''}{v}=\frac{w''}{c^2w}=-\lambda$ | idem | $w_n=a_n\cos\frac{n\pi ct}L+b_n\sin\frac{n\pi ct}L$ | $\sum[a_n\cos+b_n\sin]\sin\frac{n\pi x}L$ |
| Laplace rectangle ($\Delta w=0$, $w=0$ en $x=0,L$) | $\frac{f''}{f}=-\lambda=-\frac{g''}{g}$ | $f_n=\sin\frac{n\pi x}L$ | $g''-\lambda g=0$ : $g_n=a_n\cosh\frac{n\pi y}L+b_n\sinh\frac{n\pi y}L$ | $\sum[a_n\cosh+b_n\sinh]\sin\frac{n\pi x}L$ |
| Laplace disque, polaires ($v_{rr}+\frac1rv_r+\frac1{r^2}v_{\theta\theta}=0$) | $\frac{r^2f''+rf'}{f}=\lambda=-\frac{g''}{g}$ | $g''+\lambda g=0$, $g$ $2\pi$-périodique : $\lambda=n^2$, $\cos n\theta,\sin n\theta$ | $r^2f''+rf'-n^2f=0$ : $f=\gamma r^n+\delta r^{-n}$ ($n\ge1$), $\gamma_0+\delta_0\log r$ ($n=0$) | voir ci-dessous |

Autres conditions aux limites (exercices du livre) : **Neumann** $v'(0)=v'(L)=0$ $\Rightarrow$ $\lambda_n=(n\pi/L)^2$, $n=0,1,2,\dots$, $v_n=\cos\frac{n\pi x}{L}$ (Ex. 17.4, $v_0=\frac{a_0}2$) ; Dirichlet $\Rightarrow$ sinus ($n\ge1$, Ex. 17.3). Pour $\lambda=0$ : $w=\text{const}$ (chaleur), $w=\frac{a_0}2+\frac{b_0}2t$ (ondes), $g=b_1y+b_0$ (Laplace).

**Lemme 18.2.** Si $\varphi,\psi$ sont solutions du problème linéaire homogène (18.2) et $\alpha,\beta\in\mathbb R$, alors $\alpha\varphi+\beta\psi$ aussi. La série $\sum$ est la « solution générale » (démarche non rigoureuse, convergence admise : les hypothèses de régularité sur les données l'assurent).

### 18.1 Chaleur, barre finie (Ex. 18.1)

**Énoncé.** $a\ne0$, $L>0$, $f\in C^1([0,L])$, $f(0)=f(L)=0$ :
$$u_t=a^2u_{xx}\ (x\in(0,L),t>0),\qquad u(0,t)=u(L,t)=0,\qquad u(x,0)=f(x).$$

**Solution.**
$$u(x,t)=\sum_{n=1}^\infty\alpha_n\sin\!\Big(\frac{n\pi}{L}x\Big)e^{-a^2(\frac{n\pi}{L})^2t},\qquad \alpha_n=\frac2L\int_0^Lf(y)\sin\!\Big(\frac{n\pi}{L}y\Big)dy.$$
$\alpha_n$ = coefficients de la série en sinus de $f$ ([[09_Series_De_Fourier]]). Pour $t>0$ : $u\in C^\infty$ et $u\to0$ ($t\to\infty$). Si $f=\sum$ finie de sinus, on lit directement $\alpha_n$.

### 18.1 Chaleur, barre infinie (Ex. 18.3)

**Énoncé.** $f\in C^1(\mathbb R)$ avec $\int|f|<\infty$, $\int|\hat f|<\infty$ : $u_t=a^2u_{xx}$ ($x\in\mathbb R,t>0$), $u(x,0)=f(x)$.

**Convention du livre :** $\mathcal F(u)(\alpha)=\frac1{\sqrt{2\pi}}\int u(y)e^{-i\alpha y}dy$, $\mathcal F(u'')=(i\alpha)^2\mathcal F(u)=-\alpha^2\mathcal F(u)$.

$v(\alpha,t)=\mathcal F_x(u)$ ($t$ paramètre) : l'EDP devient l'**EDO** $\partial_tv=-a^2\alpha^2v$, $v(\alpha,0)=\hat f(\alpha)$, d'où
$$v(\alpha,t)=\hat f(\alpha)e^{-a^2\alpha^2t},\qquad u(x,t)=\frac1{\sqrt{2\pi}}\int_{-\infty}^{+\infty}\hat f(\alpha)\,e^{i\alpha x-a^2\alpha^2t}\,d\alpha.$$
Dans ce cas il y a d'autres solutions (non bornées), celle-ci est la « meilleure » mathématiquement et physiquement.

### 18.2 Ondes (Ex. 18.4)

**Énoncé.** $c,L>0$, $f,g\in C^3$, $f(0)=f(L)=g(0)=g(L)=0$ :
$$u_{tt}=c^2u_{xx},\quad u(0,t)=u(L,t)=0,\quad u(x,0)=f(x),\quad u_t(x,0)=g(x).$$

**Solution.**
$$u(x,t)=\sum_{n=1}^\infty\Big[a_n\cos\frac{n\pi c}Lt+b_n\sin\frac{n\pi c}Lt\Big]\sin\frac{n\pi}Lx\qquad(18.11)$$
$$a_n=\frac2L\int_0^Lf(y)\sin\frac{n\pi y}Ldy,\qquad b_n=\frac2{n\pi c}\int_0^Lg(y)\sin\frac{n\pi y}Ldy.$$
Le facteur $\frac{L}{n\pi c}$ vient de $\partial_tu(x,0)=\sum b_n\frac{n\pi c}L\sin\frac{n\pi x}L=g$ : **$b_n\frac{n\pi c}{L}$ est le coefficient de $g$**. $u\in C^2$ ; les dérivées d'ordre supérieur ne convergent pas en général (pas de lissage).

**Méthode de d'Alembert (Ex. 18.17).** Pour $x\in\mathbb R$, $f\in C^2$, $g\in C^1$ :
$$u(x,t)=\tfrac12[f(x+ct)+f(x-ct)]+\frac1{2c}\int_{x-ct}^{x+ct}g(s)\,ds$$
résout $u_{tt}=c^2u_{xx}$, $u(x,0)=f$, $u_t(x,0)=g$ (vérification directe par dérivation).

### 18.3 Laplace dans un rectangle (Ex. 18.5)

**Énoncé.** $\Delta u=0$ sur $(0,L)\times(0,M)$, $u(x,0)=\alpha(x)$, $u(x,M)=\beta(x)$, $u(0,y)=\gamma(y)$, $u(L,y)=\delta(y)$, données $C^1$ nulles aux coins. **Décomposition** $u=v+w$ :
- $w$ : $\Delta w=0$, $w(0,y)=w(L,y)=0$, $w(x,0)=\alpha$, $w(x,M)=\beta$ ;
- $v$ : même chose en échangeant les rôles de $x$ et $y$ (données $\gamma,\delta$ sur les côtés $x=0,L$ ; $0$ en $y=0,M$).

Un seul des deux problèmes se traite (l'autre par symétrie). Pour $w$ :
$$w(x,y)=\sum_{n=1}^\infty\Big[a_n\cosh\frac{n\pi y}L+b_n\sinh\frac{n\pi y}L\Big]\sin\frac{n\pi x}L,$$
$$a_n=\frac2L\int_0^L\alpha(t)\sin\frac{n\pi t}Ldt,\quad c_n=\frac2L\int_0^L\beta(t)\sin\frac{n\pi t}Ldt,\quad b_n=\frac{c_n-a_n\cosh\frac{n\pi M}L}{\sinh\frac{n\pi M}L}.$$
($c_n=a_n\cosh\frac{n\pi M}L+b_n\sinh\frac{n\pi M}L$ est le coefficient de $\beta$ en $y=M$.) $w\in C^\infty$ dans l'ouvert.

### 18.4 Laplace dans un disque (Ex. 18.6)

**Énoncé.** $\Omega=\{x^2+y^2<R^2\}$, $\Delta u=0$, $u=\varphi$ sur $\partial\Omega$, $\varphi\in C^1$.

1. **Polaires** : $v(r,\theta)=u(r\cos\theta,r\sin\theta)$, $\Delta u=v_{rr}+\frac1rv_r+\frac1{r^2}v_{\theta\theta}$ (Ex. 1.4). Condition au bord $v(R,\theta)=\varphi(R\cos\theta,R\sin\theta)=:\psi(\theta)$ et **périodicité** $v(r,0)=v(r,2\pi)$, $v_\theta(r,0)=v_\theta(r,2\pi)$.
2. **Solution générale** (18.22), Euler en $r$ : $\gamma r^n+\delta r^{-n}$, $\gamma_0+\delta_0\log r$ ; avec $a_n=\alpha_n\gamma_n$, $b_n=\beta_n\gamma_n$, $c_n=\alpha_n\delta_n$, $d_n=\beta_n\delta_n$ :
$$v=\frac{a_0}2+\sum_{n\ge1}(a_n\cos n\theta+b_n\sin n\theta)r^n+c_0\log r+\sum_{n\ge1}(c_n\cos n\theta+d_n\sin n\theta)r^{-n}.$$
3. **Disque plein** : $r^{-n}$ et $\log r$ explosent en $r=0$, donc $c_n=d_n=0$ :
$$v(r,\theta)=\frac{a_0}2+\sum_{n=1}^\infty(a_n\cos n\theta+b_n\sin n\theta)\,r^n,$$
$$a_nR^n=\frac1\pi\int_0^{2\pi}\psi(\theta)\cos n\theta\,d\theta,\qquad b_nR^n=\frac1\pi\int_0^{2\pi}\psi(\theta)\sin n\theta\,d\theta\quad(n\ge0).$$
$v$ est $C^\infty$ pour $r<R$. **Couronne** $R_1<r<R_2$ : on garde les termes en $r^{-n}$ et $\log r$ (Ex. 18.10, 18.11).

### 18.5 Laplace en domaine simplement connexe (Ex. 18.7, 18.8)

**Énoncé.** $\Omega\neq\mathbb R^2$ simplement connexe (pas de trou, Déf. 8.4(iv)), bord régulier, $\Delta u=0$ dans $\Omega$, $u=\varphi$ sur $\partial\Omega$.

**Méthode conforme (Ex. 18.7).**
1. Thm de Riemann (Thm 13.5) : $f=\alpha+i\beta:\Omega\to D$ conforme sur le disque unité, $f^{-1}=a+ib$.
2. $\psi=\varphi\circ f^{-1}$ ; résoudre $\Delta v=0$ dans $D$, $v=\psi$ sur $\{\alpha^2+\beta^2=1\}$ comme en 18.4.
3. $u=v\circ f$, càd $u(x,y)=v(\alpha(x,y),\beta(x,y))$ ($\Delta u=0$ par l'Ex. 9.10, $u=\varphi$ sur $\partial\Omega$ car $\psi=\varphi\circ f^{-1}$).

**Méthode Fourier (Ex. 18.8, demi-plan $y>0$, $u(x,0)=f(x)$, $u\to0$ si $y\to+\infty$).** $v(\alpha,y)=\mathcal F_x(u)$ : $\Delta u=0$ devient $v_{yy}-\alpha^2v=0$, $v(\alpha,0)=\hat f(\alpha)$, $v\to0$ ($y\to\infty$). Solution (Ex. 17.2) $v=\hat f\cosh(|\alpha|y)+\frac\gamma{|\alpha|}\sinh(|\alpha|y)$, la décroissance impose $\gamma=-|\alpha|\hat f$ :
$$v(\alpha,y)=\hat f(\alpha)\,e^{-|\alpha|y},\qquad u(x,y)=\frac1{\sqrt{2\pi}}\int_{-\infty}^{+\infty}\hat f(\alpha)e^{-|\alpha|y}e^{i\alpha x}d\alpha.$$

## Méthode

> [!abstract] A. Séparation des variables (chaleur, ondes, Laplace, domaine borné)
> 1. Écrire le problème **sans** la condition initiale/non homogène ; poser $u=v(x)w(t)$ ; les CL homogènes donnent des CL sur $v$ seulement.
> 2. Diviser : $\frac{v''}v=\frac{w'}{a^2w}=-\lambda$ (ou $\frac{w''}{c^2w}$). Résoudre le problème de Sturm-Liouville $v''+\lambda v=0$ + CL : $\lambda_n$, $v_n$ (Dirichlet : $\sin\frac{n\pi x}L$, $n\ge1$ ; Neumann : $\cos\frac{n\pi x}L$, $n\ge0$).
> 3. Résoudre l'EDO conjuguée avec ce $\lambda_n$ ($w_n$ exponentielle, ou $\cos/\sin$, ou $\cosh/\sinh$).
> 4. Superposer : $u=\sum_nv_nw_n$ avec constantes libres.
> 5. Imposer la donnée restante : développer en série de Fourier (sinus/cosinus), identifier **coefficient par coefficient**. Si la donnée est une somme finie de modes, **lire** les coefficients sans intégrale.
> 6. Écrire la solution finale et vérifier CL + donnée + équation.

> [!abstract] B. Équation des ondes : deux familles de coefficients
> $f$ fixe les $a_n$ (coefficients de $f$), $g$ fixe les $b_n$ via $b_n\frac{n\pi c}L=$ coefficient de $g$. Cas $\lambda=0$ (Neumann) : mode $w_0=\frac{a_0}2+\frac{b_0}2t$ (croissance linéaire, la vitesse moyenne de $g$ ne s'annule pas).

> [!abstract] C. Disque / couronne en polaires
> 1. Calculer $\psi(\theta)$, la donnée sur le cercle, la mettre sous forme de **polynôme trigonométrique** (linéariser : $\cos^2\theta=\frac{1+\cos2\theta}2$, $\sin^3\theta=\frac{3\sin\theta-\sin3\theta}4$, $\sin^2=\frac{1-\cos2\theta}{2}$).
> 2. Disque : $v=\frac{a_0}2+\sum(a_n\cos n\theta+b_n\sin n\theta)r^n$ ; imposer $v(R,\theta)=\psi$ : le coefficient de $\cos n\theta$ dans $\psi$ vaut $a_nR^n$.
> 3. Couronne : garder les 4 familles ; deux CL (en $r=R_1,R_2$) donnent, **pour chaque $n$**, un système $2\times2$ en $(a_n,c_n)$ et un en $(b_n,d_n)$, ainsi que $\{a_0,c_0\}$.
> 4. Retour en cartésiennes : $r\cos\theta=x$, $r\sin\theta=y$, $r^2\cos2\theta=x^2-y^2$, $r^2\sin2\theta=2xy$, $\frac{\sin\theta}{r}=\frac y{x^2+y^2}$, $\log r=\frac12\log(x^2+y^2)$.
> Conditions de Robin/Neumann au bord (Ex. 18.9, 18.11) : utiliser $\partial_rv=\cos\theta\,u_x+\sin\theta\,u_y=\frac{x u_x+yu_y}{r}$.

> [!abstract] D. Rectangle
> 1. Si les 4 côtés sont non homogènes : $u=v+w$, deux problèmes à CL nulles sur deux côtés opposés.
> 2. Pour chaque problème, les modes sont des $\sin$ le long du côté où $u=0$ aux extrémités, $\cosh,\sinh$ dans l'autre direction.
> 3. $a_n$ : coefficient de la donnée sur le côté $y=0$ ; $c_n$ : celui sur $y=M$ ; $b_n=\frac{c_n-a_n\cosh}{\sinh}$.
> 4. Alternative sans $\cosh/\sinh$ : $\sinh\frac{n\pi(M-y)}L$ et $\sinh\frac{n\pi y}L$ (même solution).

> [!abstract] E. Application conforme sur le disque
> 1. Trouver $f:\Omega\to D$ (Möbius pour demi-plan, disque, extérieur de disque : 3 points $\to$ 3 points, ou $f(z)=\frac{2}{z-z_0}$ pour l'extérieur du disque de rayon $2$ centré en $z_0$).
> 2. Calculer $\psi(\alpha,\beta)=\varphi(f^{-1}(\alpha,\beta))$ en utilisant $\alpha^2+\beta^2=1$ pour simplifier.
> 3. Résoudre dans $D$ (méthode C), puis $u=v\circ f$.

> [!abstract] F. Fourier en $x$ (barre infinie, demi-plan)
> 1. Prendre $\mathcal F_x$ des deux membres, utiliser $\mathcal F(u_{xx})=-\alpha^2\mathcal F(u)$.
> 2. Résoudre l'EDO résultante en $t$ (ou $y$) avec $\alpha$ paramètre ; chaleur : $e^{-a^2\alpha^2t}$ ; Laplace : $e^{-|\alpha|y}$ (décroissance en $y$).
> 3. $u=\mathcal F^{-1}(v)$ ; utiliser la table de [[10_Transformees_De_Fourier]] pour simplifier.

## Exemples

> [!example] Ex. 18.1 — Chaleur, barre finie (cas particulier du livre)
> $f(x)=2\sin\frac{\pi x}L-\sin\frac{3\pi x}L$. $f$ est déjà une somme de modes : $\alpha_1=2$, $\alpha_3=-1$, $\alpha_n=0$ sinon. Donc
> $$u(x,t)=2\sin\frac{\pi x}Le^{-a^2(\frac\pi L)^2t}-\sin\frac{3\pi x}Le^{-a^2(\frac{3\pi}L)^2t}.$$
> Le mode $3$ s'éteint $9$ fois plus vite que le mode $1$.

> [!example] Ex. 18.1 (corrigé) — Chaleur, donnée en cosinus sur $(0,\pi)$
> $L=\pi$, $a=1$, $f=\cos x-\cos3x$ ($f(0)=f(\pi)=0$ OK) : $u=\sum\alpha_n\sin nx\,e^{-n^2t}$, il faut développer en **sinus**.
> $\alpha_n=\frac2\pi\int_0^\pi(\cos x-\cos3x)\sin nx\,dx=\frac1\pi\int_0^\pi[\sin(n{+}1)x+\sin(n{-}1)x-\sin(n{+}3)x-\sin(n{-}3)x]dx$.
> Avec $\int_0^\pi\sin kx\,dx=\frac{1-(-1)^k}k$ : $n$ impair $\Rightarrow$ $\alpha_n=0$ (y compris $\alpha_1=\alpha_3=0$ par calcul direct). $n$ pair :
> $\alpha_n=\frac2\pi\Big[\frac1{n+1}+\frac1{n-1}-\frac1{n+3}-\frac1{n-3}\Big]=\frac{4n}\pi\Big[\frac1{n^2-1}-\frac1{n^2-9}\Big]=\frac{-32n}{\pi(n^2-1)(n^2-9)}$.
> Avec $n=2k$ :
> $$u(x,t)=-\frac{64}\pi\sum_{k=1}^\infty\frac{k}{(4k^2-1)(4k^2-9)}\sin(2kx)\,e^{-4k^2t}.$$

> [!example] Ex. 18.2 (corrigé) — Chaleur, conditions de Neumann
> $u_t=u_{xx}$ sur $(0,\pi)$, $u_x(0,t)=u_x(\pi,t)=0$, $u(x,0)=\cos2x$. CL sur $v$ : $v'(0)=v'(\pi)=0$ $\Rightarrow$ $\lambda=n^2$, $n\ge0$, $v_n=\cos nx$ ; $w_n=e^{-n^2t}$ ; $u=\frac{a_0}2+\sum a_n\cos nx\,e^{-n^2t}$. $u(x,0)=\cos 2x\Rightarrow a_2=1$, autres nuls :
> $$u(x,t)=\cos(2x)\,e^{-4t}.$$

> [!example] Ex. 18.3 (corrigé) — Chaleur à coefficient variable
> $(2+t)u_t=u_{xx}$ sur $(0,\pi)$, Dirichlet, $u(x,0)=\sin x+4\sin2x$. Séparation : $\frac{w'}{w}(2+t)=-\lambda=\frac{v''}v$ ; $\lambda=n^2$, $v_n=\sin nx$, $\frac{w'}{w}=-\frac{n^2}{2+t}\Rightarrow w_n=(2+t)^{-n^2}$. $u(x,0)=\sum a_n2^{-n^2}\sin nx$ : $a_12^{-1}=1\Rightarrow a_1=2$ ; $a_22^{-4}=4\Rightarrow a_2=2^6=64$.
> $$u(x,t)=\frac{2\sin x}{2+t}+\frac{64\sin 2x}{(2+t)^4}.$$

> [!example] Ex. 18.3 (livre) — Barre infinie, Gaussienne
> $f(x)=e^{-x^2}$, $\hat f(\alpha)=\frac1{\sqrt2}e^{-\alpha^2/4}$ (table de [[10_Transformees_De_Fourier]]). $u=\frac1{\sqrt{2\pi}}\frac1{\sqrt2}\int e^{i\alpha x-\alpha^2s}d\alpha$ avec $s=\frac14+a^2t$. Gaussienne : $\int e^{i\alpha x-s\alpha^2}d\alpha=\sqrt{\pi/s}\,e^{-x^2/(4s)}$, donc $u=\frac1{2\sqrt s}e^{-x^2/(4s)}$ et, comme $4s=1+4a^2t$,
> $$u(x,t)=\frac{e^{-x^2/(1+4a^2t)}}{\sqrt{1+4a^2t}},\qquad t\ge0.$$
> La gaussienne s'étale (largeur $\sim\sqrt{1+4a^2t}$) en s'aplatissant. $t=0$ redonne $f$.

> [!example] Ex. 18.4 — Ondes, cas particulier
> $f=0$, $g(x)=\sin\frac{\pi x}L-\sin\frac{2\pi x}L$. $a_n=0$. $b_n\frac{n\pi c}L$ = coefficient de $g$ : $b_1\frac{\pi c}L=1$, $b_2\frac{2\pi c}L=-1$, $b_n=0$ ($n\ge3$) :
> $$u(x,t)=\frac L{\pi c}\sin\frac{\pi ct}L\sin\frac{\pi x}L-\frac L{2\pi c}\sin\frac{2\pi ct}L\sin\frac{2\pi x}L.$$

> [!example] Ex. 18.4 (corrigé) — Ondes, conditions de Neumann
> $u_{tt}=u_{xx}$ sur $(0,1)$, $u_x(0,t)=u_x(1,t)=0$, $u(x,0)=0$, $u_t(x,0)=1+\cos^2\pi x$. Modes : $\lambda=(n\pi)^2$, $v_n=\cos n\pi x$ ($n\ge0$), $w_0=\frac{a_0}2+\frac{b_0}2t$, $w_n=a_n\cos n\pi t+b_n\sin n\pi t$. $u(x,0)=0\Rightarrow a_n=0$ $\forall n$. $u_t(x,0)=\frac{b_0}2+\sum n\pi b_n\cos n\pi x=1+\frac{1+\cos2\pi x}2=\frac32+\frac12\cos2\pi x$ : $b_0=3$, $2\pi b_2=\frac12\Rightarrow b_2=\frac1{4\pi}$, autres nuls.
> $$u(x,t)=\frac32t+\frac1{4\pi}\sin(2\pi t)\cos(2\pi x).$$

> [!example] Ex. 18.5 — Laplace dans un rectangle, cas particulier
> $\gamma=\delta=0$, $\alpha(x)=4\sin\frac{\pi x}L$, $\beta(x)=-\sin\frac{2\pi x}L$ : seul le problème $w$ est à traiter. $a_1=4$, $a_n=0$ ($n\ge2$) ; $c_2=-1$, $c_n=0$ ($n\ne2$). $b_n=\frac{c_n-a_n\cosh}{\sinh}$ :
> $b_1=-4\coth\frac{\pi M}L$, $b_2=-\frac1{\sinh(2\pi M/L)}$, autres nuls.
> $$w(x,y)=4\Big[\cosh\frac{\pi y}L-\coth\frac{\pi M}L\sinh\frac{\pi y}L\Big]\sin\frac{\pi x}L-\frac1{\sinh\frac{2\pi M}L}\sinh\frac{2\pi y}L\sin\frac{2\pi x}L.$$
> Contrôle : $y=0$ donne $4\sin\frac{\pi x}L$ ✓ ; $y=M$ : le crochet vaut $\cosh-\coth\sinh=0$, reste $-\sin\frac{2\pi x}L$ ✓.

> [!example] Ex. 18.7 (corrigé) — Laplace avec Neumann sur deux côtés
> $\Delta u=0$ sur $(0,\pi)^2$, $u_y(x,0)=u_y(x,\pi)=0$, $u(0,y)=\cos2y$, $u(\pi,y)=0$. Modes en $y$ (Neumann) : $\cos ny$, $n\ge0$ ; en $x$ : $v''-n^2v=0$ : $\cosh nx,\sinh nx$ ($n\ge1$), $b_1x+b_0$ ($n=0$). $u=\alpha x+\frac\beta2+\sum[A_n\cosh nx+B_n\sinh nx]\cos ny$.
> $x=0$ : $\frac\beta2+\sum A_n\cos ny=\cos2y\Rightarrow\beta=0$, $A_2=1$, autres nuls. $x=\pi$ : $\alpha\pi+\sum(A_n\cosh n\pi+B_n\sinh n\pi)\cos ny=0\Rightarrow\alpha=0$, $B_2=-\frac{\cosh2\pi}{\sinh2\pi}$.
> $$u(x,y)=\Big[\cosh2x-\frac{\cosh2\pi}{\sinh2\pi}\sinh2x\Big]\cos2y.$$

> [!example] Ex. 18.6 — Laplace dans le disque, $\varphi=x^2+y$
> $\psi(\theta)=R^2\cos^2\theta+R\sin\theta=\frac{R^2}2+\frac{R^2}2\cos2\theta+R\sin\theta$. Identification avec $v(R,\theta)=\frac{a_0}2+\sum(a_n\cos n\theta+b_n\sin n\theta)R^n$ : $\frac{a_0}2=\frac{R^2}2$ ; $a_2R^2=\frac{R^2}2\Rightarrow a_2=\frac12$ ; $b_1R=R\Rightarrow b_1=1$.
> $$v=\frac{R^2}2+\frac{r^2}2\cos2\theta+r\sin\theta\ \Longrightarrow\ u(x,y)=\frac{R^2}2+\frac{x^2-y^2}2+y.$$
> Contrôle sur $x^2+y^2=R^2$ : $\frac{R^2}2+\frac{x^2-y^2}2=\frac{x^2+y^2+x^2-y^2}2=x^2$ ✓.

> [!example] Ex. 18.8 (corrigé) — Disque de rayon $2$, $\varphi=1+x^2+y^3$
> $\Psi(\theta)=1+4\cos^2\theta+8\sin^3\theta$. $4\cos^2\theta=2+2\cos2\theta$ ; $8\sin^3\theta=2(3\sin\theta-\sin3\theta)$. Donc $\Psi=3+2\cos2\theta+6\sin\theta-2\sin3\theta$.
> $\frac{a_0}2=3$ ; $a_2\cdot2^2=2\Rightarrow a_2=\frac12$ ; $b_1\cdot2=6\Rightarrow b_1=3$ ; $b_3\cdot2^3=-2\Rightarrow b_3=-\frac14$.
> $v=3+3r\sin\theta+\frac{r^2}2\cos2\theta-\frac{r^3}4\sin3\theta$. Avec $r^2\cos2\theta=x^2-y^2$ et $r^3\sin3\theta=3y(x^2+y^2)-4y^3$ :
> $$u(x,y)=3+3y+\frac{x^2-y^2}2-\frac34y(x^2+y^2)+y^3.$$

> [!example] Ex. 18.9 (corrigé) — Disque, condition de Neumann (Robin avec $x\partial_x+y\partial_y$)
> $\Delta u=0$ dans $x^2+y^2<1$, $xu_x+yu_y=x^2-\frac12$ sur le cercle. Sur $r=1$ : $xu_x+yu_y=v_r(1,\theta)=\cos^2\theta-\frac12=\frac{\cos2\theta}2$. $v_r=\sum n(a_n\cos n\theta+b_n\sin n\theta)r^{n-1}$ donc $2a_2=\frac12$, soit $a_2=\frac14$, tous les autres sont nuls ; **$a_0$ est libre** (le problème de Neumann détermine $u$ à une constante près).
> $$u(x,y)=\frac{a_0}2+\frac{x^2-y^2}4.$$

> [!example] Ex. 18.10 (corrigé) — Couronne $1<r<2$
> $\Delta u=0$, $u=x$ sur $r=1$, $u=x-y$ sur $r=2$ : $v(1,\theta)=\cos\theta$, $v(2,\theta)=2\cos\theta-2\sin\theta$. Série complète avec $r^{\pm n}$, $\log r$.
> $r=1$ : $\frac{a_0}2=0$ (et $c_0\log1=0$), $a_1+c_1=1$, $a_n+c_n=0$ ($n\ge2$), $b_n+d_n=0$ ($n\ge1$).
> $r=2$ : $\frac{a_0}2+c_0\log2=0$ $\Rightarrow$ $c_0=0$ ; $2a_1+\frac{c_1}2=2$ ; $2^na_n+\frac{c_n}{2^n}=0$ ($n\ge2$) ; $2b_1+\frac{d_1}2=-2$ ; $2^nb_n+\frac{d_n}{2^n}=0$ ($n\ge2$).
> Pour $n\ge2$ : $c_n=-a_n$ puis $a_n(2^n-2^{-n})=0$, donc $a_n=c_n=0$ (idem $b_n,d_n$). $n=1$ : $c_1=1-a_1$, $2a_1+\frac{1-a_1}2=2\Rightarrow\frac32a_1=\frac32\Rightarrow a_1=1$, $c_1=0$. $d_1=-b_1$, $2b_1-\frac{b_1}2=-2\Rightarrow b_1=-\frac43$, $d_1=\frac43$.
> $$v=r\cos\theta+\Big(-\frac43r+\frac4{3r}\Big)\sin\theta,\qquad u(x,y)=x-\frac43y+\frac{4y}{3(x^2+y^2)}.$$

> [!example] Ex. 18.7 — Laplace sur le demi-plan $x>1$ (application conforme)
> $\Delta u=0$ ($x>1$), $u(1,y)=\frac2{1+y^2}$. $f(z)=\frac2z-1:\{\operatorname{Re}z>1\}\to D$ (sur $z=1+it$ : $\frac{1-it}{1+it}$, de module $1$), $f^{-1}(w)=\frac2{1+w}$. $\alpha=\frac{2x}{x^2+y^2}-1$, $\beta=\frac{-2y}{x^2+y^2}$.
> Sur $\alpha^2+\beta^2=1$ : $(1+\alpha)^2+\beta^2=2(1+\alpha)$, donc $\psi=\varphi(1,b)$ avec $b=\frac{-2\beta}{(1+\alpha)^2+\beta^2}=\frac{-\beta}{1+\alpha}$ : $\psi=\frac{2}{1+\frac{\beta^2}{(1+\alpha)^2}}=\frac{2(1+\alpha)^2}{2(1+\alpha)}=1+\alpha$.
> $v=1+\alpha$ est harmonique, donc $v(\alpha,\beta)=1+\alpha$ et
> $$u(x,y)=1+\alpha(x,y)=\frac{2x}{x^2+y^2}.$$
> Contrôle : $u(1,y)=\frac2{1+y^2}$ ✓.

> [!example] Ex. 18.8 — Laplace sur $y>0$ par transformée de Fourier
> $u(x,0)=\frac{8x^2}{(1+x^2)^2}$, $u\to0$ ($y\to\infty$). $\hat f(\alpha)=2\sqrt{2\pi}(1-|\alpha|)e^{-|\alpha|}$ (table), $v(\alpha,y)=\hat f e^{-|\alpha|y}=2\sqrt{2\pi}(1-|\alpha|)e^{-|\alpha|(1+y)}$. On écrit $1-|\alpha|=\big(\frac1{1+y}-|\alpha|\big)+\big(1-\frac1{1+y}\big)$ et on inverse terme à terme avec la table ($s=1+y$ ; $\mathcal F^{-1}(e^{-|\alpha|s})=\sqrt{\tfrac2\pi}\frac s{s^2+x^2}$ et $\mathcal F^{-1}\big((\tfrac1s-|\alpha|)e^{-|\alpha|s}\big)=\sqrt{\tfrac2\pi}\frac{2x^2}{(s^2+x^2)^2}$ ; la 2e s'obtient de la 1re car $-|\alpha|e^{-|\alpha|s}=\partial_se^{-|\alpha|s}$) :
> $$u(x,y)=\frac{8x^2}{((1+y)^2+x^2)^2}+\frac{4y}{(1+y)^2+x^2}=\frac{4\big[y(1+y)^2+x^2(2+y)\big]}{((1+y)^2+x^2)^2}.$$
> Contrôle $y=0$ : $\frac{8x^2}{(1+x^2)^2}$ ✓. L'Ex. 18.15 redonne **la même** solution par l'application conforme (Möbius $f(z)=\frac{z-i}{z+i}$, $\psi=2\beta^2$, $v=1-\alpha^2+\beta^2$, $u=\frac{4[y(y+1)^2+x^2(y+2)]}{(x^2+(y+1)^2)^2}$).

> [!example] Ex. 18.14 (corrigé) — Demi-plan $x>0$ par application conforme
> $\Delta u=0$ ($x>0$), $u(0,y)=\frac1{(1+y^2)^2}$. $f(z)=\frac{z-1}{z+1}$, $f^{-1}(\zeta)=\frac{1+\zeta}{1-\zeta}$ : sur $|\zeta|=1$, $f^{-1}=i\frac\beta{1-\alpha}$ (partie réelle $0$). $\psi=\big(1+\frac{\beta^2}{(1-\alpha)^2}\big)^{-2}=\frac{(1-\alpha)^4}{[(1-\alpha)^2+\beta^2]^2}=\frac{(1-\alpha)^4}{4(1-\alpha)^2}=\frac{(1-\alpha)^2}4$ (car $(1-\alpha)^2+\beta^2=2(1-\alpha)$). Polaires : $\psi=\frac14-\frac12\cos\theta+\frac18(1+\cos2\theta)=\frac38-\frac12\cos\theta+\frac18\cos2\theta$, donc $v=\frac38-\frac\alpha2+\frac{\alpha^2-\beta^2}8$ et, avec $\alpha=\frac{x^2+y^2-1}{(x+1)^2+y^2}$, $\beta=\frac{2y}{(x+1)^2+y^2}$ :
> $$u(x,y)=\frac38-\frac12\frac{x^2+y^2-1}{(x+1)^2+y^2}+\frac18\frac{(x^2+y^2-1)^2-4y^2}{[(x+1)^2+y^2]^2}.$$

## Réflexes QCM

- **Dirichlet** $\Rightarrow$ $\sin\frac{n\pi x}L$, $n\ge1$, $\lambda_n=(\frac{n\pi}L)^2$ ; **Neumann** $\Rightarrow$ $\cos\frac{n\pi x}L$, $n\ge0$ (le mode $n=0$ existe : constante).
- Chaleur : $e^{-a^2\lambda_nt}$ (décroît, $u\to0$ en Dirichlet) ; ondes : $\cos/\sin$ de $\frac{n\pi c}Lt$ (pas d'amortissement) ; $\lambda=0$ en ondes $\Rightarrow$ terme **linéaire** en $t$.
- Chaleur : $u\in C^\infty$ pour $t>0$ ; ondes : $u\in C^2$ seulement ; Laplace : $u\in C^\infty$ dans l'ouvert. Barre infinie : $u=\mathcal F^{-1}(\hat fe^{-a^2\alpha^2t})$, noyau gaussien $\frac{e^{-x^2/(1+4a^2t)}}{\sqrt{1+4a^2t}}$ pour $f=e^{-x^2}$.
- Ondes : $a_n\leftrightarrow f$, $\;b_n\frac{n\pi c}L\leftrightarrow g$ (pas $b_n$ directement).
- Rectangle : $\Delta w=0$ $\Rightarrow$ $\cosh/\sinh$ en $y$ ; $b_n=\frac{c_n-a_n\cosh(n\pi M/L)}{\sinh(n\pi M/L)}$.
- Disque : $\Delta=\partial_r^2+\frac1r\partial_r+\frac1{r^2}\partial_\theta^2$ ; **disque plein $\Rightarrow$ pas de $r^{-n}$, pas de $\log r$** ; $a_nR^n=$ coefficient de $\cos n\theta$ dans $\psi$.
- Couronne : on garde $r^{-n}$, $\log r$ ; $n\ge2$ homogène $\Rightarrow$ coefficients nuls (déterminant $\ne0$).
- Neumann sur le disque : $a_0$ **libre** ; $\partial_rv=\frac{xu_x+yu_y}r$.
- $r^n\cos n\theta=\operatorname{Re}(z^n)$, $r^n\sin n\theta=\operatorname{Im}(z^n)$ : $x^2-y^2$, $2xy$, $x^3-3xy^2$, $3x^2y-y^3$ sont harmoniques.
- Demi-plan : décroissance $\Rightarrow$ $e^{-|\alpha|y}$ (jamais $e^{+|\alpha|y}$).
- Unicité (Dirichlet) : la solution trouvée est LA solution (identités de Green, [[04_Theoreme_De_Green]]).

## Pièges

> [!warning] À éviter
> - **Série en cosinus au lieu de sinus** (ou l'inverse) : la CL décide du type de série (Ex. 18.1 corrigé : $f=\cos x-\cos3x$ en Dirichlet se développe en sinus, d'où une série infinie).
> - **Oublier $\frac{L}{n\pi c}$** (ou $\frac{1}{n\pi c}$) dans $b_n$ pour les ondes, ou confondre $\sin\frac{n\pi ct}L$ avec $\sin\frac{n\pi x}L$.
> - **Oublier le mode $n=0$** en Neumann ($\frac{a_0}2$, et $\frac{b_0}2t$ en ondes) ; en Neumann/Laplace le mode $0$ en $x$ est $b_1x+b_0$, pas $\cosh$.
> - **Garder $r^{-n}$ ou $\log r$ dans un disque plein** : solution non bornée en $0$.
> - Imposer la CL en $r=R$ avec $a_n$ au lieu de $a_nR^n$ (oublier la puissance de $R$).
> - Rectangle à 4 côtés non homogènes : ne pas oublier de séparer en $u=v+w$ ; les données doivent s'annuler aux coins.
> - Oublier que $\psi=\varphi\circ f^{-1}$ se simplifie avec $\alpha^2+\beta^2=1$ ; ne pas revenir à $(x,y)$ ($u=v\circ f$, pas $v$).
> - Erreur de signe $-\lambda$ : $w'+a^2\lambda w=0$ et $g''-\lambda g=0$ (Laplace) mais $w''+c^2\lambda w=0$ (ondes).
> - **Normalisation de $\mathcal F$** : le livre prend $\frac1{\sqrt{2\pi}}$ devant, exposant $e^{-i\alpha y}$ ; $\mathcal F(u'')=-\alpha^2\mathcal F(u)$. Ne pas mélanger avec les conventions sans $\sqrt{2\pi}$.
> - Condition $\hat f$ intégrable (barre infinie) : sans elle l'inversion n'est pas justifiée.

## Liens

- [[09_Series_De_Fourier]] : coefficients $\alpha_n,a_n,b_n$ = séries en sinus/cosinus et séries $2\pi$-périodiques.
- [[10_Transformees_De_Fourier]] : barre infinie et demi-plan ; table de transformées pour inverser.
- [[11_Transformees_De_Laplace]] : autre outil pour les EDP en $t$ (non utilisé dans ce chapitre).
- [[12_Applications_EDO]] : Ex. 17.2, 17.3, 17.4 (EDO de Sturm-Liouville, $\cosh/\sinh$, Euler).
- [[01_Operateurs_Differentiels]] : Laplacien en polaires (Ex. 1.4).
- [[04_Theoreme_De_Green]] : identités de Green, unicité de Dirichlet.
- [[08_Appendice_Topologie_Courbes_Surfaces]] : simplement connexe, coordonnées polaires.
- [[_MATH-203]]
