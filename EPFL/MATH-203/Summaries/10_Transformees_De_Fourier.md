---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-22
updated: 2026-12-22
chapters: [15]
source: ["Analyse_Avancee_Pour_Ingenieurs_ed4.pdf"]
tags: [transformee-de-fourier, plancherel, convolution, formule-d-inversion, transformee-en-cosinus, transformee-en-sinus, table-de-transformees, gaussienne]
---

# 10 — Transformées de Fourier

> [!info] Scope
> Chapitre 15 du livre (pp. 235-246) : définition (Déf. 15.1), propriétés (Thm 15.2 (i)-(vii) : continuité, linéarité, dérivées, dérivée de la transformée, décalage/dilatation, convolution, Plancherel), formule d'inversion et transformées en cosinus / sinus (Thm 15.3), Ex. 15.4-15.5, exercices 15.1-15.9 et corrigés, **table de transformées p. 245 (10 lignes, reproduite ci-dessous et vérifiée sur le PDF)**.
> **Examinable** : calcul de $\hat f$ par définition ou avec la table + propriétés (surtout dérivée, décalage, dilatation), formule d'inversion, Plancherel, transformées en cos/sin, convolution. **Pour lecture** : preuves des Ex. 15.3-15.8 (échange d'intégrales), Ex. 15.9 (gaussienne).
> Prérequis : [[09_Series_De_Fourier]] (cas périodique, mêmes idées), intégrales généralisées, fonctions complexes d'une variable réelle. Les intégrales sur $\mathbb R$ de fractions rationnelles par le théorème des résidus (ch. 12 du livre) sont un outil alternatif. Suite : [[11_Transformees_De_Laplace]], [[12_Applications_EDO]], [[13_Applications_EDP]]. Index : [[_MATH-203]].

## Intuition

> [!tip] De la série à l'intégrale
> Une série de Fourier découpe une fonction périodique en harmoniques de fréquences discrètes $\frac{2\pi n}T$. Quand $T\to\infty$ (fonction **non périodique**, intégrable) les fréquences deviennent continues : $\hat f(\alpha)$ est la « densité » de la composante de pulsation $\alpha$ et la somme $\sum c_ne^{i\ldots}$ devient l'intégrale d'inversion $\frac1{\sqrt{2\pi}}\int\hat f(\alpha)e^{i\alpha x}d\alpha$.

