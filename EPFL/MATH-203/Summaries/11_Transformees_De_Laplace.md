---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-22
updated: 2026-12-22
chapters: [16]
source: ["Analyse_Avancee_Pour_Ingenieurs_ed4.pdf"]
tags: [laplace, transformee-de-laplace, abscisse-de-convergence, convolution, formule-d-inversion, residus, table-de-laplace, fonctions-periodiques]
---

# 11 — Transformées de Laplace

> [!info] Scope
> Chapitre 16 du livre (pp. 247-262) : Déf. 16.1 (transformée de Laplace, abscisse de convergence), Thm 16.2 (holomorphie, linéarité, dérivées, intégration, décalage, convolution), Thm 16.3 (formule d'inversion), Ex. 16.4-16.7, table de transformées (16.5, pp. 261-262, 14 lignes).
> **Examinable** : calcul de $\mathfrak L(f)$ et de $\mathfrak L^{-1}(F)$ avec la table et les propriétés (linéarité, dérivée, décalage, convolution), décomposition en éléments simples, inversion par résidus (Ex. 16.7), transformée d'une fonction périodique (Ex. 16.13). **Pour lecture** : preuves de 16.2 et 16.3 (Ex. 16.6-16.12, 16.14), valeurs initiale/finale (Ex. 16.11).
> Prérequis : [[10_Transformees_De_Fourier]] (la formule d'inversion de Laplace s'en déduit), théorème des résidus (ch. 12 du livre). Suite : [[12_Applications_EDO]], [[13_Applications_EDP]].

## Intuition

> [!tip] Fourier d'une fonction que l'on amortit
> $\mathfrak L(f)(z)=\int_0^\infty f(t)e^{-tz}dt$ est, pour $z=\gamma+is$, une transformée de Fourier de $f(t)e^{-\gamma t}$ (nulle pour $t<0$). Le facteur $e^{-\gamma t}$ rend intégrables des fonctions qui explosent ($e^{at}$, $t^2$) : c'est pour cela qu'on a besoin d'un demi-plan $\operatorname{Re}z>\gamma_0$.

> [!tip] Dériver devient multiplier
> $\mathfrak L(f')=z\,\mathfrak L(f)-f(0)$ : une EDO linéaire à coefficients constants devient une équation **algébrique** en $Y(z)$, et les conditions initiales sont déjà incorporées par les termes $f(0),f'(0),\dots$ (c'est tout l'intérêt, [[12_Applications_EDO]]).

> [!tip] Convolution = produit
> $\mathfrak L(f*g)=\mathfrak L(f)\,\mathfrak L(g)$ : la réponse d'un système linéaire à une excitation $f$ est $f$ convoluée avec la réponse impulsionnelle ; en Laplace c'est un simple produit par la « fonction de transfert ».

> [!tip] Où sont les pôles ?
> Les pôles de $F$ dictent le comportement de $f$ : un pôle en $z_j$ donne un terme en $e^{z_jt}$ (fois un polynôme si le pôle est multiple). Tous les pôles à gauche de $\operatorname{Re}z=\gamma$ : c'est pourquoi on ferme le contour à gauche dans l'inversion par résidus.

## Définitions & formules

> [!warning] Conventions du livre
> - Variable complexe notée $z$ (pas $s$ ni $p$), transformée notée $\mathfrak L(f)(z)=F(z)$ ; noyau $e^{-tz}$ ; la lettre $s$ sert de variable réelle dans l'inversion $z=\gamma+is$.
> - Pas de facteur $\frac1{\sqrt{2\pi}}$ dans $\mathfrak L$ (contrairement à la transformée de Fourier du livre, [[10_Transformees_De_Fourier]]).
> - $f$ est **étendue par $0$ pour $t<0$** : la transformée est unilatérale, et la convolution $(f*g)(t)=\int_{-\infty}^{+\infty}f(t-s)g(s)ds=\int_0^tf(t-s)g(s)ds$ n'a **pas** de facteur $\frac1{\sqrt{2\pi}}$ non plus.
> - L'impulsion de Dirac est présentée comme limite $\alpha\to0$ de $f_\alpha$, pas comme distribution.

### Définition (Déf. 16.1)

$f:\mathbb R_+\to\mathbb R$ continue par morceaux, $f\equiv0$ sur $t<0$, et $\gamma_0\in\mathbb R$ tels que $\int_0^\infty|f(t)|e^{-\gamma_0t}dt<\infty$ ($\gamma_0$ : **abscisse de convergence**). Alors
$$\mathfrak L(f)(z)=F(z)=\int_0^{+\infty}f(t)\,e^{-tz}\,dt,\qquad z\in\mathcal O=\{z\in\mathbb C:\operatorname{Re}z>\gamma_0\}.$$
(Le livre note aussi $\overline{\mathcal O}=\{\operatorname{Re}z\ge\gamma_0\}$.)

### Propriétés (Thm 16.2)

Hypothèses : $f,g$ continues par morceaux, nulles pour $t<0$, de même abscisse $\gamma_0$.

| Propriété | Énoncé | Remarque |
|---|---|---|
| (i) holomorphie | $F$ holomorphe dans $\mathcal O$ ; $F'(z)=-\mathfrak L(tf)(z)$ | par récurrence $\mathfrak L(t^nf)=(-1)^nF^{(n)}$ |
| (ii) linéarité | $\mathfrak L(af+bg)=a\mathfrak L(f)+b\mathfrak L(g)$ | $a,b\in\mathbb R$ |
| (iii) dérivée | $\mathfrak L(f')(z)=zF(z)-f(0)$ | $f\in C^1(\mathbb R_+)$, $\int|f'|e^{-\gamma_0t}<\infty$ |
| (iii) dérivée $n$-ième | $\mathfrak L(f^{(n)})(z)=z^nF(z)-\sum_{k=0}^{n-1}z^kf^{(n-k-1)}(0)$ | $n=2$ : $z^2F-zf(0)-f'(0)$ |
| (iv) intégration | $\varphi(t)=\int_0^tf$ : $\mathfrak L(\varphi)(z)=\dfrac{F(z)}z$ | $f\in C(\mathbb R)$, $\gamma_0\ge0$ |
| (v) décalage / échelle | $\varphi(t)=e^{-bt}f(at)$ ($a>0$) : $\mathfrak L(\varphi)(z)=\dfrac1aF\!\Big(\dfrac{z+b}a\Big)$ | valable si $\operatorname{Re}\frac{z+b}a\ge\gamma_0$ |
| (vi) convolution | $\mathfrak L(f*g)(z)=F(z)\,G(z)$ | $G=\mathfrak L(g)$ |

Cas particulier de (v) ($a=1$) : multiplier par $e^{-bt}$ **décale** $z\to z+b$ ; multiplier par $e^{\alpha t}$ : $F(z-\alpha)$ (lignes 8, 9, 12, 13 de la table).

### Formule d'inversion (Thm 16.3)

$f$ continue, $f(0)=0$, $f\equiv0$ pour $t<0$, avec $\int_0^\infty|f|e^{-\gamma t}dt<\infty$ et $\int_{-\infty}^{+\infty}|F(\gamma+is)|ds<\infty$ pour un $\gamma\in\mathbb R$. Alors pour tout $t\in\mathbb R$
$$f(t)=\mathfrak L^{-1}(F)(t)=\frac1{2\pi}\int_{-\infty}^{+\infty}F(\gamma+is)\,e^{(\gamma+is)t}\,ds .$$
Preuve (Ex. 16.14) : $g=fe^{-\gamma t}$ a pour transformée de Fourier $\hat g(s)=\frac1{\sqrt{2\pi}}F(\gamma+is)$, puis inversion de Fourier (Thm 15.3).

### Inversion par résidus (Ex. 16.7)

$F$ holomorphe sur $\mathbb C\setminus\{z_1,\dots,z_n\}$, $\operatorname{Re}z_j<\gamma$, et $|F(z)|\le a/|z|^k$ pour $|z|\ge R$ avec $k>1$. Pour $t>0$ fixé, $\widetilde F(z)=F(z)e^{tz}$ :
$$\mathfrak L^{-1}(F)(t)=\begin{cases}\sum_{j=1}^n\operatorname{R\acute es}_{z_j}\widetilde F&t\ge0\\0&t<0.\end{cases}$$
Idée : contour $\Gamma_{\gamma,r}=C_{\gamma,r}\cup L_{\gamma,r}$ (demi-cercle de rayon $r$ à gauche de $\operatorname{Re}z=\gamma$, plus le segment vertical). Sur $C_{\gamma,r}$, $\operatorname{Re}z\le\gamma$ donc $|e^{tz}|\le e^{\gamma t}$ et l'intégrale $\to0$ quand $r\to\infty$ grâce à $1/|z|^k$, $k>1$ ; il reste $\frac1{2\pi i}\int_{L}\widetilde F\to\frac1{2\pi}\int F(\gamma+is)e^{(\gamma+is)t}ds$.

### Table de transformées (livre, § 16.5, pp. 261-262)

| N° | $f(t)$ | $\mathfrak L(f)(z)=F(z)$ | Domaine |
|---|---|---|---|
| 1 | $f_\alpha(t)=\begin{cases}1/\alpha&t\in[0,\alpha]\\0&\text{sinon}\end{cases}$ (impulsion de Dirac) | $F_\alpha(z)=\dfrac{1-e^{-\alpha z}}{\alpha z}\ \xrightarrow[\alpha\to0]{}\ 1$ | $\forall z$ |
| 2 | $\varepsilon(t)=\begin{cases}1&t\ge0\\0&t<0\end{cases}$ | $\dfrac1z$ | $\operatorname{Re}z>0$ |
| 3 | $e^{-\alpha t}$ | $\dfrac1{z+\alpha}$ | $\operatorname{Re}z>-\alpha$ |
| 4 | $\dfrac{t^n}{n!}$ | $\dfrac1{z^{n+1}}$ | $\operatorname{Re}z>0$ |
| 5 | $t\,e^{-\alpha t}$ | $\dfrac1{(z+\alpha)^2}$ | $\operatorname{Re}z>-\alpha$ |
| 6 | $\sin(\omega t)$ | $\dfrac{\omega}{z^2+\omega^2}$ | $\operatorname{Re}z>0$ |
| 7 | $\cos(\omega t)$ | $\dfrac{z}{z^2+\omega^2}$ | $\operatorname{Re}z>0$ |
| 8 | $e^{\alpha t}\sin(\omega t)$ | $\dfrac{\omega}{(z-\alpha)^2+\omega^2}$ | $\operatorname{Re}z>\alpha$ |
| 9 | $e^{\alpha t}\cos(\omega t)$ | $\dfrac{z-\alpha}{(z-\alpha)^2+\omega^2}$ | $\operatorname{Re}z>\alpha$ |
| 10 | $\sinh(\omega t)$ | $\dfrac{\omega}{z^2-\omega^2}$ | $\operatorname{Re}z>\lvert\omega\rvert$ |
| 11 | $\cosh(\omega t)$ | $\dfrac{z}{z^2-\omega^2}$ | $\operatorname{Re}z>\lvert\omega\rvert$ |
| 12 | $e^{\alpha t}\sinh(\omega t)$ | $\dfrac{\omega}{(z-\alpha)^2-\omega^2}$ | $\operatorname{Re}z>\alpha+\lvert\omega\rvert$ |
| 13 | $e^{\alpha t}\cosh(\omega t)$ | $\dfrac{z-\alpha}{(z-\alpha)^2-\omega^2}$ | $\operatorname{Re}z>\alpha+\lvert\omega\rvert$ |
| 14 | $t\cos(\omega t)$ | $\dfrac{z^2-\omega^2}{(z^2+\omega^2)^2}$ | $\operatorname{Re}z>0$ |

Lignes 1-9 : p. 261 ; lignes 10-14 : p. 262 (toutes vérifiées sur le PDF). Dans la table $\alpha,\omega\in\mathbb R$ et $f=0$ pour $t<0$ partout.

Compléments (déduits de la table et de Thm 16.2) : $\mathfrak L(t\sin\omega t)=\frac{2\omega z}{(z^2+\omega^2)^2}$ (par (i), $-F'$ de la ligne 6) ; $\mathfrak L(e^{\alpha t})=\frac1{z-\alpha}$ (Ex. 16.5, ligne 3 avec $\alpha\to-\alpha$) ; $\mathfrak L(t^ne^{-\alpha t})=\frac{n!}{(z+\alpha)^{n+1}}$.

### Fonctions périodiques (Ex. 16.13)

$f$ de période $T>0$, $\operatorname{Re}z>0$ :
$$\mathfrak L(f)(z)=\frac1{1-e^{-Tz}}\int_0^Tf(t)\,e^{-tz}dt .$$
Preuve : $t=u+nT$, $\int_{nT}^{(n+1)T}=e^{-nTz}\int_0^T$, série géométrique de raison $e^{-Tz}$ ($|e^{-Tz}|<1$).

### Valeurs initiale et finale (Ex. 16.11, pour lecture)

- Si $|f'(t)|e^{-\gamma_0t}\le c$ : $\lim_{\operatorname{Re}z\to+\infty}zF(z)=f(0)$.
- Si $\int_0^\infty|f'|<\infty$ et $\lim_{t\to\infty}f(t)$ existe : $\lim_{z\to0}zF(z)=\lim_{t\to\infty}f(t)$.
- Ex. 16.10 : $|f|e^{-\gamma_0t}\le c\Rightarrow F(z)\to0$ quand $\operatorname{Re}z\to+\infty$ (test de cohérence d'un $F$).

## Méthode

> [!abstract] A. Calculer $\mathfrak L(f)$
> 1. Chercher $f$ dans la table (en réécrivant avec $\sin,\cos,\sinh,\cosh,e^{\alpha t}$).
> 2. Sinon : linéarité (Thm 16.2 (ii)), puis décalage (v) pour un facteur $e^{-bt}$, ou $F'=-\mathfrak L(tf)$ pour un facteur $t$.
> 3. Pour $t^n$ : soit table 4 ($\times n!$), soit dérivée : $f=t^2$, $f(0)=f'(0)=0$, $f''=2$, donc $z^2F=\frac2z$.
> 4. Pour une intégrale ou une dérivée de $f$ : (iii), (iv) ; pour une périodique : formule d'Ex. 16.13.
> 5. Indiquer le demi-plan de convergence.

> [!abstract] B. Calculer $\mathfrak L^{-1}(F)$ sans résidus
> 1. $F$ rationnelle : décomposer en **éléments simples** (réels, quitte à garder $\frac{z-\alpha}{(z-\alpha)^2+\omega^2}$ pour des pôles complexes conjugués).
> 2. Pôles complexes : compléter le carré, $z^2+4z+40=(z+2)^2+36$, puis lignes 8-9 de la table.
> 3. Reconnaître chaque terme dans la table (3, 5, 6, 7, 8, 9, 10-14) ; sommer. Le résultat est valable pour $t\ge0$ ; $f=0$ pour $t<0$.

> [!abstract] C. Calculer $\mathfrak L^{-1}(F)$ par résidus (Ex. 16.7)
> 1. Poser $\widetilde F(z)=F(z)e^{tz}$ ($t>0$ fixé), repérer les pôles $z_j$ (tous à gauche de $\operatorname{Re}z=\gamma$) et leur ordre.
> 2. Pôle simple : $\operatorname{R\acute es}=\lim(z-z_j)\widetilde F$ ; pôle d'ordre $m$ : $\frac1{(m-1)!}\lim\frac{d^{m-1}}{dz^{m-1}}[(z-z_j)^m\widetilde F]$.
> 3. $f(t)=\sum_j\operatorname{R\acute es}_{z_j}\widetilde F$ pour $t\ge0$. Vérifier $|F|\le a/|z|^k$, $k>1$.
> Utile quand la table ne suffit pas (ex. pôle double complexe, $F=\frac{z^2}{(z^2+1)^2}$).

> [!abstract] D. Inverser un produit $F\,G$
> $\mathfrak L^{-1}(FG)=f*g=\int_0^tf(t-s)g(s)ds$ si la décomposition en éléments simples est pénible ; la convolution est commutative.

## Exemples

> [!example] Ex. 16.4-16.6 — Trois transformées de base
> - $f\equiv1$ ($t\ge0$) : tout $\gamma_0>0$ convient ; $\int_0^\infty e^{-tz}dt=\big[-\frac{e^{-tz}}z\big]_0^\infty=\frac1z$ pour $\operatorname{Re}z>0$.
> - $f=e^{at}$, $a\in\mathbb R$ : $\int_0^\infty e^{(a-z)t}dt=\frac1{z-a}$ pour $\operatorname{Re}z>a$.
> - $f=t^2$ : $f(0)=f'(0)=0$, $f''=2$, donc $\mathfrak L(f'')=z^2F-zf(0)-f'(0)=z^2F$ ; or $\mathfrak L(2)=\frac2z$ ; donc $F(z)=\dfrac2{z^3}$ ($\operatorname{Re}z>0$), cohérent avec la ligne 4 ($n=2$, $\frac{t^2}{2}\mapsto\frac1{z^3}$).

> [!example] Ex. 16.7 — Inversion par résidus : $F(z)=\dfrac1{(z+1)(z+2)^2}$
> $\widetilde F=\dfrac{e^{tz}}{(z+1)(z+2)^2}$ ; pôle simple en $-1$, double en $-2$ ; on prend $\gamma=0$.
> - $\operatorname{R\acute es}_{-1}=\lim_{z\to-1}\frac{e^{tz}}{(z+2)^2}=e^{-t}$.
> - $\operatorname{R\acute es}_{-2}=\lim_{z\to-2}\frac d{dz}\frac{e^{tz}}{z+1}=\lim\frac{te^{tz}(z+1)-e^{tz}}{(z+1)^2}=-te^{-2t}-e^{-2t}$.
> - $f(t)=e^{-t}-te^{-2t}-e^{-2t}$ ($t\ge0$), $0$ sinon.
> - Contrôle par éléments simples : $\frac1{(z+1)(z+2)^2}=\frac1{z+1}-\frac1{z+2}-\frac1{(z+2)^2}$, et lignes 3, 5 : $e^{-t}-e^{-2t}-te^{-2t}$ ✓.

> [!example] Ex. 16.3 (corrigé) — Décalage : $f(t)=e^{-2t}(3\cos6t-5\sin6t)$
> Linéarité + lignes 7, 6 : $\mathfrak L(3\cos6t-5\sin6t)=\frac{3z}{z^2+36}-\frac{30}{z^2+36}=\frac{3z-30}{z^2+36}$.
> Multiplication par $e^{-2t}$ ($b=2$, $a=1$ dans (v)) : $z\to z+2$ : $\dfrac{3(z+2)-30}{(z+2)^2+36}=\dfrac{3z-24}{z^2+4z+40}$.

> [!example] Ex. 16.4 (corrigé) — Inverses sans résidus
> - $F=\frac{4z}{z^2+64}$ : ligne 7 avec $\omega=8$ : $f(t)=4\cos(8t)$.
> - $F=\frac z{(z+1)(z+2)}$ : $\frac z{(z+1)(z+2)}=\frac2{z+2}-\frac1{z+1}$ (vérif. : $\frac{2(z+1)-(z+2)}{(z+1)(z+2)}=\frac z{\ldots}$ ✓), donc $f(t)=2e^{-2t}-e^{-t}$.

> [!example] Ex. 16.5 (corrigé) — Pôles doubles complexes : $F=\dfrac{z^2}{(z^2+1)^2}$
> $\widetilde F=\frac{z^2e^{tz}}{(z-i)^2(z+i)^2}$, pôles doubles $\pm i$ ; contour $\gamma=1>0$.
> $\operatorname{R\acute es}_i=\frac d{dz}\Big[\frac{z^2e^{tz}}{(z+i)^2}\Big]_{z=i}=\frac{te^{it}-ie^{it}}4$, $\operatorname{R\acute es}_{-i}=\frac{te^{-it}+ie^{-it}}4$.
> Somme : $\frac t4(e^{it}+e^{-it})+\frac{-i}4(e^{it}-e^{-it})=\frac t2\cos t+\frac12\sin t$, soit $f(t)=\frac t2\cos t+\frac12\sin t$ ($t\ge0$).
> Contrôle avec la table : $\frac{z^2}{(z^2+1)^2}=\frac12\Big[\frac{z^2-1}{(z^2+1)^2}+\frac1{z^2+1}\Big]$, lignes 14 et 6 ✓.

> [!example] Ex. 16.13 (corrigé) — Sinus redressé $2\pi$-périodique
> $f(t)=\sin t$ sur $[0,\pi)$, $0$ sur $[\pi,2\pi)$, $T=2\pi$.
> $\mathfrak L(f)=\frac1{1-e^{-2\pi z}}\int_0^\pi e^{-tz}\sin t\,dt$ ; une primitive est $\frac{e^{-tz}(-z\sin t-\cos t)}{z^2+1}$ ; entre $0$ et $\pi$ : $\frac{e^{-\pi z}+1}{z^2+1}$.
> Comme $1-e^{-2\pi z}=(1-e^{-\pi z})(1+e^{-\pi z})$ :
> $$\mathfrak L(f)(z)=\frac1{(1-e^{-\pi z})(z^2+1)}.$$

> [!example] Ex. 16.1 (corrigé) — Dirac et dérivée de $\mathfrak L$
> - $\cos(kt)$ : deux intégrations par parties donnent $F=\frac1z-\frac{k^2}{z^2}F$, d'où $F=\frac z{z^2+k^2}$ ($\operatorname{Re}z>0$).
> - $te^{\alpha t}$ : $\frac1{(z-\alpha)^2}$ pour $\operatorname{Re}z>\alpha$ (cohérent avec $-\frac d{dz}\frac1{z-\alpha}$).
> - $f_\alpha$ : $\int_0^\alpha\frac1\alpha e^{-tz}dt=\frac{1-e^{-\alpha z}}{\alpha z}\to1$ quand $\alpha\to0$ (développement $e^{-\alpha z}\approx1-\alpha z$, ou l'Hôpital en $\alpha$).

## Réflexes QCM

- $\mathfrak L(1)=\frac1z$ ; $\mathfrak L(e^{at})=\frac1{z-a}$ (**$z-a$**, pas $z+a$) ; $\mathfrak L(t^n)=\frac{n!}{z^{n+1}}$ ; $\mathfrak L(\sin\omega t)=\frac\omega{z^2+\omega^2}$, $\mathfrak L(\cos\omega t)=\frac z{z^2+\omega^2}$ ; $\sinh/\cosh$ : $-\omega^2$ au dénominateur.
- $e^{\alpha t}g(t)\ \Rightarrow\ z\to z-\alpha$ ; $e^{-bt}$ $\Rightarrow$ $z\to z+b$.
- $\mathfrak L(f')=zF-f(0)$, $\mathfrak L(f'')=z^2F-zf(0)-f'(0)$ : les **conditions initiales** apparaissent.
- $\mathfrak L(\int_0^tf)=F/z$ ; $\mathfrak L(tf)=-F'$ ; $\mathfrak L(f*g)=FG$.
- Domaine de convergence : $\operatorname{Re}z>$ (partie réelle du pôle le plus à droite) ; pour $\sinh,\cosh$ : $\operatorname{Re}z>|\omega|$.
- Pôle simple en $z_0$ $\to$ terme $e^{z_0t}$ ; pôle double $\to$ $te^{z_0t}$ ; paire $\alpha\pm i\omega$ $\to$ $e^{\alpha t}\cos/\sin(\omega t)$.
- $\frac{1}{z^2+\omega^2}\mapsto\frac{\sin\omega t}{\omega}$ (diviser par $\omega$).
- $\lim_{\operatorname{Re}z\to\infty}zF(z)=f(0)$ : test de cohérence d'un $F$.
- Périodique : $\frac1{1-e^{-Tz}}\int_0^T$.
- Inversion par résidus : $f=\sum$ résidus de $F e^{tz}$ pour $t\ge0$ ; $f=0$ pour $t<0$.

## Pièges

> [!warning] À éviter
> - Oublier que $f$ est **nulle pour $t<0$** (transformée unilatérale) ; $\mathfrak L^{-1}(F)(t)$ n'est donné que pour $t\ge0$.
> - Confondre $z+\alpha$ et $z-\alpha$ : $e^{-\alpha t}\leftrightarrow\frac1{z+\alpha}$ (ligne 3), $e^{\alpha t}\leftrightarrow\frac1{z-\alpha}$.
> - Oublier $f'(0),f(0)$ dans $\mathfrak L(f'')$, ou leur signe : $z^2F-zf(0)-f'(0)$.
> - Oublier la formule de décalage multiplicative $\frac1aF\big(\frac{z+b}a\big)$ quand $a\ne1$ (facteur $\frac1a$).
> - Lignes 10-13 : $z^2-\omega^2$ (hyperbolique) et non $z^2+\omega^2$ ; ligne 14 : numérateur $z^2-\omega^2$, dénominateur au **carré** $(z^2+\omega^2)^2$.
> - Prendre $\gamma$ à gauche d'un pôle dans l'inversion par résidus : tous les pôles doivent être à gauche de la droite $\operatorname{Re}z=\gamma$ ; vérifier la décroissance $|F|\le a/|z|^k$, $k>1$ ($k=1$ ne suffit pas).
> - Utiliser la convolution de Laplace avec un facteur $\sqrt{2\pi}$ (c'est la convention de Fourier du livre, [[10_Transformees_De_Fourier]]) : ici $\mathfrak L(f*g)=FG$, sans constante.
> - Écrire $\mathfrak L(\sin\omega t)=\frac{1}{z^2+\omega^2}$ (oubli du $\omega$ au numérateur).
> - La table 1 (Dirac) : c'est une limite $\alpha\to0$ de $F_\alpha$, pas une vraie fonction ; $F_\alpha\to1$ pour tout $z$.

## Liens

- [[09_Series_De_Fourier]], [[10_Transformees_De_Fourier]] : la formule d'inversion de Laplace (Thm 16.3) vient de l'inversion de Fourier (Thm 15.3) appliquée à $fe^{-\gamma t}$.
- [[12_Applications_EDO]] : résolution de problèmes de Cauchy par Laplace (dérivée, table).
- [[13_Applications_EDP]] : méthodes de séparation des variables et transformées.
- Théorème des résidus : ch. 12 du livre (Partie II, pas de note).
- Index : [[_MATH-203]]
