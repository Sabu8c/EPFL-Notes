---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-21
updated: 2026-12-21
chapters: [1]
source: ["Analyse_Avancée_Pour_Ingénieurs_----_(I_Analyse_vectorielle).pdf"]
tags: [gradient, divergence, rotationnel, laplacien, operateurs-differentiels, harmonique]
---

# 01 — Opérateurs différentiels de la physique

> [!info] Scope
> Chapitre 1 du livre (pp. 3-14) : définitions de grad, Δ, div, rot (Déf. 1.1), identités de calcul (Thm 1.2), exemples 1.3 et 1.4. Tout est à savoir par cœur pour l'examen (calcul direct + QCM de « type checking »). Les démonstrations du Thm 1.2 (Ex. 1.5-1.7) sont de simples calculs avec le lemme de Schwarz : à comprendre, pas à réciter.
> Prérequis : dérivées partielles, règle de la chaîne, lemme de Schwarz (dérivées croisées égales pour $C^2$), produit scalaire/vectoriel. Suite : [[02_Integrales_Curvilignes]], [[03_Champs_Derivant_Potentiel]]. Index : [[_MATH-203]].

## Intuition

> [!tip] Le « nabla » comme un vecteur de dérivées
> Posons $\nabla=\left(\frac{\partial}{\partial x_1},\dots,\frac{\partial}{\partial x_n}\right)$. Tous les opérateurs sont des « produits » de $\nabla$ :
> - $\nabla f=\operatorname{grad} f$ (vecteur $\times$ scalaire) ;
> - $\nabla\cdot F=\operatorname{div}F$ (produit scalaire) ;
> - $\nabla\wedge F=\operatorname{rot}F$ (produit vectoriel, $n=3$) ;
> - $\nabla\cdot\nabla=\Delta$.
> Cela donne la bonne mémoire des formules **et** le test de type (scalaire/vecteur).

- **Gradient** : $\operatorname{grad}f(x)$ pointe dans la direction de plus forte croissance de $f$ ; sa norme est la pente maximale ; il est orthogonal aux lignes/surfaces de niveau $\{f=c\}$.
- **Divergence** : mesure si le champ « sort » d'un petit volume autour de $x$ (source $\operatorname{div}>0$, puits $<0$, incompressible $=0$). C'est le flux sortant par unité de volume (voir [[06_Theoreme_De_La_Divergence]]).
- **Rotationnel** : mesure la tendance du champ à faire tourner une petite roue à aubes placée en $x$ ; l'axe de rotation est la direction de $\operatorname{rot}F$, la vitesse est sa norme (voir [[04_Theoreme_De_Green]], [[07_Theoreme_De_Stokes]]).
- **Laplacien** : $\Delta f(x)$ compare $f(x)$ à la moyenne de $f$ autour de $x$. $\Delta f>0$ : $f(x)$ est sous la moyenne locale (creux) ; $\Delta f=0$ (harmonique) : $f(x)$ = moyenne locale (pas de maximum intérieur, ex. température stationnaire, potentiel électrostatique sans charge).

> [!tip] Pourquoi $\operatorname{rot}\operatorname{grad}f=0$ et $\operatorname{div}\operatorname{rot}F=0$ ?
> Ce sont des conséquences de la symétrie des dérivées croisées : $\partial_i\partial_j=\partial_j\partial_i$, alors que rot et le produit vectoriel sont antisymétriques : les termes s'annulent deux à deux. Un gradient n'a donc aucune « circulation locale » ; un rotationnel n'a aucune « source locale ». Ces deux faits seront le moteur du chapitre [[03_Champs_Derivant_Potentiel]].

## Définitions & formules

Dans tout le chapitre : $\Omega\subset\mathbb R^n$ ouvert, $n\ge2$.

**Définition 1.1**