> [!tip] Dériver = multiplier, convoluer = multiplier
> $e^{i\alpha x}$ est vecteur propre de $\frac d{dx}$ (valeur propre $i\alpha$) : $\widehat{f'}=i\alpha\hat f$. Une EDO à coefficients constants devient une équation **algébrique** en $\hat f$ ([[12_Applications_EDO]]) ; une EDP devient une EDO en $\alpha$ ([[13_Applications_EDP]]). De même la convolution (superposition de réponses) devient un produit.

> [!tip] Localisé $\leftrightarrow$ étalé
> $\hat f(\alpha)$ dilatée quand $f$ est comprimée (propriété (v) : $\frac1{|a|}\hat f(\frac\alpha a)$). Fonction à support compact (porte) $\Rightarrow$ $\hat f$ étalée avec décroissance lente $\sim\frac1\alpha$ (sinc). Fonction lisse (gaussienne) $\Rightarrow$ $\hat f$ aussi gaussienne : $e^{-x^2/2}$ est **sa propre transformée** (Ex. 15.9). Saut de $f$ $\Rightarrow$ $\hat f\sim\frac1\alpha$ ; coin $\Rightarrow\frac1{\alpha^2}$.

> [!tip] Inversion presque identique
> Direct : $e^{-i\alpha y}$ ; inverse : $e^{+i\alpha x}$ et même facteur $\frac1{\sqrt{2\pi}}$. La convention symétrique du livre rend $\mathfrak F\circ\mathfrak F$ = « $f(-x)$ » (donc $=f$ si $f$ paire, Ex. 15.6) et Plancherel sans constante.

## Définitions & formules

### Transformée de Fourier (Déf. 15.1)

$f:\mathbb R\to\mathbb R$ continue par morceaux (cf. Déf. 14.1) et $\int_{-\infty}^{+\infty}|f|<\infty$ ($f\in L^1$). Alors
$$\boxed{\mathfrak F(f)(\alpha)=\hat f(\alpha)=\frac1{\sqrt{2\pi}}\int_{-\infty}^{+\infty}f(y)\,e^{-i\alpha y}\,dy}\qquad(\alpha\in\mathbb R).$$

> [!warning] Convention du livre
> $\hat f(\alpha)=\frac1{\sqrt{2\pi}}\int f(y)e^{-i\alpha y}dy$ : facteur **$\frac1{\sqrt{2\pi}}$**, exposant **$-i\alpha y$** (pulsation $\alpha$, pas la fréquence). Le livre remarque lui-même que d'autres auteurs prennent $1$ ou $\frac1{2\pi}$ devant l'intégrale, ou $e^{-2\pi i\alpha y}$. Conséquences : formule d'inversion avec $\frac1{\sqrt{2\pi}}$ et $e^{+i\alpha x}$ ; convolution avec **$\sqrt{2\pi}$** (en convention « sans facteur », $\widehat{f*g}=\hat f\hat g$) ; Plancherel sans constante ; dilatation $\frac1{|a|}\hat f(\frac\alpha a)$. Comparer avec les tables d'autres sources : les constantes diffèrent !
> La notation $\mathfrak F$ désigne ici la transformée, et $\mathfrak F f$ la série de Fourier au ch. 14 ([[09_Series_De_Fourier]]).

### Propriétés (Thm 15.2)

Soient $f,g$ continues par morceaux, $L^1$ ($\int|f|,\int|g|<\infty$).

| | Énoncé | Hypothèses supplémentaires |
| --- | --- | --- |
| (i) continuité | $\hat f:\mathbb R\to\mathbb C$ continue et $\lim_{\lvert\alpha\rvert\to\infty}\hat f(\alpha)=0$ | (Riemann-Lebesgue) |
| (ii) linéarité | $\mathfrak F(af+bg)=a\mathfrak F(f)+b\mathfrak F(g)$ | $a,b\in\mathbb R$ |
| (iii) dérivées | $\mathfrak F(f')(\alpha)=i\alpha\,\mathfrak F(f)(\alpha)$ ; en général $\mathfrak F(f^{(n)})=(i\alpha)^n\mathfrak F(f)$ | $f\in C^n$, $\int\lvert f^{(k)}\rvert<\infty$, $k=1,\dots,n$ (en pratique $f^{(k)}\to0$ à l'infini, Ex. 15.3) |
| (iv) dérivée de la transformée | $\mathfrak F(h_n)(\alpha)=i^n\dfrac{d^n}{d\alpha^n}\hat f(\alpha)$ avec $h_n(x)=x^nf(x)$ | $\int\lvert h_n\rvert<\infty$ |
| (v) décalage / dilatation | $g(x)=e^{-ibx}f(ax)\Rightarrow\mathfrak F(g)(\alpha)=\dfrac1{\lvert a\rvert}\hat f\Big(\dfrac{\alpha+b}a\Big)$ | $a\ne0$, $b\in\mathbb R$ |
| (vi) convolution | $f*g(x)=\int f(x-t)g(t)dt$ ; $\ \mathfrak F(f*g)=\sqrt{2\pi}\,\hat f\,\hat g$ | |
| (vii) Plancherel | $\int_{-\infty}^{+\infty}f(x)^2dx=\int_{-\infty}^{+\infty}\lvert\hat f(\alpha)\rvert^2d\alpha$ | $\int f^2<\infty$ |

Cas particuliers à retenir : **translation** $f(x-x_0)\mapsto e^{-i\alpha x_0}\hat f(\alpha)$ (hors Thm 15.2 ; se montre par $z=y-x_0$) ; **modulation** $e^{-ibx}f(x)\mapsto\hat f(\alpha+b)$ ; **dilatation** $f(ax)\mapsto\frac1{|a|}\hat f(\frac\alpha a)$ ; **réflexion** ($a=-1$) $f(-x)\mapsto\hat f(-\alpha)$.

### Inversion, parité (Thm 15.3)

$f$ continue, $\int|f|<\infty$ **et** $\int|\hat f|<\infty$.

| | Formule | |
| --- | --- | --- |
| (i) inversion | $f(x)=\dfrac1{\sqrt{2\pi}}\displaystyle\int_{-\infty}^{+\infty}\hat f(\alpha)e^{i\alpha x}d\alpha$ | (hors livre : si $f$ a des sauts, l'intégrale donne la moyenne des limites, comme Dirichlet) |
| (ii) $f$ **paire** | $\hat f(\alpha)=\sqrt{\dfrac2\pi}\displaystyle\int_0^\infty f(y)\cos(\alpha y)dy$ ; $\ f(x)=\sqrt{\dfrac2\pi}\displaystyle\int_0^\infty\hat f(\alpha)\cos(\alpha x)d\alpha$ | $\hat f$ paire, réelle |
| (iii) $f$ **impaire** | $\hat f(\alpha)=-i\sqrt{\dfrac2\pi}\displaystyle\int_0^\infty f(y)\sin(\alpha y)dy$ ; $\ f(x)=i\sqrt{\dfrac2\pi}\displaystyle\int_0^\infty\hat f(\alpha)\sin(\alpha x)d\alpha$ | $\hat f$ impaire, imaginaire pure |

Preuve de (ii)-(iii) (Ex. 15.5) : $\sqrt{2\pi}\hat f=\int f\cos(\alpha y)\,dy-i\int f\sin(\alpha y)\,dy$ ; pour $f$ paire la 2e intégrale est nulle, pour $f$ impaire la 1re. **Transformée en cosinus / sinus d'une $f$ définie sur $[0,\infty)$** : on la prolonge par parité (cos) ou imparité (sin) à $\mathbb R$ (notations $\mathfrak F_c$, $\mathfrak F_s$ dans le corrigé de l'Ex. 15.2).
Double transformée (Ex. 15.6) : $f$ paire et continue $\Rightarrow\hat{\hat f}=f$ ; en général $\hat{\hat f}(t)=f(-t)$.

### Table de transformées de Fourier (p. 245, vérifiée sur le PDF)

$\hat f(\alpha)=\frac1{\sqrt{2\pi}}\int f(y)e^{-i\alpha y}dy$ ; toutes les lignes avec $\omega,b,c\in\mathbb R$.

| N° | $f(y)$ | $\hat f(\alpha)=\mathfrak F(f)(\alpha)$ |
| --- | --- | --- |
| 1 | $\begin{cases}1&\text{si }\lvert y\rvert<\lvert b\rvert\\0&\text{sinon}\end{cases}$ | $\displaystyle\sqrt{\frac2\pi}\,\frac{\sin(\lvert b\rvert\alpha)}{\alpha}$ |
| 2 | $\begin{cases}1&\text{si }b<y<c\\0&\text{sinon}\end{cases}$ | $\displaystyle\frac{e^{-ib\alpha}-e^{-ic\alpha}}{i\alpha\sqrt{2\pi}}$ |
| 3 | $\begin{cases}e^{-\omega y}&\text{si }y>0\\0&\text{sinon}\end{cases}\quad(\omega>0)$ | $\displaystyle\frac1{\sqrt{2\pi}}\,\frac1{\omega+i\alpha}$ |
| 4 | $\begin{cases}e^{-\omega y}&\text{si }b<y<c\\0&\text{sinon}\end{cases}$ | $\displaystyle\frac1{\sqrt{2\pi}}\,\frac{e^{-(\omega+i\alpha)b}-e^{-(\omega+i\alpha)c}}{\omega+i\alpha}$ |
| 5 | $\begin{cases}e^{-i\omega y}&\text{si }b<y<c\\0&\text{sinon}\end{cases}$ | $\displaystyle\frac1{i\sqrt{2\pi}}\,\frac{e^{-i(\omega+\alpha)b}-e^{-i(\omega+\alpha)c}}{\omega+\alpha}$ |
| 6 | $\dfrac1{y^2+\omega^2}\quad(\omega\ne0)$ | $\displaystyle\sqrt{\frac\pi2}\,\frac{e^{-\lvert\omega\alpha\rvert}}{\lvert\omega\rvert}$ |
| 7 | $\dfrac{e^{-\lvert\omega y\rvert}}{\lvert\omega\rvert}\quad(\omega\ne0)$ | $\displaystyle\sqrt{\frac2\pi}\,\frac1{\omega^2+\alpha^2}$ |
| 8 | $e^{-\omega^2y^2}\quad(\omega\ne0)$ | $\displaystyle\frac1{\sqrt2\,\lvert\omega\rvert}\,e^{-\frac{\alpha^2}{4\omega^2}}$ |
| 9 | $y\,e^{-\omega^2y^2}\quad(\omega\ne0)$ | $\displaystyle\frac{-i\alpha}{2\sqrt2\,\lvert\omega\rvert^3}\,e^{-\frac{\alpha^2}{4\omega^2}}$ |
| 10 | $\dfrac{4y^2}{(\omega^2+y^2)^2}\quad(\omega\ne0)$ | $\displaystyle\sqrt{2\pi}\Big(\frac1{\lvert\omega\rvert}-\lvert\alpha\rvert\Big)e^{-\lvert\omega\alpha\rvert}$ |

Contrôles utiles : (1) est (2) avec $c=-b=\lvert b\rvert$ ; (3) est (4) avec $b=0,c=\infty$ ; (6) et (7) sont **duales** (rôles de $y$ et $\alpha$ échangés) ; (9) $=i\frac{d}{d\alpha}$(8) par (iv) ; (10) $=4\cdot$(6)$-4\omega^2\cdot\mathfrak F\big(\frac1{(y^2+\omega^2)^2}\big)$. Avec $\omega=1$ : $\mathfrak F\big(e^{-\lvert x\rvert}\big)=\sqrt{\frac2\pi}\frac1{1+\alpha^2}$ (Ex. 15.5), $\mathfrak F(e^{-x^2/2})=e^{-\alpha^2/2}$ ($\omega=\frac1{\sqrt2}$ dans (8) : $\frac1{\sqrt2\cdot\frac1{\sqrt2}}e^{-\alpha^2/2}$ ✓, Ex. 15.9).

## Méthode

> [!abstract] A. Calculer $\hat f$ par la définition
> 1. Vérifier $f$ continue par morceaux et $\int|f|<\infty$ (calcul explicite si $f$ à support compact ou exponentielle).
> 2. Découper l'intégrale aux points de changement de définition de $f$ ($|y|$ : $\int_{-\infty}^0+\int_0^\infty$).
> 3. Primitive de $e^{-(\omega+i\alpha)y}$ = $\frac{e^{-(\omega+i\alpha)y}}{-(\omega+i\alpha)}$ ; limites en $\pm\infty$ : $|e^{-(1+i\alpha)y}|=e^{-y}\to0$ ($\alpha$ réel).
> 4. Mettre sous forme réelle/imaginaire séparée si on veut la parité ($\hat f$ paire pour $f$ paire, etc.).

> [!abstract] B. Utiliser la table et les propriétés
> 1. Ramener $f$ à une ligne de la table par : linéarité, dilatation/modulation (v), multiplication par $x^n$ (iv), dérivation (iii).
> 2. Suivre les facteurs : $\frac1{|a|}$ de (v), $i^n$ de (iv), $(i\alpha)^n$ de (iii).
> 3. **Contrôle rapide** : $\hat f(0)=\frac1{\sqrt{2\pi}}\int f$ ; si $f$ paire $\hat f$ réelle paire.

> [!abstract] C. Intégrale numérique par inversion
> Si $f$ continue, $\hat f\in L^1$ : évaluer $f(x_0)=\frac1{\sqrt{2\pi}}\int\hat f(\alpha)e^{i\alpha x_0}d\alpha$ en un point commode ($x_0=0$ ou $1$), puis séparer parties réelle et imaginaire (Ex. 15.5). Ou **Plancherel** pour une intégrale de carré : $\int|\hat f|^2=\int f^2$.

> [!abstract] D. Convolution
> $\widehat{f*g}=\sqrt{2\pi}\hat f\hat g$. Inversement, un produit de transformées connues est la transformée de $\frac1{\sqrt{2\pi}}f*g$ (attention au facteur).

## Exemples

> [!example] Ex. 15.4 — Porte et sinus cardinal ; Plancherel
> $f=1$ sur $[-1,1]$, $0$ ailleurs ; $\int|f|=2$.
> $\hat f(\alpha)=\frac1{\sqrt{2\pi}}\int_{-1}^1e^{-i\alpha y}dy=\frac1{\sqrt{2\pi}}\Big[\frac{e^{-i\alpha y}}{-i\alpha}\Big]_{-1}^1=\frac1{\sqrt{2\pi}}\cdot\frac{e^{i\alpha}-e^{-i\alpha}}{i\alpha}=\frac1{\sqrt{2\pi}}\cdot\frac{2\sin\alpha}\alpha=\sqrt{\frac2\pi}\frac{\sin\alpha}\alpha$ (ligne 1 avec $b=1$).
> Plancherel : $\int f^2=2=\int\frac2\pi\frac{\sin^2\alpha}{\alpha^2}d\alpha$, donc $\displaystyle\int_{-\infty}^{+\infty}\frac{\sin^2\alpha}{\alpha^2}d\alpha=\pi$. ($\hat f(0)=\sqrt{\frac2\pi}=\frac1{\sqrt{2\pi}}\int f$ ✓.)

> [!example] Ex. 15.5 — $e^{-|x|}$, inversion et $\int\frac{\cos x}{1+x^2}$
> $f=e^{-|x|}$ ($C^1$ sauf en $0$, $\int|f|=2$).
> - $\hat f(\alpha)=\frac1{\sqrt{2\pi}}\Big[\int_{-\infty}^0e^{y(1-i\alpha)}dy+\int_0^\infty e^{-y(1+i\alpha)}dy\Big]=\frac1{\sqrt{2\pi}}\Big[\frac1{1-i\alpha}+\frac1{1+i\alpha}\Big]=\frac1{\sqrt{2\pi}}\cdot\frac2{1+\alpha^2}=\sqrt{\frac2\pi}\frac1{1+\alpha^2}.$
> - $\hat f\in L^1$ $\Rightarrow$ inversion : $e^{-|x|}=\frac1\pi\int_{-\infty}^\infty\frac{e^{i\alpha x}}{1+\alpha^2}d\alpha$ (car $\frac1{\sqrt{2\pi}}\sqrt{\frac2\pi}=\frac1\pi$).
> - $x=0$ : $1=\frac1\pi\int\frac{d\alpha}{1+\alpha^2}$ ✓ ($=\frac1\pi\cdot\pi$).
> - $x=1$ : $\frac1e=\frac1\pi\int\frac{\cos\alpha}{1+\alpha^2}d\alpha+\frac i\pi\int\frac{\sin\alpha}{1+\alpha^2}d\alpha$. Le membre de gauche est réel : $\int\frac{\sin\alpha}{1+\alpha^2}=0$ (intégrande impaire) et $\displaystyle\int_{-\infty}^{+\infty}\frac{\cos\alpha}{1+\alpha^2}d\alpha=\frac\pi e.$

> [!example] Ex. 15.1 (corrigé) — Exponentielle unilatérale
> $f=0$ pour $x\le0$, $e^{-x}$ pour $x>0$. $\hat f(\alpha)=\frac1{\sqrt{2\pi}}\int_0^\infty e^{-(1+i\alpha)x}dx=\frac1{\sqrt{2\pi}}\frac1{1+i\alpha}=\frac1{\sqrt{2\pi}}\frac{1-i\alpha}{1+\alpha^2}$ (ligne 3 avec $\omega=1$).
> Réel $\frac1{\sqrt{2\pi}}\frac1{1+\alpha^2}$ (partie paire), imaginaire $-\frac{\alpha}{\sqrt{2\pi}(1+\alpha^2)}$ (partie impaire) : cohérent avec $f=$ paire $+$ impaire, $f_{pair}=\frac12e^{-|x|}$ dont la transformée est $\frac12\sqrt{\frac2\pi}\frac1{1+\alpha^2}=\frac1{\sqrt{2\pi}}\frac1{1+\alpha^2}$ ✓.

> [!example] Ex. 15.2 (corrigé) — Transformées en cosinus et en sinus de $e^{-x}\cos x$ ($x\ge0$)
> Outils : $\int_0^\infty e^{-x}\cos\beta x\,dx=\frac1{1+\beta^2}$, $\int_0^\infty e^{-x}\sin\beta x\,dx=\frac\beta{1+\beta^2}$ ; $\cos x\cos\alpha x=\frac12[\cos(\alpha+1)x+\cos(\alpha-1)x]$.
> - Cosinus : $\mathfrak F_c(f)(\alpha)=\sqrt{\frac2\pi}\cdot\frac12\Big[\frac1{1+(\alpha-1)^2}+\frac1{1+(\alpha+1)^2}\Big]$, avec $1+(\alpha\mp1)^2=2\mp2\alpha+\alpha^2$ ; numérateur $(2+2\alpha+\alpha^2)+(2-2\alpha+\alpha^2)=4+2\alpha^2$, d'où
> $$\mathfrak F_c(f)(\alpha)=\sqrt{\frac2\pi}\,\frac{2+\alpha^2}{(2-2\alpha+\alpha^2)(2+2\alpha+\alpha^2)}.$$
> - Sinus : $\cos x\sin\alpha x=\frac12[\sin(\alpha+1)x+\sin(\alpha-1)x]$, $\mathfrak F_s(f)(\alpha)=-i\sqrt{\frac2\pi}\cdot\frac12\Big[\frac{\alpha+1}{2+2\alpha+\alpha^2}+\frac{\alpha-1}{2-2\alpha+\alpha^2}\Big]$ ; numérateur $(\alpha+1)(2-2\alpha+\alpha^2)+(\alpha-1)(2+2\alpha+\alpha^2)=2\alpha^3$, d'où
> $$\mathfrak F_s(f)(\alpha)=-i\sqrt{\frac2\pi}\,\frac{\alpha^3}{(2-2\alpha+\alpha^2)(2+2\alpha+\alpha^2)}.$$

> [!example] Ex. 15.9 — La gaussienne $e^{-x^2/2}$ est invariante
> $f=e^{-x^2/2}$ : $\hat f(0)=\frac1{\sqrt{2\pi}}\int e^{-y^2/2}dy=1$. Par (iv) : $\hat f{}'(\alpha)=\mathfrak F(-ix\,f)=i\,\mathfrak F(f')$ car $f'=-xf$ ; par (iii) $\mathfrak F(f')=i\alpha\hat f$, donc $\hat f{}'=i\cdot i\alpha\hat f=-\alpha\hat f$. Solution de $y'=-\alpha y$, $y(0)=1$ : $\hat f(\alpha)=e^{-\alpha^2/2}=f(\alpha)$ (accord avec la ligne 8, $\omega=\frac1{\sqrt2}$).

