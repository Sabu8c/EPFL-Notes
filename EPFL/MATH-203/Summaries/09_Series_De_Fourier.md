---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-22
updated: 2026-12-22
chapters: [14]
source: ["Analyse_Avancee_Pour_Ingenieurs_ed4.pdf"]
tags: [serie-de-fourier, dirichlet, parseval, bessel, serie-en-cosinus, serie-en-sinus, notation-complexe, derivation-terme-a-terme, fonction-periodique]
---

# 09 — Séries de Fourier

> [!info] Scope
> Chapitre 14 du livre (pp. 213-234) : fonctions continues / régulières par morceaux (Déf. 14.1), coefficients et série de Fourier (Déf. 14.2), théorème de Dirichlet (Thm 14.3), parité et notation complexe (Cor. 14.4), dérivation terme à terme (Thm 14.5), intégration terme à terme (Thm 14.6), identité de Parseval (Thm 14.7), séries en cosinus / sinus sur $[0,L]$ (Cor. 14.8, 14.9), Ex. 14.10-14.14, exercices 14.1-14.16 et corrigés.
> **Examinable** : calcul de $a_n,b_n,c_n$ (période $T$ quelconque), usage de la parité, valeur de la somme aux sauts (Dirichlet), sommes de séries numériques via $x$ bien choisi ou Parseval, séries en sinus / cosinus, quand peut-on dériver terme à terme. **Pour lecture** : preuves (Ex. 14.13-14.16 : Bessel, décroissance des coefficients, parité $\Rightarrow$ séries en cos/sin).
> Prérequis : intégration par parties, trigonométrie (produit $\to$ somme), exponentielle complexe. Suite : [[10_Transformees_De_Fourier]] (cas $T\to\infty$), [[12_Applications_EDO]], [[13_Applications_EDP]] (séparation de variables, séries en sinus/cosinus). Index : [[_MATH-203]].

## Intuition

> [!tip] Décomposer en harmoniques
> Une fonction $T$-périodique est une « note » composée : une constante (moyenne $\frac{a_0}2$) plus des sinusoïdes de fréquences $\frac{n}{T}$, $n=1,2,\dots$ (fondamentale, 1re harmonique, ...). Les $a_n,b_n$ mesurent combien de chaque sinusoïde il y a : $a_n$ = « corrélation » de $f$ avec $\cos\frac{2\pi n}Tx$, $b_n$ avec $\sin\frac{2\pi n}Tx$.

> [!tip] Pourquoi la formule des coefficients marche
> Les fonctions $\cos(nx),\sin(nx)$ sont **orthogonales** sur une période : $\int_0^{2\pi}\cos nx\cos mx\,dx=\pi\delta_{nm}$ ($n,m\ge1$), $\int\sin nx\cos mx=0$. Multiplier la série par $\cos kx$ et intégrer ne garde que le terme $a_k\pi$ (Ex. 14.13, suggestion 1). Ce qui explique le facteur $\frac2T$ et la constante $\frac{a_0}2$ (car $\int\cos^20=T\ne\frac T2$).

> [!tip] Saut $\Rightarrow$ moyenne ; lissage $\Rightarrow$ décroissance
> Aux discontinuités la série ne choisit aucun côté : elle converge vers la **moyenne** des limites à gauche et à droite. Plus $f$ est lisse, plus les coefficients décroissent vite : $f\in C^k\Rightarrow|a_n|,|b_n|\le c/n^k$ (Ex. 14.14). Un saut donne $\sim1/n$, un coin $\sim1/n^2$.

> [!tip] Parité = moitié du travail
> $f$ paire $\Rightarrow$ que des cosinus ; $f$ impaire $\Rightarrow$ que des sinus. Sur $[0,L]$ on **choisit** le prolongement (pair ou impair) pour ne garder qu'un type : séries en cosinus / en sinus (Cor. 14.8, 14.9).

## Définitions & formules

### Fonctions admissibles (Déf. 14.1)