| Opérateur | Entrée | Formule | Sortie |
|---|---|---|---|
| gradient $\operatorname{grad}f=\nabla f$ | $f\in C^1(\Omega)$, scalaire | $\left(\frac{\partial f}{\partial x_1},\dots,\frac{\partial f}{\partial x_n}\right)$ | vecteur de $\mathbb R^n$ |
| Laplacien $\Delta f$ | $f\in C^2(\Omega)$, scalaire | $\sum_{i=1}^n\frac{\partial^2f}{\partial x_i^2}$ | scalaire |
| divergence $\operatorname{div}F=\nabla\cdot F$ | $F\in C^1(\Omega;\mathbb R^n)$ | $\sum_{i=1}^n\frac{\partial F_i}{\partial x_i}$ | scalaire |
| rotationnel, $n=2$ | $F\in C^1(\Omega;\mathbb R^2)$ | $\frac{\partial F_2}{\partial x_1}-\frac{\partial F_1}{\partial x_2}$ | **scalaire** |
| rotationnel, $n=3$ | $F\in C^1(\Omega;\mathbb R^3)$ | $\left(\frac{\partial F_3}{\partial x_2}-\frac{\partial F_2}{\partial x_3},\ \frac{\partial F_1}{\partial x_3}-\frac{\partial F_3}{\partial x_1},\ \frac{\partial F_2}{\partial x_1}-\frac{\partial F_1}{\partial x_2}\right)$ | **vecteur** de $\mathbb R^3$ |

- $f$ est **harmonique** (harmonic) dans $\Omega$ si $\Delta f=0$ dans $\Omega$.
- Rotationnel 3D en déterminant (mnémotechnique) :
$$\operatorname{rot}F=\nabla\wedge F=\begin{vmatrix}e_1&e_2&e_3\\ \partial_{x_1}&\partial_{x_2}&\partial_{x_3}\\ F_1&F_2&F_3\end{vmatrix}$$
- Le rot 2D est la **3e composante** du rot 3D du champ $(F_1,F_2,0)$ ; les deux autres composantes sont nulles.
- Remarque 1.1(i) (hors examen) : en dimension $n$ quelconque, $\operatorname{rot}F=\left((-1)^{i+j}\left(\frac{\partial F_i}{\partial x_j}-\frac{\partial F_j}{\partial x_i}\right)\right)_{1\le i<j\le n}\in\mathbb R^{n(n-1)/2}$.
- Notation : $f_{x_i}=\partial f/\partial x_i$, $f_{x_ix_j}=\partial^2f/\partial x_i\partial x_j$.

**Théorème 1.2** (identités). $\Omega\subset\mathbb R^n$ ouvert.

| # | Identité | Hypothèses |
|---|---|---|
| (i) | $\operatorname{div}\operatorname{grad}f=\Delta f$ | $f\in C^2$ |
| (ii) | $\operatorname{rot}\operatorname{grad}f=0$ et $\operatorname{div}\operatorname{rot}F=0$ | $n=3$, $f\in C^2$, $F\in C^2(\Omega;\mathbb R^3)$ |
| (iii) | $\operatorname{div}(f\operatorname{grad}g)=f\,\Delta g+\operatorname{grad}f\cdot\operatorname{grad}g$ | $f\in C^1$, $g\in C^2$ |
| (iv) | $\operatorname{grad}(fg)=f\operatorname{grad}g+g\operatorname{grad}f$ | $f,g\in C^1$ |
| (v) | $\operatorname{div}(fF)=f\operatorname{div}F+F\cdot\operatorname{grad}f$ | $f\in C^1$, $F\in C^1(\Omega;\mathbb R^n)$ |
| (vi) | $\operatorname{rot}\operatorname{rot}F=-\Delta F+\operatorname{grad}\operatorname{div}F$ | $n=3$, $F\in C^2$ ; $\Delta F=(\Delta F_1,\Delta F_2,\Delta F_3)$ |
| (vii) | $\operatorname{rot}(fF)=\operatorname{grad}f\wedge F+f\operatorname{rot}F$ | $n=3$, $f\in C^1$, $F\in C^1$ |