> [!example] Application — ligne 9 de la table depuis la ligne 8
> $y\,e^{-\omega^2y^2}=h_1$ pour $f=e^{-\omega^2y^2}$. (iv) : $\mathfrak F(h_1)=i\frac d{d\alpha}\hat f=i\cdot\frac1{\sqrt2|\omega|}\cdot\big(-\frac{\alpha}{2\omega^2}\big)e^{-\alpha^2/4\omega^2}=\frac{-i\alpha}{2\sqrt2|\omega|^3}e^{-\alpha^2/4\omega^2}$, ce qui est la ligne 9 ($|\omega|\omega^2=|\omega|^3$).

> [!example] Application — dilatation et modulation
> $g(x)=e^{-2ix}\mathbf 1_{[-1,1]}(3x)$, i.e. $f$ la porte de l'Ex. 15.4, $a=3,b=2$. Par (v) : $\hat g(\alpha)=\frac13\hat f\big(\frac{\alpha+2}3\big)=\frac13\sqrt{\frac2\pi}\frac{\sin\frac{\alpha+2}3}{\frac{\alpha+2}3}=\sqrt{\frac2\pi}\frac{\sin\frac{\alpha+2}3}{\alpha+2}$. Contrôle direct : $g=e^{-2ix}$ sur $[-\frac13,\frac13]$ $\Rightarrow$ ligne 5 avec $\omega=2$, $b=-\frac13,c=\frac13$ : $\frac1{i\sqrt{2\pi}}\cdot\frac{e^{i(2+\alpha)/3}-e^{-i(2+\alpha)/3}}{2+\alpha}=\frac{2\sin\frac{\alpha+2}3}{\sqrt{2\pi}(\alpha+2)}$ ✓.