$f:\mathbb R\to\mathbb R$ est **continue par morceaux** si sur tout $[a,b]$ il existe une partition $a=a_0<\dots<a_{n+1}=b$ avec $f$ continue sur chaque $(a_i,a_{i+1})$ et limites finies $f(a_i+0)$, $f(a_{i+1}-0)$. Elle est **régulière par morceaux** si en plus $f\in C^1(a_i,a_{i+1})$ avec limites finies de $f'$ aux extrémités. (Ni $|x|^{-1/2}$ ni $\sin\frac1x$ ne conviennent près de $0$.)

### Série de Fourier (Déf. 14.2)

$f$ $T$-périodique ($f(x+T)=f(x)$) et intégrable sur $[0,T]$. Pour $n\in\mathbb N$ :
$$a_n=\frac2T\int_0^Tf(x)\cos\Big(\frac{2\pi n}Tx\Big)dx\ (n\ge0),\qquad b_n=\frac2T\int_0^Tf(x)\sin\Big(\frac{2\pi n}Tx\Big)dx\ (n\ge1).$$
$$F_Nf(x)=\frac{a_0}2+\sum_{n=1}^N\Big[a_n\cos\frac{2\pi n}Tx+b_n\sin\frac{2\pi n}Tx\Big],\qquad Ff(x)=\lim_{N\to\infty}F_Nf(x).$$
Remarque (p. 216) : l'intégrale d'une fonction $T$-périodique sur **n'importe quel** intervalle de longueur $T$ est la même ($\int_a^{a+T}=\int_0^T$), donc on peut prendre $[-\frac T2,\frac T2]$ ou $[-\pi,\pi]$ pour $T=2\pi$.

> [!warning] Conventions du livre
> - Terme constant écrit $\frac{a_0}2$ avec $a_0=\frac2T\int_0^Tf$ : **$\frac{a_0}2$ est la valeur moyenne de $f$**. (Certains textes écrivent $a_0$ avec $\frac1T$.)
> - Facteur $\frac2T$ (pas $\frac1\pi$ sauf pour $T=2\pi$ : $\frac2{2\pi}=\frac1\pi$).
> - Le livre note $\mathfrak F f$ la série de Fourier de $f$ (et $\mathfrak F_c,\mathfrak F_s$ pour cosinus / sinus). La même lettre $\mathfrak F$ désigne la **transformée** de Fourier au ch. 15 ([[10_Transformees_De_Fourier]]) : ne pas confondre.
> - Notation complexe : $c_n=\frac1T\int_0^Tf\,e^{-i\frac{2\pi n}Tx}dx$ (facteur $\frac1T$, **pas** de $\frac1{\sqrt{2\pi}}$ comme à la transformée).

### Théorème de Dirichlet (Thm 14.3)

$f$ $T$-périodique **régulière par morceaux**. Alors $Ff(x)$ existe pour tout $x\in\mathbb R$ et
$$\boxed{Ff(x)=\frac{f(x+0)+f(x-0)}2}\qquad\forall x\in\mathbb R.$$
En particulier $Ff(x)=f(x)$ en tout point de continuité. Si de plus $f$ est **continue**, la convergence est **uniforme**.
La valeur de $f$ aux points de saut n'a donc aucune influence sur la série (Ex. 14.11 : $\frac12$ en $0,\pi,2\pi$).

### Parité et notation complexe (Cor. 14.4)

$f$ $T$-périodique régulière par morceaux. Alors $Ff$ est $T$-périodique et :

| Cas | Conséquence | Série |
| --- | --- | --- |
| (i) $f$ paire | $b_n=0$ | $\frac{a_0}2+\sum a_n\cos\frac{2\pi n}Tx$, $\ a_n=\frac4T\int_0^{T/2}f\cos\frac{2\pi n}Tx\,dx$ |
| (ii) $f$ impaire | $a_n=0$ | $\sum b_n\sin\frac{2\pi n}Tx$, $\ b_n=\frac4T\int_0^{T/2}f\sin\frac{2\pi n}Tx\,dx$ |
| (iii) complexe | $c_n=\frac1T\int_0^Tf(x)e^{-i\frac{2\pi n}Tx}dx$ | $Ff(x)=\sum_{n=-\infty}^{+\infty}c_ne^{i\frac{2\pi n}Tx}$ |

