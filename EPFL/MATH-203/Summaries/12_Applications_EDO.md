---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-22
updated: 2026-12-22
chapters: [17]
source: ["Analyse_Avancee_Pour_Ingenieurs_ed4.pdf"]
tags: [edo, probleme-de-cauchy, laplace, sturm-liouville, valeurs-propres, serie-de-fourier, equation-aux-differences, convolution, periodique]
---

# 12 — Applications aux équations différentielles ordinaires

> [!info] Scope
> Chapitre 17 du livre (pp. 263-284) : 17.1 problème de Cauchy par Laplace (Ex. 17.1, 17.2), 17.2 problème de Sturm-Liouville (Ex. 17.3, 17.4), 17.3 problèmes résolus par Fourier : EDO périodique (Ex. 17.5), équation aux différences-différentielles (Ex. 17.6), équation intégrale de convolution (Ex. 17.7). Exercices 17.1-17.12 et corrigés.
> **Examinable** : résolution d'un problème de Cauchy par Laplace, valeurs propres de $y''+\lambda y=0$ avec conditions au bord (Dirichlet, Neumann, périodique), solution $2\pi$-périodique par identification des coefficients de Fourier (retards $t-\pi$, $t-\pi/2$ compris), équation de convolution par Fourier. **Pour lecture** : série de puissances de l'équation d'Airy (Ex. 17.12), équation d'Euler (Ex. 17.4 des exercices). Le livre précise que la démarche n'est pas rigoureuse (résultat correct, justifiable) ; on vérifie la solution trouvée.
> Prérequis : [[09_Series_De_Fourier]], [[10_Transformees_De_Fourier]], [[11_Transformees_De_Laplace]] (table). Suite : [[13_Applications_EDP]].

## Intuition