> [!tip] Règle mnémotechnique
> (iii), (iv), (v), (vii) sont des **règles de Leibniz** : « on dérive chaque facteur à tour de rôle ». (vi) est la formule « double produit vectoriel » $a\wedge(b\wedge c)=b(a\cdot c)-c(a\cdot b)$ avec $a=b=\nabla$ : $\nabla\wedge(\nabla\wedge F)=\nabla(\nabla\cdot F)-\Delta F$.

**Le Laplacien en coordonnées curvilignes** (le livre ne traite que le cas radial et le cas polaire, Ex. 1.3-1.4 ; les formules cylindrique/sphérique ci-dessous sont **hors livre**, à titre de culture).

| Situation | Formule |
|---|---|
| $f(x)=\Psi(r)$, $r=\Vert x\Vert$ en dim. $n$ (Exercice 1.3) | $\Delta f=\Psi''(r)+\frac{n-1}{r}\Psi'(r)$ |
| polaires 2D, $g(r,\theta)=f(r\cos\theta,r\sin\theta)$ (Ex. 1.4) | $\Delta f=\frac{\partial^2g}{\partial r^2}+\frac1r\frac{\partial g}{\partial r}+\frac1{r^2}\frac{\partial^2g}{\partial\theta^2}$ |
| cylindriques 3D $(r,\theta,z)$ (hors livre) | $\Delta f=g_{rr}+\frac1rg_r+\frac1{r^2}g_{\theta\theta}+g_{zz}$ |
| sphériques 3D $(r,\theta,\varphi)$, $\theta$ colatitude (hors livre) | $\Delta f=\frac1{r^2}\partial_r(r^2g_r)+\frac1{r^2\sin\theta}\partial_\theta(\sin\theta\,g_\theta)+\frac1{r^2\sin^2\theta}g_{\varphi\varphi}$ |