Passage réel $\leftrightarrow$ complexe (démonstration Ex. 14.15, $T=2\pi$) : pour $n\ge1$
$$c_n=\frac{a_n-ib_n}2,\qquad c_{-n}=\frac{a_n+ib_n}2,\qquad c_0=\frac{a_0}2,$$
donc $a_n=c_n+c_{-n}$, $b_n=i(c_n-c_{-n})$. Si $f$ est réelle : $c_{-n}=\overline{c_n}$ (la somme sur $n\in\mathbb Z$ est alors réelle, remarque de l'Ex. 14.4).

### Dérivation, intégration, Parseval

**Thm 14.5 (dérivation terme à terme).** $f$ $T$-périodique, **continue**, $f'$ régulière par morceaux. Alors la série dérivée converge et, $\forall x$,
$$\frac{f'(x+0)+f'(x-0)}2=\sum_{n=1}^\infty\frac{2\pi n}T\Big[b_n\cos\frac{2\pi n}Tx-a_n\sin\frac{2\pi n}Tx\Big].$$

**Thm 14.6 (intégration terme à terme).** $f$ $T$-périodique régulière par morceaux (**continuité non requise**) : on intègre la série terme à terme entre $x_0$ et $x$ ; la convergence est uniforme (à $x_0$ fixé). Attention : si $a_0\ne0$ le terme $\frac{a_0}2(x-x_0)$ n'est pas périodique.

**Thm 14.7 (Parseval).** $f$ $T$-périodique régulière par morceaux :
$$\frac2T\int_0^T\big(f(x)\big)^2dx=\frac{a_0^2}2+\sum_{n=1}^\infty\big(a_n^2+b_n^2\big)\qquad\Big(\Longleftrightarrow\ \frac1T\int_0^T f^2=\sum_{n\in\mathbb Z}|c_n|^2\Big).$$
**Inégalité de Bessel** (Ex. 14.13, $T=2\pi$, $f$ seulement régulière par morceaux) : $\int_0^{2\pi}|f-F_Nf|^2=\int_0^{2\pi}f^2-\pi\big[\frac{a_0^2}2+\sum_{n\le N}(a_n^2+b_n^2)\big]\ge0$, d'où $\frac{a_0^2}2+\sum(a_n^2+b_n^2)\le\frac1\pi\int_0^{2\pi}f^2$ (égalité = Parseval). La 1re formule donne l'**erreur quadratique** de $F_Nf$ sans recalculer l'intégrale de $|f-F_Nf|^2$.

**Décroissance des coefficients (Ex. 14.14).** $f$ $T$-périodique, $C^k$ : $\exists c>0$, $|a_n|,|b_n|\le c/n^k$ (par $k$ intégrations par parties).

### Séries en cosinus et en sinus sur $[0,L]$ (Cor. 14.8, 14.9)

$f:[0,L]\to\mathbb R$ régulière par morceaux. Prolonger $f$ en une fonction $2L$-périodique **paire** (resp. **impaire**) puis appliquer Dirichlet avec $T=2L$ :

| | Formule | Coefficients |
| --- | --- | --- |
| cosinus | $\mathfrak F_cf(x)=\frac{a_0}2+\sum_{n\ge1}a_n\cos\frac{\pi n}Lx$ | $a_n=\frac2L\int_0^Lf(y)\cos\frac{\pi n}Ly\,dy$ |
| sinus | $\mathfrak F_sf(x)=\sum_{n\ge1}b_n\sin\frac{\pi n}Lx$ | $b_n=\frac2L\int_0^Lf(y)\sin\frac{\pi n}Ly\,dy$ |

Dans les deux cas $\mathfrak F_cf(x)=f(x)$ (resp. $\mathfrak F_sf(x)=f(x)$) en tout $x\in(0,L)$ où $f$ est continue. Les fréquences sont $\frac{\pi n}L=\frac{2\pi n}{2L}$ : **$T=2L$**.

### Séries de référence (issues des exemples et corrigés)

| $f$ (période $2\pi$) | Série de Fourier | Où |
| --- | --- | --- |
| $\cos x$ | $\cos x$ (un seul terme) | Ex. 14.10 |
| $1$ sur $[0,\pi)$, $0$ sur $[\pi,2\pi)$ | $\frac12+\frac2\pi\sum_{n\ge0}\frac{\sin((2n+1)x)}{2n+1}$ | Ex. 14.11 |
| $\frac x2$ sur $(-\pi,\pi)$ | $\sum_{n\ge1}\frac{(-1)^{n-1}}n\sin nx$ | Ex. 14.12 |
| $\frac{\pi-x}2$ sur $(0,2\pi)$ | $\sum_{n\ge1}\frac{\sin nx}n$ | Ex. 14.14 |
| $(x-\pi)^2$ sur $[0,2\pi]$ | $\frac{\pi^2}3+\sum_{n\ge1}\frac{4\cos nx}{n^2}$ | Ex. 14.2 (corrigé) |
| $\lvert x\rvert$ sur $[-\pi,\pi]$ | $\frac\pi2-\frac4\pi\sum_{k\ge0}\frac{\cos((2k+1)x)}{(2k+1)^2}$ | Ex. 14.7 (corrigé) |
| $\lvert\cos x\rvert$ | $\frac2\pi+\frac4\pi\sum_{k\ge1}\frac{(-1)^{k+1}}{4k^2-1}\cos 2kx$ | Ex. 14.8 (corrigé) |
| $x(\pi-x)$ sur $[0,\pi]$, prolongée impaire | $\frac8\pi\sum_{k\ge1}\frac{\sin((2k-1)x)}{(2k-1)^3}$ | Ex. 14.5 (corrigé) |

## Méthode

> [!abstract] A. Série de Fourier d'une fonction $T$-périodique
> 1. Identifier $T$ et la fonction **sur une période** ; tracer le graphe sur $\mathbb R$ (périodicité, sauts, parité).
> 2. Chercher la parité : paire $\Rightarrow b_n=0$, impaire $\Rightarrow a_n=0$ (et $a_0=0$). Sinon, une fonction $f-c$ ou $f(x)-x$ peut devenir paire/impaire.
> 3. Calculer $a_0$ (moyenne $\times2$) **séparément** : la formule générale de $a_n$ ne marche en général pas pour $n=0$ (division par $n$).
> 4. Calculer $a_n,b_n$ pour $n\ge1$ par intégration par parties (polynôme $\times$ trig) ou produit $\to$ somme ($\cos a\cos b=\frac12[\cos(a-b)+\cos(a+b)]$, etc.). Utiliser $\cos n\pi=(-1)^n$, $\sin n\pi=0$, $\sin\frac{n\pi}2$ et $\cos\frac{n\pi}2$ selon $n\bmod4$.
> 5. Écrire la série, séparer les cas pair/impair en $n$ si nécessaire ($n=2k+1$).
> 6. **Vérifier** (Dirichlet) : continuité de $f$ $\Rightarrow$ $Ff=f$ ; saut $\Rightarrow$ moyenne.

> [!abstract] B. Calculer une somme numérique
> - **Par évaluation** en un point $x_0$ bien choisi (où $\cos nx_0,\sin nx_0$ prennent des valeurs simples : $0,\frac\pi2,\pi$) en utilisant $Ff(x_0)=\frac{f(x_0+0)+f(x_0-0)}2$.
> - **Par Parseval** pour les sommes de **carrés** ($\sum\frac1{n^2},\sum\frac1{n^4},\sum\frac1{n^6}$) : $\frac{a_0^2}2+\sum(a_n^2+b_n^2)=\frac2T\int f^2$.
> - Partir d'une série de $\sum\frac1{n^{2m}}$ impaire en $n$ : $\sum_{n\text{ pair}}=\frac1{2^{2m}}\sum_n$ ; donc $\sum_{\text{impair}}=\big(1-\frac1{2^{2m}}\big)\sum_{\text{tous}}$ (Ex. 14.7).

> [!abstract] C. Peut-on dériver terme à terme ?
> Il faut $f$ **continue sur $\mathbb R$ (périodique, donc $f(0)=f(T)$ pour le prolongement)** et $f'$ régulière par morceaux. Le test : le prolongement périodique de $f$ a-t-il un saut ? Si oui, non (Ex. 14.14). Sinon la série dérivée converge vers $\frac{f'(x+0)+f'(x-0)}2$.

> [!abstract] D. Série en sinus ou en cosinus sur $[0,L]$
> 1. Choisir sinus (prolongement impair, valeurs au bord imposées à $0$) ou cosinus (prolongement pair).
> 2. $T=2L$ ; $b_n=\frac2L\int_0^Lf(y)\sin\frac{\pi n}Ly\,dy$ (resp. $a_n$ avec $\cos$).
> 3. Vérifier la continuité du prolongement aux bords : pour un sinus, il faut $f(0)=f(L)=0$ pour que le prolongement soit continu.

> [!abstract] E. Notation complexe
> $c_n=\frac1T\int_0^Tfe^{-i\frac{2\pi n}Tx}dx$ ; calculer $c_0$ à part ($=$ moyenne) ; pour $n\ne0$ intégrer par parties ($\int xe^{-i\omega x}dx=\frac{xe^{-i\omega x}}{-i\omega}+\frac1{i\omega}\int e^{-i\omega x}dx$, le dernier terme s'annule sur une période). Retrouver $a_n=c_n+c_{-n}$, $b_n=i(c_n-c_{-n})$ si besoin.

## Exemples

> [!example] Ex. 14.11 — Créneau et somme de Leibniz
> $f=1$ sur $[0,\pi)$, $0$ sur $[\pi,2\pi)$, $T=2\pi$.
> - $a_0=\frac1\pi\int_0^\pi dx=1$ ; $a_n=\frac1\pi\int_0^\pi\cos nx\,dx=\frac1\pi\frac{\sin n\pi}n=0$ ($n\ge1$).
> - $b_n=\frac1\pi\int_0^\pi\sin nx\,dx=\frac1\pi\Big[\frac{1-\cos nx}n\Big]$ évalué en $\pi$ : $b_n=\frac{1-(-1)^n}{n\pi}$, donc $0$ ($n$ pair) et $\frac2{n\pi}$ ($n$ impair).
> - Dirichlet : $Ff(x)=\frac12+\frac2\pi\sum_{n\ge0}\frac{\sin((2n+1)x)}{2n+1}=\begin{cases}1&x\in(0,\pi)\\0&x\in(\pi,2\pi)\\\frac12&x=0,\pi,2\pi\end{cases}$
> - $x=\frac\pi2$ : $\sin\big((2n+1)\frac\pi2\big)=(-1)^n$, et $Ff(\frac\pi2)=1$, donc $1=\frac12+\frac2\pi\sum\frac{(-1)^n}{2n+1}$, soit $\sum_{n\ge0}\frac{(-1)^n}{2n+1}=\frac\pi4$.

> [!example] Ex. 14.12 — Rampe impaire et $\sum\frac1{n^2}$ par Parseval
> $f(x)=\frac x2$ sur $(-\pi,\pi)$, $f(\pm\pi)=0$, $T=2\pi$. Impaire $\Rightarrow a_n=0$.
> - $b_n=\frac2\pi\int_0^\pi\frac x2\sin nx\,dx=\frac1\pi\Big(\big[-\frac{x\cos nx}n\big]_0^\pi+\frac1n\int_0^\pi\cos nx\,dx\Big)=\frac1\pi\cdot\frac{-\pi(-1)^n}n=\frac{(-1)^{n-1}}n.$
> - $Ff(x)=f(x)=\sum_{n\ge1}\frac{(-1)^{n-1}}n\sin nx$ sur $(-\pi,\pi)$ (continuité) et $Ff(\pm\pi)=0=f(\pm\pi)$ (moyenne des limites $\pm\frac\pi2$).
> - Parseval : $\sum_{n\ge1}b_n^2=\sum\frac1{n^2}=\frac1\pi\int_{-\pi}^\pi\frac{x^2}4dx=\frac1\pi\cdot\frac{2\pi^3}{12}=\frac{\pi^2}6.$

> [!example] Ex. 14.13 — Série en sinus d'un triangle ; dérivation
> $f(x)=x$ sur $[0,\frac\pi2]$, $\pi-x$ sur $(\frac\pi2,\pi]$, $L=\pi$ (donc $T=2\pi$).
> - $b_n=\frac2\pi\int_0^\pi f\sin nx\,dx=\frac4{n^2\pi}\sin\frac{n\pi}2$ ; $b_{2n}=0$, $b_{2n+1}=\frac{4(-1)^n}{(2n+1)^2\pi}$.
> - $\mathfrak F_sf(x)=\sum_{n\ge0}\frac{4(-1)^n}{(2n+1)^2\pi}\sin((2n+1)x)$, égale à $f$ sur $[0,\pi]$ (continue).
> - Dérivation : le prolongement impair $2\pi$-périodique est continu ($f(0)=f(\pi)=0$) et sa dérivée est régulière par morceaux, donc Thm 14.5 : pour $x\in(0,\pi)$, $x\ne\frac\pi2$, $f'(x)=\sum_{n\ge0}\frac{4(-1)^n}{(2n+1)\pi}\cos((2n+1)x)$ (on a bien $(2n+1)\cdot b_{2n+1}$). En $x=\frac\pi2$ la somme vaut $0=\frac{1+(-1)}2$.

> [!example] Ex. 14.14 — Quand la dérivation échoue
> $f$ $4\pi$-périodique, $f(x)=\frac{\pi-x}2$ sur $(0,2\pi)$, $f(x)=-\frac{\pi+x}2$ sur $(-2\pi,0)$, $f=0$ en $0,\pm2\pi$. Impaire $\Rightarrow a_n=0$ ; $b_n=\frac1\pi\int_0^{2\pi}\frac{\pi-x}2\sin nx\,dx=\frac1n$ (car $\int_0^{2\pi}(\pi-x)\sin nx\,dx=\frac{2\pi}n$). Série : $Ff=f=\sum\frac{\sin nx}n$ sur $[-2\pi,2\pi]$.
> Dériver terme à terme donnerait $\sum_{n\ge1}\cos nx$ qui **diverge** (le terme général ne tend pas vers $0$), alors que $f'(x)=-\frac12$. Thm 14.5 inapplicable : $f$ saute de $-\frac\pi2$ à $\frac\pi2$ en $x=2m\pi$. (Remarque : cette $f$ est en fait $2\pi$-périodique ; le livre écrit la série avec les harmoniques $\sin(nx)$, qui sont les harmoniques d'indice $2n$ de la base $4\pi$-périodique.)

> [!example] Ex. 14.2 (corrigé) — $(x-\pi)^2$ : $\zeta(2)$ et série alternée
> $f=(x-\pi)^2$ sur $[0,2\pi)$, $T=2\pi$, $y=x-\pi$ : $f$ est paire en $y$, $b_n=0$.
> - $a_0=\frac1\pi\int_{-\pi}^\pi y^2dy=\frac{2\pi^2}3$ ; $a_n=\frac{(-1)^n}\pi\int_{-\pi}^\pi y^2\cos ny\,dy=\frac4{n^2}$ (car $\int_{-\pi}^\pi y^2\cos ny\,dy=\frac{4\pi(-1)^n}{n^2}$).
> - $Ff(x)=\frac{\pi^2}3+\sum_{n\ge1}\frac{4\cos nx}{n^2}=f(x)$ sur $[0,2\pi]$ (continue, $f(0)=f(2\pi)=\pi^2$).
> - $x=0$ : $\pi^2=\frac{\pi^2}3+4\sum\frac1{n^2}\Rightarrow\sum_{n\ge1}\frac1{n^2}=\frac{\pi^2}6$.
> - $x=\pi$ ($f(\pi)=0$) : $0=\frac{\pi^2}3+4\sum\frac{(-1)^n}{n^2}\Rightarrow\sum_{n\ge1}\frac{(-1)^n}{n^2}=-\frac{\pi^2}{12}$.

> [!example] Ex. 14.7 (corrigé) — $|x|$, $\sum\frac1{n^4}=\frac{\pi^4}{90}$
> $f=|x|$ sur $[-\pi,\pi)$, paire : $b_k=0$, $a_0=\frac2\pi\int_0^\pi x\,dx=\pi$, $a_k=\frac2\pi\int_0^\pi x\cos kx\,dx=\frac2{\pi k^2}[(-1)^k-1]$, soit $0$ ($k$ pair) et $-\frac4{\pi k^2}$ ($k$ impair). Donc $Ff(x)=\frac\pi2-\frac4\pi\sum_{k\ge0}\frac{\cos((2k+1)x)}{(2k+1)^2}$.
> Parseval ($T=2\pi$) : $\frac1\pi\int_{-\pi}^\pi x^2dx=\frac{2\pi^2}3=\frac{\pi^2}2+\frac{16}{\pi^2}\sum_{k\ge0}\frac1{(2k+1)^4}$, d'où $\frac{16}{\pi^2}S_{imp}=\frac{\pi^2}6$ et $S_{imp}=\frac{\pi^4}{96}$.
> Tous les $n$ : $S=S_{imp}+\sum\frac1{(2k)^4}=S_{imp}+\frac S{16}$, donc $\frac{15}{16}S=\frac{\pi^4}{96}$ et $\sum_{n\ge1}\frac1{n^4}=\frac{\pi^4}{90}$.

> [!example] Ex. 14.4 (corrigé) — Notation complexe, $T=2$
> $f(t)=t$ sur $[0,2)$, $T=2$, $\frac{2\pi n}T=\pi n$. $c_0=\frac12\int_0^2t\,dt=1$ ; pour $n\ne0$ : $c_n=\frac12\int_0^2te^{-i\pi nt}dt=\frac12\Big[\frac{te^{-i\pi nt}}{-i\pi n}\Big]_0^2+\frac1{2i\pi n}\int_0^2e^{-i\pi nt}dt=\frac12\cdot\frac{2}{-i\pi n}+0=\frac{i}{\pi n}$ (car $e^{-2i\pi n}=1$ et l'intégrale de l'exponentielle sur une période est nulle).
> $Ff(x)=1+\frac i\pi\sum_{n\ne0}\frac{e^{i\pi nx}}n$. En regroupant $\pm n$ : $\frac i{\pi n}\big(e^{i\pi nx}-e^{-i\pi nx}\big)=-\frac2{\pi n}\sin\pi nx$, soit $Ff(x)=1-\frac2\pi\sum_{n\ge1}\frac{\sin\pi nx}n$ (valeur $1$ en $x=0$ : moyenne de $0$ et $2$ ✓).

> [!example] Ex. 14.12 bis (exercice, corrigé) — Erreur de $F_3f$ et Bessel
> $f=x+\pi$ sur $[-\pi,\pi)$, $T=2\pi$ ; $F_3f=\pi+2\sin x-\sin2x+\frac23\sin3x$. En $x=\frac\pi2$ : $\pi+2-0-\frac23=\pi+\frac43$, $f(\frac\pi2)=\frac{3\pi}2$. En $x=\pm\pi$ : $F_3f=\pi$ (moyenne), $f(-\pi)=0$, d'où écart $-\pi$.
> Erreur quadratique : $\int_0^{2\pi}|f-F_3f|^2=\int_{-\pi}^\pi(x+\pi)^2dx-\pi\Big[\frac{(2\pi)^2}2+4+1+\frac49\Big]=\frac{8\pi^3}3-2\pi^3-\frac{49\pi}9=\frac{2\pi^3}3-\frac{49\pi}9\approx3.567.$

## Réflexes QCM

- Convergence : en $x$ de continuité $Ff(x)=f(x)$ ; en un saut : **moyenne** $\frac{f(x^+)+f(x^-)}2$ ; valeur de $f$ au saut : sans importance.
- $f$ paire $\Rightarrow b_n=0$ ; impaire $\Rightarrow a_n=0$ **et** $a_0=0$ ; $|x|,x^2,\cos$ : paires ; $x,x^3,\sin$ : impaires.
- Constante $f\equiv c$ : $a_0=2c$, $\frac{a_0}2=c$, tous les autres $=0$.
- $\sum_{\mathbb Z}|c_n|^2=\frac1T\int_0^Tf^2$ ; $\frac{a_0^2}2+\sum(a_n^2+b_n^2)=\frac2T\int_0^Tf^2$ (même chose, facteur $2$).
- Valeurs classiques : $\sum\frac1{n^2}=\frac{\pi^2}6$, $\sum\frac{(-1)^{n-1}}{n^2}=\frac{\pi^2}{12}$, $\sum_{n\ge0}\frac1{(2n+1)^2}=\frac{\pi^2}8$, $\sum\frac1{n^4}=\frac{\pi^4}{90}$, $\sum_{n\ge0}\frac1{(2n+1)^4}=\frac{\pi^4}{96}$, $\sum\frac1{(2k-1)^6}=\frac{\pi^6}{960}$, $\sum\frac{(-1)^n}{2n+1}=\frac\pi4$, $\sum_{k\ge1}\frac1{4k^2-1}=\frac12$.
- Période de $\sin(3t)$ : $\frac{2\pi}3$ ; de $\cos^2x$ : $\pi$ ; $\cos^2x=\frac12+\frac12\cos2x$ donne directement $a_0=1,a_2=\frac12$ ; Parseval : $\int_{-\pi}^\pi\cos^4x\,dx=\pi\big(\frac{a_0^2}2+a_2^2\big)=\pi\big(\frac12+\frac14\big)=\frac{3\pi}4$ (Ex. 14.6).
- Série en sinus sur $[0,L]$ : fréquences $\frac{\pi n}L$, $\sin\frac{\pi n}Lx$ s'annule en $0$ et $L$ ; série en cosinus : dérivée nulle aux bords.
- Dériver terme à terme : seulement si $f$ continue (raccord $f(0)=f(T)$) ; intégrer : toujours permis (régulière par morceaux).
- $\sin\frac{n\pi}2$ : $0,1,0,-1$ pour $n\equiv0,1,2,3\pmod4$ ; $\cos n\pi=(-1)^n$.
- Complexe : $c_n=\frac{a_n-ib_n}2$, $c_{-n}=\overline{c_n}$ ($f$ réelle), $c_0=\frac{a_0}2$.

## Pièges

> [!warning] À éviter
> - **Oublier le $\frac12$** devant $a_0$ dans la série (ou prendre $a_0$ sans $\frac2T$ : le terme constant est la **moyenne**).
> - Utiliser $\frac1\pi$ au lieu de $\frac2T$ quand $T\ne2\pi$, ou $\frac{2\pi n}T$ remplacé par $n$. Pour $[0,L]$ en sinus/cosinus : $\frac{\pi n}L$ (pas $\frac{2\pi n}L$).
> - Supposer $Ff(x_0)=f(x_0)$ en un saut ; écrire $f(x_0)$ au lieu de la moyenne dans l'équation d'une somme numérique.
> - Dériver terme à terme une fonction discontinue (Ex. 14.14) ou dont le prolongement périodique saute ($x$ sur $[0,2\pi)$). Une série en sinus d'une $f$ avec $f(0)\ne0$ converge vers $0$ en $x=0$, pas vers $f(0)$.
> - Appliquer $a_n$ de la formule générale à $n=0$ (division par $0$) : toujours refaire $a_0$.
> - Mélanger Parseval réel et complexe : $\frac2T\int f^2=\frac{a_0^2}2+\sum(a^2+b^2)$ mais $\frac1T\int f^2=\sum|c_n|^2$ ; oublier que $\sum_{n\in\mathbb Z}$ compte $n$ et $-n$.
> - Utiliser $\frac4T\int_0^{T/2}$ (symétrisation) sans que $f$ soit réellement paire/impaire **sur la période centrée en $0$** ; vérifier la parité de la fonction prolongée, pas seulement de la formule sur $[0,T)$.
> - Croire que $\frac{a_0}2+\sum\dots$ converge uniformément pour toute $f$ : l'uniformité exige $f$ continue (Thm 14.3 (ii)) ; avec saut, phénomène de Gibbs.
> - Confondre $\mathfrak F$ (série) et $\mathfrak F$ (transformée, [[10_Transformees_De_Fourier]]).

## Liens

- [[10_Transformees_De_Fourier]] : passage $T\to\infty$ ; mêmes idées (Parseval $\leftrightarrow$ Plancherel, dérivation $\leftrightarrow$ multiplication par $i\alpha$).
- [[11_Transformees_De_Laplace]] : autre outil pour les EDO linéaires.
- [[12_Applications_EDO]] : réponse d'un système à une excitation périodique (série de Fourier).
- [[13_Applications_EDP]] : séries en sinus / cosinus (équation de la chaleur, des ondes sur un intervalle).
- Index : [[_MATH-203]]