> [!tip] Trois outils, trois types de problèmes
> - **Laplace** : condition initiale en $t=0$ ($y(0),y'(0)$ donnés), $t>0$, second membre quelconque : l'EDO devient une fraction rationnelle à inverser.
> - **Séries de Fourier** : le problème est **périodique** (ou sur $(0,L)$ avec conditions au bord) : chaque harmonique $e^{int}$ est un vecteur propre de $\frac{d}{dt}$ et du retard, donc l'équation se découple mode par mode.
> - **Transformée de Fourier** : équation sur $\mathbb R$ entière avec convolution : $\widehat{f*x}=\sqrt{2\pi}\hat f\hat x$ la transforme en équation algébrique.

> [!tip] Sturm-Liouville : « cordes qui vibrent »
> $y''+\lambda y=0$ avec conditions au bord n'a de solution non nulle que pour des $\lambda$ particuliers (valeurs propres) : ce sont les fréquences propres $(n\pi/L)^2$ d'une corde. Les solutions $\sin\frac{n\pi}Lx$ ou $\cos\frac{n\pi}Lx$ sont les fonctions propres, base du développement en série de Fourier utilisée en [[13_Applications_EDP]].

> [!tip] Pourquoi un retard ne gêne pas
> $x(t-\pi)$ sur les harmoniques : $\cos(nt-n\pi)=(-1)^n\cos nt$, $\sin(nt-n\pi)=(-1)^n\sin nt$ : le retard $\pi$ n'est qu'un signe $(-1)^n$ ; le retard $\pi/2$ mélange $\cos$ et $\sin$ selon $n\bmod4$.

> [!tip] Résonance = dénominateur nul
> Les formules $a_n=\frac{\alpha_n}{k-mn^2}$ s'effondrent si $k/m=n^2$ (résonance) : c'est la condition d'existence de la méthode (hypothèse $k/m\ne n^2$ du livre).

## Définitions & formules

> [!warning] Conventions du livre
> - Série de Fourier $2\pi$-périodique : $f(t)=\frac{a_0}2+\sum_{n\ge1}(a_n\cos nt+b_n\sin nt)$ (notations $\alpha_n,\beta_n$ pour $f$, $a_n,b_n$ pour l'inconnue). Pour une période $T$ : $\cos\frac{2\pi n}Tt,\ \sin\frac{2\pi n}Tt$ ([[09_Series_De_Fourier]]).
> - Transformée de Fourier **avec $\frac1{\sqrt{2\pi}}$**, noyau $e^{-i\alpha t}$ (variable $\alpha$) : $\hat f(\alpha)=\frac1{\sqrt{2\pi}}\int f(t)e^{-i\alpha t}dt$ ; convolution $(f*g)(t)=\int f(t-\tau)g(\tau)d\tau$ sans facteur, donc $\widehat{f*g}=\sqrt{2\pi}\hat f\hat g$ ([[10_Transformees_De_Fourier]]).
> - Laplace : $\mathfrak L(f)(z)=\int_0^\infty f(t)e^{-tz}dt$, variable $z$ ([[11_Transformees_De_Laplace]]).

### 17.1 Problème de Cauchy (Ex. 17.1)

$$\begin{cases}a_2y''+a_1y'+a_0y=f(t),\ t>0\\y(0)=y_0,\ y'(0)=y_1\end{cases}\quad(a_2\ne0).$$
Avec $Y=\mathfrak L(y)$, $F=\mathfrak L(f)$, $\mathfrak L(y')=zY-y_0$, $\mathfrak L(y'')=z^2Y-zy_0-y_1$ :
$$Y(z)=\frac{F(z)+a_2y_0z+a_2y_1+a_1y_0}{a_2z^2+a_1z+a_0},\qquad y=\mathfrak L^{-1}(Y).$$
Ordre $n$ (Ex. 17.1 des exercices) : $a_n y^{(n)}+\dots+a_0y=f$, $y^{(k)}(0)=y_k$ ($k\le n-1$) :
$$Y(z)=\frac{F(z)+\sum_{l=1}^n\sum_{k=0}^{l-1}a_lz^ky_{l-k-1}}{\sum_{l=0}^na_lz^l}.$$
Le problème de Cauchy a en général une et une seule solution : celle trouvée est la solution.

**Oscillateur libre (Ex. 17.2)** : $y''+\lambda y=0$, $y(0)=y_0$, $y'(0)=y_1$, $Y=\frac{y_0z+y_1}{z^2+\lambda}$ :

| Cas | Solution |
|---|---|
| $\lambda=0$ | $y=y_0+y_1t$ |
| $\lambda<0$ | $y=y_0\cosh(t\sqrt{-\lambda})+\dfrac{y_1}{\sqrt{-\lambda}}\sinh(t\sqrt{-\lambda})$ |
| $\lambda>0$ | $y=y_0\cos(t\sqrt\lambda)+\dfrac{y_1}{\sqrt\lambda}\sin(t\sqrt\lambda)$ |

### 17.2 Problème de Sturm-Liouville (Ex. 17.3, 17.4)

Chercher $\lambda\in\mathbb R$ et $y\not\equiv0$ avec $y''+\lambda y=0$ sur $(0,L)$ ; on part de l'Ex. 17.2 et on impose la condition en $L$.

| Conditions au bord | $\lambda=0$ | $\lambda<0$ | $\lambda>0$ | Valeurs propres / fonctions propres |
|---|---|---|---|---|
| Dirichlet $y(0)=y(L)=0$ (Ex. 17.3) | $y=y_1x$, $y(L)=0\Rightarrow y\equiv0$ | $y=\frac{y_1}{\sqrt{-\lambda}}\sinh(x\sqrt{-\lambda})$, $\sinh L\sqrt{-\lambda}\neq0\Rightarrow y\equiv0$ | $y=\frac{y_1}{\sqrt\lambda}\sin(x\sqrt\lambda)$, $\sin L\sqrt\lambda=0$ | $\lambda_n=\big(\frac{n\pi}L\big)^2$, $n\ge1$ ; $y_n=\alpha_n\sin\frac{n\pi}Lx$ |
| Neumann $y'(0)=y'(L)=0$ (Ex. 17.4) | $y\equiv y_0$ : **solution non triviale** | $y=y_0\cosh(x\sqrt{-\lambda})$, $y'(L)=y_0\sqrt{-\lambda}\sinh L\sqrt{-\lambda}=0\Rightarrow y_0=0$ | $y=y_0\cos(x\sqrt\lambda)$, $\sin L\sqrt\lambda=0$ | $\lambda_n=\big(\frac{n\pi}L\big)^2$, $n\ge0$ ; $y_n=\beta_n\cos\frac{n\pi}Lx$ |
| Périodique sur $(0,2\pi)$ : $y(0)=y(2\pi)$, $y'(0)=y'(2\pi)$ (Ex. 17.2 des exercices) | $y=y_0$ constante | impossible ($y\equiv0$) | $\mu=\sqrt\lambda\in\mathbb N$ | $\lambda=n^2$, $n\ge0$ ; $y=\alpha_n\cos nx+\beta_n\sin nx$ (deux fonctions propres par $n\ge1$) |

Remarque : $\lambda<0$ ne donne jamais de solution non triviale ; la **différence Dirichlet/Neumann** est que $\lambda=0$ est valeur propre seulement pour Neumann.

### 17.3 Problèmes résolus par Fourier

**(a) EDO périodique (Ex. 17.5).** $f\in C^1$, $2\pi$-périodique, $f=\frac{\alpha_0}2+\sum(\alpha_n\cos nt+\beta_n\sin nt)$. Problème $my''+ky=f$, $y(0)=y(2\pi)$, $y'(0)=y'(2\pi)$ ($m\ne0$). On pose $y=\frac{a_0}2+\sum(a_n\cos nt+b_n\sin nt)$, $y''=\sum-n^2(a_n\cos nt+b_n\sin nt)$, et par identification
$$a_0=\frac{\alpha_0}k,\qquad a_n=\frac{\alpha_n}{k-mn^2},\qquad b_n=\frac{\beta_n}{k-mn^2}\qquad(k/m\ne n^2,\ \forall n\in\mathbb N).$$

**(b) Retard $\pi$ (Ex. 17.6).** $x(t)+\alpha x(t-\pi)=f(t)$, $x(0)=x(2\pi)$, $\alpha\ne\pm1$. Comme $x(t-\pi)=\frac{a_0}2+\sum(-1)^n(a_n\cos nt+b_n\sin nt)$ :
$$a_0=\frac{\alpha_0}{1+\alpha},\qquad a_n=\frac{\alpha_n}{1+\alpha(-1)^n},\qquad b_n=\frac{\beta_n}{1+\alpha(-1)^n}.$$

**(c) Équation de convolution sur $\mathbb R$ (Ex. 17.7).** $x+c\,(f*x)=f$ : $\hat x+c\sqrt{2\pi}\hat f\hat x=\hat f$, donc $\hat x=\dfrac{\hat f}{1+c\sqrt{2\pi}\hat f}$ puis $x=\mathcal F^{-1}(\hat x)$ (tables de [[10_Transformees_De_Fourier]]).

## Méthode

> [!abstract] A. Problème de Cauchy par Laplace
> 1. Poser $Y=\mathfrak L(y)$, $F=\mathfrak L(f)$ (table, [[11_Transformees_De_Laplace]]).
> 2. Appliquer $\mathfrak L$ terme à terme : $y'\to zY-y(0)$, $y''\to z^2Y-zy(0)-y'(0)$ ; **injecter les conditions initiales**.
> 3. Isoler $Y(z)=\frac{\text{numérateur}}{a_2z^2+a_1z+a_0}$.
> 4. Décomposer en éléments simples (ou, pour un facteur répété comme $(z^2+1)^2$, utiliser $\frac1{(z^2+1)^2}=\frac12\big[\frac1{z^2+1}-\frac{z^2-1}{(z^2+1)^2}\big]$ et la ligne 14 de la table).
> 5. Inverser avec la table ; **vérifier** $y(0),y'(0)$ et l'équation.

> [!abstract] B. Valeurs propres (Sturm-Liouville)
> 1. Résoudre $y''+\lambda y=0$ avec la condition en $0$ ($y(0)=0$ ou $y'(0)=0$) : trois cas $\lambda=0$, $\lambda<0$, $\lambda>0$ (Ex. 17.2).
> 2. Imposer la condition en $L$ dans chaque cas.
> 3. $\lambda<0$ : $\sinh/\cosh$ ne s'annulent pas en $L>0$ (sauf $\sinh0$) : pas de solution. $\lambda>0$ : $\sin(L\sqrt\lambda)=0\Rightarrow\sqrt\lambda=n\pi/L$. $\lambda=0$ : tester séparément.
> 4. Conclure : liste des $\lambda_n$ et fonctions propres (constante arbitraire).
> Variante avec terme en $y'$ (Ex. 17.3 des exercices) : $v''+2v'+(1+\mu)v=0$ : Laplace donne $V=\frac{\alpha}{(z+1)^2+\mu}$, d'où $e^{-x}\times$(solution du cas précédent).

> [!abstract] C. Solution périodique par coefficients de Fourier
> 1. Développer $f$ ($\alpha_n,\beta_n$ ; si $f$ est un polynôme trigonométrique, lire les coefficients directement).
> 2. Poser $x=\frac{a_0}2+\sum(a_n\cos nt+b_n\sin nt)$ ; calculer $x',x'',x(t-c)$ **harmonique par harmonique** :
>    - $\frac d{dt}$ : $\cos nt\to-n\sin nt$, $\sin nt\to n\cos nt$ ;
>    - retard $\pi$ : $(-1)^n$ ; retard $\pi/2$ : table selon $n\bmod4$.
> 3. Identifier **séparément** les coefficients de $\cos nt$ et de $\sin nt$ : système $2\times2$ par harmonique si $x'$ intervient (Ex. 17.7, 17.9, 17.10 des exercices).
> 4. Vérifier le dénominateur $\ne0$ (non-résonance) ; sommer.

> [!abstract] D. Équation de convolution (Fourier)
> 1. Reconnaître $f*x$ ; calculer $\hat f$ avec la table (par ex. $e^{-|t|}\mapsto\sqrt{\frac2\pi}\frac1{1+\alpha^2}$).
> 2. Transformer : $\sqrt{2\pi}$ devant chaque produit $\hat f\hat x$ ; isoler $\hat x$.
> 3. Mettre sous la forme d'une ligne de table (par ex. $\frac1{\alpha^2+a^2}$) ; inverser.

## Exemples

> [!example] Ex. 17.1 — Cauchy : $y''+y=\sin t$, $y(0)=y'(0)=1$
> $a_2=a_0=1$, $a_1=0$, $y_0=y_1=1$, $F=\mathfrak L(\sin t)=\frac1{z^2+1}$.
> $Y=\dfrac{F+z+1}{z^2+1}=\dfrac1{(z^2+1)^2}+\dfrac{z+1}{z^2+1}$.
> $\dfrac1{(z^2+1)^2}=\dfrac12\Big[\dfrac1{z^2+1}-\dfrac{z^2-1}{(z^2+1)^2}\Big]$, donc $Y=\dfrac32\dfrac1{z^2+1}+\dfrac z{z^2+1}-\dfrac12\dfrac{z^2-1}{(z^2+1)^2}$.
> Table (lignes 6, 7, 14, $\omega=1$) : $\boxed{y(t)=\tfrac32\sin t+\cos t-\tfrac12t\cos t}$.
> Contrôle : $y(0)=1$ ; $y'=\frac32\cos t-\sin t-\frac12\cos t+\frac12t\sin t$, $y'(0)=1$ ; $y_p=-\frac12t\cos t$ donne $y_p''+y_p=\sin t$ (résonance : amplitude croissante en $t$).

> [!example] Ex. 17.3 — Valeurs propres Dirichlet sur $(0,L)$
> $y''+\lambda y=0$, $y(0)=y(L)=0$. Avec $y(0)=0$ : $y=y_1x$ ($\lambda=0$), $\frac{y_1}{\sqrt{-\lambda}}\sinh(x\sqrt{-\lambda})$ ($\lambda<0$), $\frac{y_1}{\sqrt\lambda}\sin(x\sqrt\lambda)$ ($\lambda>0$).
> - $\lambda=0$ : $y_1L=0\Rightarrow y_1=0$.
> - $\lambda<0$ : $\sinh(L\sqrt{-\lambda})>0\Rightarrow y_1=0$.
> - $\lambda>0$ : $y_1\ne0\Rightarrow\sin(L\sqrt\lambda)=0\Leftrightarrow L\sqrt\lambda=n\pi$.
> Conclusion : $\lambda_n=(n\pi/L)^2$, $n=1,2,\dots$, $y_n=\alpha_n\sin\frac{n\pi}Lx$. (Neumann, Ex. 17.4 : mêmes $\lambda_n$ mais avec $n=0$ inclus et $y_n=\beta_n\cos\frac{n\pi}Lx$ ; $\lambda=0$ donne la constante.)

> [!example] Ex. 17.3 (corrigé) — Sturm-Liouville avec terme en $v'$
> $v''+2v'+(1+\mu)v=0$, $v(0)=v(\pi)=0$. On résout d'abord $v(0)=0$, $v'(0)=\alpha$ par Laplace : $(z^2+2z+1+\mu)V=\alpha$, $V=\frac\alpha{(z+1)^2+\mu}$.
> - $\mu=0$ : $v=\alpha xe^{-x}$ ; $\mu>0$ : $v=\frac\alpha{\sqrt\mu}e^{-x}\sin(x\sqrt\mu)$ ; $\mu<0$ : $v=\frac\alpha{\sqrt{|\mu|}}e^{-x}\sinh(x\sqrt{|\mu|})$.
> - $v(\pi)=0$ : seul $\mu>0$ marche (pour $\mu\le0$, $v(\pi)\neq0$ si $\alpha\neq0$), et $\sin(\pi\sqrt\mu)=0\Leftrightarrow\mu=n^2$.
> Conclusion : $\mu=n^2$, $n\ge1$, $v_n(x)=\alpha_ne^{-x}\sin nx$.

> [!example] Ex. 17.5 — $my''+ky=\cos t$, $2\pi$-périodique
> $\alpha_1=1$, tous les autres $\alpha_n=\beta_n=0$. Avec $k/m\ne n^2$ : $a_n=\frac{\alpha_n}{k-mn^2}$ donne seulement $a_1=\frac1{k-m}$ (ici $k\ne m$ requis), $a_n=b_n=0$ ailleurs.
> Solution : $y(t)=\dfrac{\cos t}{k-m}$. Vérification : $my''+ky=\frac{-m\cos t+k\cos t}{k-m}=\cos t$ ✓.

> [!example] Ex. 17.6 — Retard $\pi$ : $x(t)+\alpha x(t-\pi)=\cos t+3\sin2t+4\cos5t$
> Coefficients de $f$ : $\alpha_1=1$, $\alpha_5=4$, $\beta_2=3$. Avec $a_n=\frac{\alpha_n}{1+\alpha(-1)^n}$ :
> - $n=1$ : $a_1=\frac1{1-\alpha}$ ; $n=5$ : $a_5=\frac4{1-\alpha}$ ($n$ impair) ; $n=2$ : $b_2=\frac3{1+\alpha}$ ($n$ pair).
> $$x(t)=\frac{\cos t}{1-\alpha}+\frac{4\cos5t}{1-\alpha}+\frac{3\sin2t}{1+\alpha}.$$
> Contrôle sur $n=1$ : $x\ni\frac{\cos t}{1-\alpha}$, $x(t-\pi)\ni-\frac{\cos t}{1-\alpha}$, somme $\frac{(1-\alpha)\cos t}{1-\alpha}=\cos t$ ✓.

> [!example] Ex. 17.7 — Convolution : $x(t)+3\int_{\mathbb R}e^{-|\tau|}x(t-\tau)d\tau=e^{-|t|}$
> $f(t)=e^{-|t|}$ : $\hat f(\alpha)=\frac1{\sqrt{2\pi}}\Big(\frac1{1+i\alpha}+\frac1{1-i\alpha}\Big)=\frac1{\sqrt{2\pi}}\frac2{1+\alpha^2}$.
> L'équation est $x+3(f*x)=f$ ; Fourier : $\hat x+3\sqrt{2\pi}\hat f\hat x=\hat f$, avec $\sqrt{2\pi}\hat f=\frac2{1+\alpha^2}$ :
> $\hat x\Big(1+\frac6{1+\alpha^2}\Big)=\hat x\frac{\alpha^2+7}{1+\alpha^2}=\hat f\Rightarrow\hat x=\frac{1}{\sqrt{2\pi}}\frac{2}{\alpha^2+7}=\sqrt{\frac2\pi}\frac1{\alpha^2+7}.$
> Inverse (ligne « $\frac1{\alpha^2+a^2}$ », $a=\sqrt7$) : $\boxed{x(t)=\frac1{\sqrt7}e^{-\sqrt7|t|}}$.

> [!example] Ex. 17.6 (corrigé) — Retard $\pi/2$ avec dérivée : $x'(t-\tfrac\pi2)+x(t)=1+2\cos t+\sin2t$
> Décalage $\frac\pi2$ : $\cos(nt-\frac{n\pi}2)$ et $\sin(nt-\frac{n\pi}2)$ dépendent de $n\bmod4$ ; pour $n=1$ : $\sin(t-\frac\pi2)=-\cos t$, $\cos(t-\frac\pi2)=\sin t$ ; pour $n=2$ : $\sin(2t-\pi)=-\sin2t$, $\cos(2t-\pi)=-\cos2t$. Avec $x'=\sum n(b_n\cos nt-a_n\sin nt)$, seules les harmoniques $0,1,2$ de $f$ sont non nulles, donc $a_n=b_n=0$ pour $n\ge3$ :
> - constante : $\frac{a_0}2=1\Rightarrow a_0=2$ ;
> - $n=1$ : $x'(t-\frac\pi2)\ni a_1\cos t+b_1\sin t$, donc $\cos t$ : $2a_1=2$, $\sin t$ : $2b_1=0$ ; $a_1=1$, $b_1=0$ ;
> - $n=2$ : $x'(t-\frac\pi2)\ni2a_2\sin2t-2b_2\cos2t$, donc $\cos2t$ : $a_2-2b_2=0$, $\sin2t$ : $2a_2+b_2=1$ ; $a_2=\frac25$, $b_2=\frac15$.
> $$x(t)=1+\cos t+\tfrac25\cos2t+\tfrac15\sin2t.$$
> Contrôle ($n=2$) : $x'=-\frac45\sin2t+\frac25\cos2t+\dots$ ; $\sin2(t-\frac\pi2)=-\sin2t$, $\cos2(t-\frac\pi2)=-\cos2t$ donnent $x'(t-\frac\pi2)\ni\frac45\sin2t-\frac25\cos2t$, plus $x$ : $\sin2t\,(\frac45+\frac15)+\cos2t\,(-\frac25+\frac25)=\sin2t$ ✓ ; $n=1$ : $x'(t-\frac\pi2)\ni\cos t$, plus $\cos t$ : $2\cos t$ ✓ ; constante $1$ ✓.

> [!example] Ex. 17.7 (corrigé) — $x''(t)+5x'(t-\pi)-x(t)=2+\cos t-3\sin2t$, $2\pi$-périodique
> $x'(t-\pi)=\sum(-1)^nn(b_n\cos nt-a_n\sin nt)$. Coefficients de $\cos nt$ : $-a_n+5(-1)^nnb_n-n^2a_n$ ; de $\sin nt$ : $-b_n-5(-1)^nna_n-n^2b_n$. Constante : $-\frac{a_0}2=2\Rightarrow a_0=-4$.
> - $n=1$ : $-2a_1-5b_1=1$, $5a_1-2b_1=0\Rightarrow a_1=-\frac2{29}$, $b_1=-\frac5{29}$.
> - $n=2$ : $-5a_2+10b_2=0$, $-10a_2-5b_2=-3\Rightarrow a_2=\frac6{25}$, $b_2=\frac3{25}$.
> $$x(t)=-2-\tfrac2{29}\cos t-\tfrac5{29}\sin t+\tfrac6{25}\cos2t+\tfrac3{25}\sin2t.$$

## Réflexes QCM

- Cauchy par Laplace : $Y=\dfrac{F+a_2y_0z+a_2y_1+a_1y_0}{a_2z^2+a_1z+a_0}$ ; **dénominateur = polynôme caractéristique**.
- $y''+\lambda y=0$, $y(0)=y_0$, $y'(0)=y_1$ : $y=y_0\cos(\sqrt\lambda t)+\frac{y_1}{\sqrt\lambda}\sin(\sqrt\lambda t)$ ($\lambda>0$).
- Dirichlet sur $(0,L)$ : $\lambda_n=(n\pi/L)^2$, $n\ge1$, $\sin$. Neumann : $n\ge0$, $\cos$, **$\lambda=0$ propre**. Jamais de $\lambda<0$.
- Périodique $2\pi$ : $\lambda=n^2$ ($n\ge0$), $\cos nx$ et $\sin nx$.
- EDO $my''+ky=f$ périodique : diviser par $k-mn^2$ ; résonance si $k/m=n^2$.
- Retard $\pi$ : facteur $(-1)^n$ sur chaque harmonique ; $x(t)+\alpha x(t-\pi)$ : $1+\alpha(-1)^n$ (inversible ssi $\alpha\ne\pm1$).
- $\frac d{dt}$ échange $\cos\leftrightarrow\sin$ : système $2\times2$ par $n$ ; déterminant $\neq0$ (ex. $4+n^2$ pour $x'+2x(t-\pi)$, $\alpha^2+(2\pi n/T)^2$ pour $x'+\alpha x$).
- $x'(t)+\alpha x(t)=f$, $T$-périodique : $A_0=\frac{a_0}\alpha$, $A_n=\frac{\alpha a_n-\frac{2\pi n}Tb_n}{\alpha^2+(2\pi n/T)^2}$, $B_n=\frac{\frac{2\pi n}Ta_n+\alpha b_n}{\alpha^2+(2\pi n/T)^2}$.
- $\mathcal F(e^{-|t|})=\sqrt{\frac2\pi}\frac1{1+\alpha^2}$ ; $\mathcal F^{-1}\big(\frac1{\alpha^2+a^2}\big)=\sqrt{\frac\pi2}\frac1ae^{-a|t|}$ (d'où $\frac1{\sqrt7}e^{-\sqrt7|t|}$ en Ex. 17.7).
- Euler $r^2f''+rf'-n^2f=0$ : $f=a_nr^n+a_{-n}r^{-n}$ ($n\ge1$), $a_0+b_0\ln r$ ($n=0$) (utile en polaires, [[13_Applications_EDP]]).

## Pièges

> [!warning] À éviter
> - **Oublier une condition initiale** dans $\mathfrak L(y'')$ ($-zy_0-y_1$) ou la mélanger avec $a_1y_0$ au numérateur.
> - Traiter $\lambda$ sans séparer les **trois cas** ($=0,<0,>0$) : $\lambda=0$ est souvent la valeur propre cachée (Neumann, périodique).
> - Dire « $\sin L\sqrt\lambda=0$ » sans exclure $\sqrt\lambda=0$ : pour Dirichlet, $n=0$ donne $y\equiv0$.
> - Identifier les coefficients de $\cos nt$ et $\sin nt$ dans **la même équation** : il faut les séparer (deux équations pour $a_n,b_n$ dès que $x'$ ou un retard $\pi/2$ intervient).
> - Retard $x(t-\pi)$ : le signe $(-1)^n$ ; ne pas oublier qu'il concerne $\cos nt$ **et** $\sin nt$ ; un retard $\pi/2$ n'est pas un simple signe.
> - Appliquer le formulaire de Fourier avec les mauvaises normalisations : le facteur $\sqrt{2\pi}$ dans $\widehat{f*x}=\sqrt{2\pi}\hat f\hat x$ vient du livre (et $\frac1{\sqrt{2\pi}}$ dans $\hat f$).
> - Résonance : si $k-mn^2=0$ pour un $n$ présent dans $f$, la méthode ne s'applique pas (pas de solution périodique en général).
> - Ex. 17.1 : $\frac1{(z^2+1)^2}$ n'est pas une ligne de la table : passer par ligne 14 + ligne 6, ou par résidus ([[11_Transformees_De_Laplace]]).
> - Le livre affirme explicitement que la méthode n'est pas rigoureuse : toujours **vérifier** que la fonction trouvée satisfait l'équation et les conditions.

## Liens

- [[09_Series_De_Fourier]] : coefficients $a_n,b_n$, périodes $2\pi$ / $T$.
- [[10_Transformees_De_Fourier]] : transformée, convolution, table (Ex. 17.7).
- [[11_Transformees_De_Laplace]] : table de Laplace, dérivées, inversion.
- [[13_Applications_EDP]] : même idée de séparation des variables avec les valeurs propres de Sturm-Liouville.
- Index : [[_MATH-203]]