Pour $n=3$ la formule radiale s'écrit aussi $\Delta\Psi(r)=\Psi''+\frac2r\Psi'=\frac1{r^2}(r^2\Psi')'$.

**Fonction harmonique radiale** (Ex. 1.3 des exercices) : $\Delta\Psi(r)=0$ sur $\mathbb R^n\setminus\{0\}$ $\iff\Psi'(r)=C\,r^{1-n}$, d'où
$$\Psi(r)=\begin{cases}\log r&n=2\\ r^{2-n}&n\ge3\end{cases}\quad(\text{à constantes près}).$$
En particulier $1/r$ est harmonique en $\mathbb R^3\setminus\{0\}$ (potentiel newtonien/coulombien).

## Méthode

**Calculer $\operatorname{div}F$ et $\operatorname{rot}F$ d'un champ explicite ($n=3$)**
1. Écrire $F=(F_1,F_2,F_3)$ ; tabuler les 9 dérivées partielles utiles $\partial_jF_i$ (beaucoup valent 0).
2. $\operatorname{div}F=\partial_xF_1+\partial_yF_2+\partial_zF_3$ : uniquement les dérivées « diagonales ».
3. $\operatorname{rot}F$ : composante 1 $=\partial_yF_3-\partial_zF_2$ ; composante 2 $=\partial_zF_1-\partial_xF_3$ ; composante 3 $=\partial_xF_2-\partial_yF_1$ (permutation circulaire $1\to2\to3\to1$).
4. Vérifier : si $F=\operatorname{grad}f$, alors $\operatorname{rot}F=0$ (test rapide) ; si $F=\operatorname{rot}G$, alors $\operatorname{div}F=0$.

**Gradient/Laplacien d'une fonction de $r$ (radiale)**
1. Dériver $r^2=\sum(x_i-a_i)^2$ : $r_{x_i}=\frac{x_i-a_i}{r}$ ; donc $\nabla r=\frac{x-a}{r}$.
2. Règle de la chaîne : $\partial_i\Psi(r)=\Psi'(r)\frac{x_i-a_i}{r}$, soit $\nabla\Psi(r)=\Psi'(r)\frac{x-a}{r}$.
3. Pour $\Delta$, utiliser directement $\Psi''+\frac{n-1}{r}\Psi'$, ou re-dériver avec Leibniz.

**Calculer un Laplacien en polaires** : écrire $f$ en fonction de $(r,\theta)$ avec $x=r\cos\theta$, $y=r\sin\theta$ ; appliquer $g_{rr}+g_r/r+g_{\theta\theta}/r^2$. Ensuite revenir en $(x,y)$ si demandé ($r=\sqrt{x^2+y^2}$).

**Prouver une identité du Thm 1.2** : développer en composantes, appliquer Leibniz, regrouper ; les dérivées croisées se simplifient par Schwarz (exige $C^2$).

## Exemples

> [!example] Ex. 1.3 — Le champ en $1/r$, pas à pas ($n$ quelconque)
> **Énoncé.** $a=(a_1,\dots,a_n)$ est un point fixé (la « source »), $x=(x_1,\dots,x_n)$ le point courant, et
> $$r=\sqrt{\textstyle\sum_{j=1}^n(x_j-a_j)^2}=\Vert x-a\Vert\quad(\text{distance de }x\text{ à }a),\qquad f(x)=\frac1r .$$
> Calculer **sans** le Thm 1.2 : $F=\operatorname{grad}f$, $\Delta f$, $\operatorname{div}F$, puis $\operatorname{rot}F$ si $n=3$.
> **Étape 0 : le domaine.** $1/r$ n'existe pas en $r=0$, c.-à-d. en $x=a$. On travaille donc sur $\Omega=\mathbb R^n\setminus\{a\}$. Physiquement : $f$ est le potentiel de Newton/Coulomb d'une masse ou d'une charge placée en $a$.
>
> **Étape 1 : la brique de base $r_{x_i}=\partial r/\partial x_i$.** Tout le reste en découle, donc on la calcule une fois pour toutes.
> - On part de $r^2=\sum_j(x_j-a_j)^2$ (plus facile à dériver que la racine).
> - On dérive les deux membres par rapport à $x_i$ :
>   - à gauche, règle de la chaîne : $\partial_i(r^2)=2r\,r_{x_i}$ ;
>   - à droite, seul le terme $j=i$ dépend de $x_i$ : $\partial_i\sum_j(x_j-a_j)^2=2(x_i-a_i)$.
> - D'où $2r\,r_{x_i}=2(x_i-a_i)$, et
> $$\boxed{r_{x_i}=\frac{x_i-a_i}{r}}\qquad\text{soit}\qquad\operatorname{grad}r=\frac{x-a}{r}.$$
> - Contrôle : $\frac{x-a}{r}$ est le **vecteur unité** qui part de $a$ vers $x$. Logique : la distance à $a$ augmente le plus vite quand on s'éloigne de $a$ en ligne droite, avec une pente de 1. En 2D avec $a=0$ : $\partial_x\sqrt{x^2+y^2}=\frac{x}{\sqrt{x^2+y^2}}$ ✓.
>
> **Étape 2 : le gradient.** On écrit $f=r^{-1}$ et on dérive comme $(u^{-1})'=-u^{-2}u'$ :
> $$f_{x_i}=-r^{-2}\,r_{x_i}=-\frac1{r^2}\cdot\frac{x_i-a_i}{r}=-\frac{x_i-a_i}{r^3}.$$
> On range les $n$ composantes dans un vecteur :
> $$F=\operatorname{grad}f=-\frac{1}{r^3}(x_1-a_1,\dots,x_n-a_n)=-\frac{x-a}{r^3}.$$
> - Direction : $-(x-a)$, donc $F$ pointe **vers $a$** (champ attractif).
> - Norme : $\Vert F\Vert=\frac{\Vert x-a\Vert}{r^3}=\frac{r}{r^3}=\frac1{r^2}$. C'est la loi en $1/r^2$ de Newton et de Coulomb.
>
> **Étape 3 : une dérivée seconde $f_{x_ix_i}$.** On dérive $f_{x_i}=-\dfrac{x_i-a_i}{r^3}$ encore une fois par rapport à $x_i$. C'est un quotient $-\dfrac uv$ avec :
>
> | | fonction | dérivée par rapport à $x_i$ |
> |---|---|---|
> | numérateur | $u=x_i-a_i$ | $u'=1$ |
> | dénominateur | $v=r^3$ | $v'=3r^2\,r_{x_i}=3r^2\cdot\frac{x_i-a_i}{r}=3r\,(x_i-a_i)$ |
>
> - Règle du quotient $\left(\frac uv\right)'=\frac{u'v-uv'}{v^2}$ :
> $$\partial_i\!\left(\frac{x_i-a_i}{r^3}\right)=\frac{1\cdot r^3-(x_i-a_i)\cdot3r(x_i-a_i)}{r^6}=\frac{r^3-3r(x_i-a_i)^2}{r^6}=\frac{r^2-3(x_i-a_i)^2}{r^5}$$
>   (en simplifiant par $r$ en haut et en bas).
> - On remet le signe $-$ :
> $$\boxed{f_{x_ix_i}=\frac{3(x_i-a_i)^2-r^2}{r^5}}$$
>
> **Étape 4 : le Laplacien, on somme sur $i$.** $\Delta f=\sum_{i=1}^nf_{x_ix_i}=\dfrac{1}{r^5}\Big(3\sum_i(x_i-a_i)^2-\sum_i r^2\Big)$. Deux sommes à faire **séparément** :
> - $\sum_i(x_i-a_i)^2=r^2$ : c'est la définition de $r$ ;
> - $\sum_{i=1}^n r^2=n\,r^2$ : $r^2$ ne dépend pas de $i$, on l'ajoute $n$ fois (c'est **le** piège de l'exemple).
>
> On obtient
> $$\Delta f=\frac{3r^2-n\,r^2}{r^5}=\frac{3-n}{r^3}.$$
>
> | $n$ | 2 | 3 | 4 |
> |---|---|---|---|
> | $\Delta(1/r)$ | $\frac1{r^3}$ | $\mathbf 0$ (**harmonique**) | $-\frac1{r^3}$ |
>
> - Retenir : $1/r$ est harmonique **seulement en dimension 3**. En dimension $n$ la fonction radiale harmonique est $r^{2-n}$, et $\log r$ en dimension 2.
>
> **Étape 5 : la divergence.** $\operatorname{div}F=\sum_i\partial_iF_i$ avec $F_i=f_{x_i}$, donc $\partial_iF_i=f_{x_ix_i}$ : on somme **exactement les mêmes termes** qu'à l'étape 4.
> $$\operatorname{div}F=\Delta f=\frac{3-n}{r^3}.$$
> - En 3D, $\operatorname{div}F=0$ partout sauf en $a$, où le champ n'est pas défini : toute la « source » est concentrée au point $a$ (voir le flux $4\pi$ dans [[06_Theoreme_De_La_Divergence]]).
>
> **Étape 6 : le rotationnel ($n=3$).** On prend la composante 1 : $\partial_{x_2}F_3-\partial_{x_3}F_2$, avec $F_3=-(x_3-a_3)\,r^{-3}$.
> - En dérivant par rapport à $x_2$, le facteur $(x_3-a_3)$ est une **constante** ; seul $r^{-3}$ bouge :
> $$\partial_{x_2}F_3=-(x_3-a_3)\cdot(-3)r^{-4}\,r_{x_2}=\frac{3(x_3-a_3)(x_2-a_2)}{r^5}.$$
> - Même calcul en échangeant les indices 2 et 3 : $\partial_{x_3}F_2=\dfrac{3(x_2-a_2)(x_3-a_3)}{r^5}$, c'est **le même nombre**.
> - Leur différence est donc nulle. Les composantes 2 et 3 s'annulent de la même façon, d'où
> $$\operatorname{rot}F=0.$$
> - C'est ce que prédit le Thm 1.2 (ii) ($\operatorname{rot}\operatorname{grad}=0$) ; ici, on l'a vérifié à la main.
>
> **À emporter à l'examen.** $\operatorname{grad}r=\frac{x-a}{r}$ ; $\operatorname{grad}\frac1r=-\frac{x-a}{r^3}$ ; $\Delta\frac1r=\frac{3-n}{r^3}$. Pour toute fonction de $r$, commencer par $r_{x_i}=\frac{x_i-a_i}{r}$, puis appliquer la règle de la chaîne.

> [!example] Ex. 1.4 — Calcul direct
> $F(x,y,z)=(x^2-e^y,\ \sin z,\ y^2+z)$.
> $\operatorname{div}F=\partial_x(x^2-e^y)+\partial_y(\sin z)+\partial_z(y^2+z)=2x+0+1=2x+1.$
> $\operatorname{rot}F=\big(\partial_yF_3-\partial_zF_2,\ \partial_zF_1-\partial_xF_3,\ \partial_xF_2-\partial_yF_1\big)=\big(2y-\cos z,\ 0-0,\ 0+e^y\big).$
> Résultat : $\operatorname{rot}F=(2y-\cos z,\,0,\,e^y)$. Ce champ n'est pas un gradient (rot $\ne0$).

> [!example] Laplacien radial par la formule (Ex. 1.3 des exercices)
> Montrons $\Delta\Psi(r)=\Psi''+\frac{n-1}r\Psi'$. On a $f_{x_i}=\Psi'\frac{x_i}r$ puis
> $f_{x_ix_i}=\Psi''\frac{x_i^2}{r^2}+\Psi'\left(\frac1r-\frac{x_i^2}{r^3}\right)$. Somme sur $i$ : $\sum x_i^2=r^2$ et $\sum1=n$ donnent $\Psi''+\Psi'\left(\frac nr-\frac1r\right)$ ✓.
> **Harmoniques radiales** : $\Psi''=\frac{1-n}r\Psi'\Rightarrow(\log\Psi')'=\frac{1-n}r\Rightarrow\Psi'=r^{1-n}\Rightarrow\Psi=\log r$ ($n=2$) ou $\frac{r^{2-n}}{2-n}$ ($n\ge3$).
> **Application rapide** : $\Delta(r^2)=2+\frac{n-1}r\cdot2r=2n$ ; $\Delta r=\frac{n-1}r$.