## Réflexes QCM

- $\hat f(0)=\frac1{\sqrt{2\pi}}\int f$ ; $\hat f(\alpha)\to0$ quand $|\alpha|\to\infty$ ; $\hat f$ continue.
- $f$ paire (réelle) $\Rightarrow\hat f$ paire et **réelle** ; $f$ impaire (réelle) $\Rightarrow\hat f$ impaire et **imaginaire pure**.
- Dérivée : $\widehat{f'}=i\alpha\hat f$ (signe $+i$ avec la convention $e^{-i\alpha y}$) ; $x\,f\to i\,\hat f{}'$ ; $\widehat{f''}=-\alpha^2\hat f$.
- Convolution $\to\sqrt{2\pi}\,\hat f\hat g$ ; Plancherel : $\int f^2=\int|\hat f|^2$ **sans constante**.
- Inversion : $\frac1{\sqrt{2\pi}}\int\hat f(\alpha)e^{+i\alpha x}d\alpha$ (signe $+$).
- Porte de demi-largeur $b$ : $\sqrt{\frac2\pi}\frac{\sin b\alpha}\alpha$. $e^{-|x|}\to\sqrt{\frac2\pi}\frac1{1+\alpha^2}$. $\frac1{1+x^2}\to\sqrt{\frac\pi2}e^{-|\alpha|}$. $e^{-x^2/2}\to e^{-\alpha^2/2}$. $\mathbf 1_{x>0}e^{-x}\to\frac1{\sqrt{2\pi}(1+i\alpha)}$.
- Dilatation : $f(ax)\to\frac1{|a|}\hat f(\frac\alpha a)$ ; $f$ plus étroite $\Rightarrow\hat f$ plus large.
- Sur $\mathbb R_+$ : cosinus $=$ prolongement pair $\Rightarrow\sqrt{\frac2\pi}\int_0^\infty f\cos\alpha y\,dy$ ; sinus $=$ prolongement impair $\Rightarrow-i\sqrt{\frac2\pi}\int_0^\infty f\sin\alpha y\,dy$ (le **$-i$** n'est pas oublié).
- $\int_{-\infty}^\infty\frac{\sin^2x}{x^2}dx=\pi$ ; $\int_{-\infty}^\infty\frac{\cos x}{1+x^2}dx=\frac\pi e$ ; $\int\frac{dx}{1+x^2}=\pi$.
- Pas de formule d'inversion si $\hat f\notin L^1$ (porte : $\frac{\sin\alpha}\alpha\notin L^1$ ; on récupère $f$ au sens de la moyenne aux sauts).

## Pièges

> [!warning] À éviter
> - **Mauvaise constante** : mélanger les conventions ($1$, $\frac1{\sqrt{2\pi}}$, $\frac1{2\pi}$, $e^{\pm2\pi i\alpha y}$). Ici : $\frac1{\sqrt{2\pi}}$ partout (direct **et** inverse) ; convolution avec $\sqrt{2\pi}$.
> - Signe de l'exposant : $\hat f$ avec $e^{-i\alpha y}$, inversion avec $e^{+i\alpha x}$. Inverser les signes change $i\alpha\to-i\alpha$ dans (iii) et $i\to-i$ dans (iv).
> - (iv) : $\mathfrak F(xf)=i\hat f{}'$ (facteur $i$, pas $-i$) ; (iii) $\widehat{f'}=i\alpha\hat f$ (pas $-i\alpha$) ; exemple ligne 3 : $f=e^{-y}\mathbf 1_{y>0}$ a un saut de $1$ en $0$, donc la dérivée classique $-e^{-y}\mathbf 1_{y>0}$ vérifie $\widehat{f'}=i\alpha\hat f-\frac1{\sqrt{2\pi}}$ (et non $i\alpha\hat f$) ; chaque saut de hauteur $h$ en $y_0$ ajoute $-\frac{h}{\sqrt{2\pi}}e^{-i\alpha y_0}$.
> - Appliquer (iii) quand $f$ a un **saut** ou ne tend pas vers $0$ à l'infini (hypothèse $f\in C^1(\mathbb R)$).
> - Facteur $\frac1{|a|}$ oublié en (v) ; valeur absolue de $a$ (pas $a$) ; argument $\frac{\alpha+b}a$ (pas $\alpha a$ ni $\alpha-b$).
> - Appliquer l'inversion à $\hat f\notin L^1$ ou à $f$ discontinue sans précaution (aux sauts : valeur moyenne).
> - Transformées en cos / sin : oublier le $\sqrt{\frac2\pi}$ (pas $\frac1{\sqrt{2\pi}}$) et le $\int_0^\infty$ (pas $\int_{-\infty}^\infty$), et le **$-i$** dans le cas du sinus ; la formule d'inversion du sinus porte $+i$.
> - Confondre $\hat f(\alpha)$ avec la fréquence $\nu=\frac\alpha{2\pi}$ (pulsation).
> - Dans la table : ligne 1 donne $\sin(|b|\alpha)$ (pas $\sin(b\alpha)$) ; ligne 9 a $|\omega|^3$ ; ligne 10 a le facteur $\sqrt{2\pi}$ **devant** la parenthèse.

## Liens

- [[09_Series_De_Fourier]] : cas périodique ; $\frac2T\int f^2=\dots$ (Parseval) $\leftrightarrow$ Plancherel.
- [[11_Transformees_De_Laplace]] : transformée « unilatérale » avec $e^{-tz}$, $z\in\mathbb C$ ($z=i\alpha$ redonne $\sqrt{2\pi}\,\hat f$ pour $f=0$ sur $t<0$).
- [[12_Applications_EDO]] : EDO linéaires à coefficients constants sur $\mathbb R$ via $\widehat{f^{(n)}}=(i\alpha)^n\hat f$.
- [[13_Applications_EDP]] : équations de la chaleur / des ondes / Laplace sur domaine non borné.
- Théorème des résidus (ch. 12 du livre, pas de note) : calcul alternatif de $\int\frac{e^{-i\alpha y}}{y^2+\omega^2}dy$.
- Index : [[_MATH-203]]