> [!example] Laplacien en polaires (Ex. 1.4 des exercices)
> $f(x,y)=\sqrt{x^2+y^2}+\left(\arctan\frac yx\right)^2$ sur $x,y>0$. En polaires $g(r,\theta)=r+\theta^2$. Alors $g_{rr}=0$, $g_r=1$, $g_{\theta\theta}=2$ :
> $$\Delta f=0+\frac1r+\frac2{r^2}=\frac{r+2}{r^2}=\frac{\sqrt{x^2+y^2}+2}{x^2+y^2}.$$
> Ingrédients de la preuve : $\partial_xr=\frac xr$, $\partial_yr=\frac yr$, $\partial_x\theta=-\frac y{r^2}$, $\partial_y\theta=\frac x{r^2}$ ; $f_x=\frac xrg_r-\frac y{r^2}g_\theta$, $f_y=\frac yrg_r+\frac x{r^2}g_\theta$, puis re-dériver et additionner (les termes mixtes en $g_{r\theta}$ s'annulent).

> [!example] Application des identités : $\operatorname{div}(f\operatorname{grad}g)$
> Soit $g=r^2/2$ en $\mathbb R^3$ et $f=1/r$ ($r\ne0$). $\operatorname{grad}g=x$, $\Delta g=3$, $\operatorname{grad}f=-x/r^3$. Thm 1.2(iii) :
> $\operatorname{div}(f\operatorname{grad}g)=\frac1r\cdot3+\left(-\frac x{r^3}\right)\cdot x=\frac3r-\frac1r=\frac2r.$
> Contrôle direct : $f\operatorname{grad}g=x/r$, $\operatorname{div}(x/r)=\frac3r-\frac{x\cdot x}{r^3}=\frac2r$ ✓.

## Réflexes QCM

- **Type checking** (Ex. 1.2) : $f$ scalaire, $F$ vecteur.
  - Ont un sens : $\operatorname{grad}f$ (vecteur), $f\operatorname{grad}f$, $F\cdot\operatorname{grad}f$ (scalaire), $\operatorname{div}(fF)$ (scalaire), $\operatorname{rot}(fF)$ (vecteur, $n=3$), $f\operatorname{rot}F$.
  - N'ont **pas** de sens : $\operatorname{div}f$ (div d'un scalaire), $\operatorname{rot}f$, $\operatorname{rot}\operatorname{div}F$ (rot d'un scalaire).
- Les seuls composés « gratuits » : $\operatorname{rot}\operatorname{grad}=0$ et $\operatorname{div}\operatorname{rot}=0$ ; mais $\operatorname{grad}\operatorname{div}F\neq0$ en général et $\operatorname{div}\operatorname{grad}f=\Delta f\ne0$.
- Si on te donne un champ de la forme $\operatorname{grad}(\cdot)$ et on demande son rot : réponse **0** sans calcul. Si on demande $\operatorname{div}$ d'un rot : **0**.
- Si $\operatorname{rot}F\ne0$ (en 3D) ou $\partial_1F_2\neq\partial_2F_1$ (2D) : $F$ n'est **pas** un gradient.
- Champ radial $F=\varphi(r)\,x$ : $\operatorname{rot}F=0$ ; $\operatorname{div}F=n\varphi+r\varphi'$.
- $\operatorname{div}$ ne dépend que des dérivées $\partial_iF_i$ ; si $F_i$ ne dépend pas de $x_i$ pour tout $i$, alors $\operatorname{div}F=0$.
- Laplacien : $\Delta(fg)=f\Delta g+g\Delta f+2\operatorname{grad}f\cdot\operatorname{grad}g$ (se retrouve par (i) + (iii) + (iv)). Le produit de deux harmoniques n'est **pas** harmonique en général.
- Harmoniques à connaître : $x_1$, $x_1x_2$, $x^2-y^2$, $e^x\cos y$, $\log r$ ($n=2$), $1/r$ ($n=3$).
- Rot en 2D est un **scalaire** ; en 3D c'est un **vecteur**.

## Pièges

> [!warning] À éviter
> - Confondre $\Delta f$ (scalaire) avec $\operatorname{grad}f$ ; confondre $\Delta F$ d'un champ (vecteur, composante par composante) avec $\operatorname{div}F$.
> - Signes du rot : composante 2 est $\partial_zF_1-\partial_xF_3$ (et **pas** $\partial_xF_3-\partial_zF_1$).
> - Oublier $\Omega=\mathbb R^n\setminus\{a\}$ pour $1/r$ : le champ $-(x-a)/r^3$ n'est pas défini (et $f$ n'est pas $C^1$) en $a$.
> - Thm 1.2(ii) et (vi) demandent $C^2$ : l'annulation de $\operatorname{rot}\operatorname{grad}f$ utilise Schwarz.
> - Le Laplacien radial dépend de $n$ : $\Psi''+\frac{n-1}r\Psi'$ (avec $n-1$, pas $n$ ni $2$ sauf $n=3$).
> - Polaires : ne pas oublier les facteurs $\frac1r$ et $\frac1{r^2}$ ; $\Delta\ne g_{rr}+g_{\theta\theta}$.
> - $\operatorname{rot}(fF)\neq f\operatorname{rot}F$ : il y a le terme $\operatorname{grad}f\wedge F$ (ordre : grad à gauche, car le produit vectoriel est antisymétrique).
> - $\operatorname{div}(f\operatorname{grad}g)\ne f\Delta g$ : terme croisé $\operatorname{grad}f\cdot\operatorname{grad}g$.

## Liens

- Suite directe : [[02_Integrales_Curvilignes]] (le gradient y donnera $\int_\Gamma\operatorname{grad}f\cdot dl=f(B)-f(A)$ dans [[03_Champs_Derivant_Potentiel]]).
- Usage de $\operatorname{rot}=0$ et $\operatorname{div}=0$ : [[03_Champs_Derivant_Potentiel]].
- div et rot dans les intégrales : [[04_Theoreme_De_Green]], [[06_Theoreme_De_La_Divergence]], [[07_Theoreme_De_Stokes]].
- Index : [[_MATH-203]].
