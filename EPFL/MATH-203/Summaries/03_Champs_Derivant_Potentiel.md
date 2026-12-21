---
type: summary
area: EPFL
course: MATH-203
status: active
date: 2026-12-21
updated: 2026-12-21
chapters: [3]
source: ["Analyse_Avancée_Pour_Ingénieurs_----_(I_Analyse_vectorielle).pdf"]
tags: [potentiel, champ-conservatif, rotationnel, simplement-connexe, equation-exacte, facteur-integrant]
---

# 03 — Champs qui dérivent d'un potentiel

> [!info] Scope
> Chapitre 3 du livre (pp. 23-38) : définition du potentiel, condition nécessaire $\operatorname{rot}F=0$, pourquoi elle n'est pas suffisante, équivalences avec les intégrales curvilignes, calcul effectif du potentiel, application aux équations différentielles exactes (facteur intégrant).
> Examen : Déf. 3.1, Thm 3.2, Thm 3.3, la Remarque (ii) sur la convexité et la simple connexité, le calcul d'un potentiel (Ex. 3.4, 3.5), le contre-exemple 3.6 sont **le coeur du QCM**. Les équations exactes (Ex. 3.6-3.7) et le potentiel vecteur (Ex. 3.9) sont plutôt des applications à lire.
> Prérequis : [[01_Operateurs_Differentiels]] (grad, rot, div), [[02_Integrales_Curvilignes]] (intégrale $\int_\Gamma F\cdot dl$), [[08_Appendice_Topologie_Courbes_Surfaces]] (connexe, convexe, simplement connexe).

## Intuition

> [!tip] Image physique
> Un champ qui dérive d'un potentiel est un champ de forces **conservatif** : le travail ne dépend pas du chemin. Le potentiel $f$ est une "altitude" et $F=\operatorname{grad}f$ pointe dans la direction de plus forte montée. Aller de $A$ à $B$ donne toujours $f(B)-f(A)$, quel que soit le chemin ; en boucle fermée, on revient à la même altitude : travail nul.

> [!tip] Pourquoi $\operatorname{rot}F=0$ est nécessaire
> Si $F=\operatorname{grad}f$, alors $\partial_j F_i=\partial_i\partial_j f=\partial_i F_j$ par le lemme de Schwarz (dérivées croisées égales, car $f\in C^2$). Donc $\operatorname{rot}F=0$ : le champ n'a pas de "tourbillon local".

> [!tip] Pourquoi ce n'est pas suffisant
> $\operatorname{rot}F=0$ est une condition **locale** (point par point). L'existence de $f$ est une condition **globale** : il faut pouvoir recoller les potentiels locaux. Si le domaine a un trou, on peut tourner autour du trou et revenir avec un "potentiel" décalé de $2\pi$ : c'est le cas de l'angle $\theta$. Le champ $(-y,x)/(x^2+y^2)$ est le "$\operatorname{grad}\theta$" mais $\theta$ n'est pas une fonction univaluée sur $\mathbb R^2\setminus\{0\}$.

## Définitions & formules

**Définition 3.1** (champ qui dérive d'un potentiel). $\Omega\subset\mathbb R^n$ ouvert, $F:\Omega\to\mathbb R^n$. $F$ dérive d'un potentiel sur $\Omega$ s'il existe $f\in C^1(\Omega)$ (le potentiel) tel que
$$F=\operatorname{grad}f=\Big(\frac{\partial f}{\partial x_1},\dots,\frac{\partial f}{\partial x_n}\Big)\quad\text{dans }\Omega.$$

**Théorème 3.2** (condition nécessaire). $\Omega$ ouvert, $F\in C^1(\Omega;\mathbb R^n)$. Si $F$ dérive d'un potentiel alors
$$\frac{\partial F_i}{\partial x_j}-\frac{\partial F_j}{\partial x_i}=0\quad\forall i,j,\ \forall x\in\Omega\qquad(3.1)$$
c'est-à-dire $\operatorname{rot}F=0$.

| Dimension | Condition $\operatorname{rot}F=0$ s'écrit |
| --- | --- |
| $n=2$, $F=(F_1,F_2)$ | une seule égalité : $\partial_x F_2=\partial_y F_1$ |
| $n=3$, $F=(F_1,F_2,F_3)$ | trois égalités : $\partial_yF_3=\partial_zF_2$, $\partial_zF_1=\partial_xF_3$, $\partial_xF_2=\partial_yF_1$ |
| $n$ quelconque | $n(n-1)/2$ égalités $\partial_jF_i=\partial_iF_j$ ($i<j$) |

**Remarque (Thm 3.2, ii-iii)**
- Réciproque **vraie** si $\Omega$ est **convexe**, ou plus généralement **simplement connexe** (dans $\mathbb R^2$ : "sans trou"). Hypothèse : $F\in C^1(\Omega)$ et $\operatorname{rot}F=0$.
- Réciproque **fausse** en général (Ex. 3.6).
- Sur un **domaine** (ouvert **et connexe**) le potentiel est unique **à une constante additive près**.

| Hiérarchie | Convexe $\Rightarrow$ simplement connexe $\Rightarrow$ le test $\operatorname{rot}F=0$ suffit |
| --- | --- |
| Exemples dans $\mathbb R^2$ | $\mathbb R^2$, disque, demi-plan : convexes. $\mathbb R^2$ privé d'une demi-droite : simplement connexe, non convexe. $\mathbb R^2\setminus\{0\}$, couronne : **pas** simplement connexe. |

**Théorème 3.3** (équivalences). $\Omega\subset\mathbb R^n$ **domaine** (ouvert connexe), $F\in C^0(\Omega;\mathbb R^n)$ (seulement continu). Équivalent :

1. $F$ dérive d'un potentiel sur $\Omega$ ;
2. $\int_\Gamma F\cdot dl=0$ pour toute courbe simple, fermée, régulière par morceaux $\Gamma\subset\Omega$ ;
3. $\int_{\Gamma_1}F\cdot dl=\int_{\Gamma_2}F\cdot dl$ pour deux courbes simples régulières par morceaux de $A$ à $B$ dans $\Omega$ (indépendance du chemin).

Et dans ce cas : $\displaystyle\int_\Gamma F\cdot dl=f(B)-f(A)$ pour toute courbe de $A$ à $B$ (chaîne : $\frac{d}{dt}f(\gamma(t))=\operatorname{grad}f\cdot\gamma'$).

> [!note] Ce que Thm 3.3 donne en pratique
> - (2) $\Rightarrow$ non-existence : **une seule** courbe fermée avec $\oint F\cdot dl\neq0$ prouve que $F$ ne dérive d'aucun potentiel.
> - Le Thm 3.3 ne demande que la continuité, alors que le Thm 3.2 demande $C^1$ et ne donne qu'une implication.

## Méthode

> [!abstract] A. Décider si $F$ dérive d'un potentiel
> 1. Fixer le domaine de définition de $F$ (où $F$ est $C^1$). Attention aux points où un dénominateur s'annule.
> 2. Calculer $\operatorname{rot}F$. Si $\neq0$ en un point : **NON**, fini. Pour le justifier à l'écrit, on peut aussi exhiber une courbe fermée avec $\oint F\cdot dl\neq0$.
> 3. Si $\operatorname{rot}F=0$ : examiner la topologie de $\Omega$.
>    - $\Omega$ convexe / simplement connexe : **OUI**.
>    - $\Omega$ avec un trou : **indécidable** par le rot seul. Calculer $\oint F\cdot dl$ sur une courbe qui entoure le trou (typiquement un cercle). Si $\ne0$ : NON. Si $=0$ sur tous les cercles autour du trou : il faut construire $f$.

> [!abstract] B. Trouver le potentiel (intégration successive)
> Cas $n=2$ : $f_x=F_1$, $f_y=F_2$.
> 1. Intégrer $f_x=F_1$ en $x$ : $f=\int F_1\,dx+\alpha(y)$.
> 2. Dériver en $y$ et égaler à $F_2$ : $\partial_y\!\int F_1dx+\alpha'(y)=F_2$. Les termes en $x$ **doivent s'annuler** (c'est la condition $\operatorname{rot}F=0$ qui le garantit) ; on isole $\alpha'(y)$.
> 3. Intégrer $\alpha'$ : $\alpha(y)=\dots+c$.
>
> Cas $n=3$ : $f=\int F_1dx+\alpha(y,z)$, puis $\alpha_y=F_2-\partial_y\!\int F_1dx$ donne $\alpha=\int(\cdot)dy+\beta(z)$, puis $\beta'(z)$ se tire de $f_z=F_3$. Une constante finale $\beta$.
> Vérification finale : recalculer $\operatorname{grad}f$.

> [!abstract] C. Formule du potentiel par rayon (domaine étoilé en 0, ex. 3.2)
> Si $\Omega$ est convexe contenant $0$ et $\operatorname{rot}F=0$ :
> $$f(x)=\int_0^1F(tx)\cdot x\,dt$$
> (travail le long du segment $0\to x$). Pratique si l'intégration successive est lourde. Preuve : $\partial_t[tF_j(tx)]=\partial_{x_j}[\sum_ix_iF_i(tx)]$ grâce à $\partial_jF_i=\partial_iF_j$, donc $\partial_jf=\int_0^1\partial_t[tF_j(tx)]dt=F_j(x)$.

> [!abstract] D. Équation exacte $F_1(t,u)+F_2(t,u)\,u'=0$ (Ex. 3.6-3.7)
> 1. Poser $F=(F_1,F_2)$ et tester $\partial_xF_2=\partial_yF_1$ (équation **exacte**).
> 2. Trouver $f$ avec $\operatorname{grad}f=F$. Alors $\frac{d}{dt}f(t,u(t))=F_1+u'F_2=0$ : les solutions sont **implicitement** $f(t,u(t))=c$. La condition initiale fixe $c$.
> 3. Si l'équation n'est pas exacte : chercher un **facteur intégrant** $W(x,y)\neq0$ (régulier) tel que $WF$ dérive d'un potentiel $\Phi$. Comme $W\ne0$, $\Phi(t,u(t))=c$ résout encore l'équation (on a multiplié par $W$). Le livre donne $W$ en indication ; en pratique on teste $\partial_x(WF_2)=\partial_y(WF_1)$.

## Exemples

> [!example] Ex. 3.4 — potentiel dans $\mathbb R^2$
> $F=(4x^3y^2,\,2x^4y+y)$ sur $\mathbb R^2$ (convexe).
> - $\partial_xF_2-\partial_yF_1=8x^3y-8x^3y=0$. Donc $F=\operatorname{grad}f$.
> - $f_x=4x^3y^2\Rightarrow f=x^4y^2+\alpha(y)$.
> - $f_y=2x^4y+\alpha'(y)=2x^4y+y\Rightarrow\alpha'=y\Rightarrow\alpha=y^2/2+c$.
> - **$f(x,y)=x^4y^2+\dfrac{y^2}{2}+c$.**

> [!example] Ex. 3.5 — potentiel dans $\mathbb R^3$
> $F=(2x\sin z,\ ze^y,\ x^2\cos z+e^y)$.
> - $\operatorname{rot}F=(\partial_yF_3-\partial_zF_2,\ \partial_zF_1-\partial_xF_3,\ \partial_xF_2-\partial_yF_1)=(e^y-e^y,\ 2x\cos z-2x\cos z,\ 0-0)=0$, et $\mathbb R^3$ convexe.
> - $f_x=2x\sin z\Rightarrow f=x^2\sin z+\alpha(y,z)$.
> - $f_y=\alpha_y=ze^y\Rightarrow\alpha=ze^y+\beta(z)$.
> - $f_z=x^2\cos z+e^y+\beta'(z)=x^2\cos z+e^y\Rightarrow\beta'=0$.
> - **$f=x^2\sin z+ze^y+\beta$**, $\beta$ constante.

> [!example] Ex. 3.6 — le contre-exemple fondamental
> $F(x,y)=\Big(\dfrac{-y}{x^2+y^2},\ \dfrac{x}{x^2+y^2}\Big)$, défini et $C^\infty$ sur $\Omega_4=\mathbb R^2\setminus\{0\}$.
>
> **Le rotationnel est nul partout** : $\partial_x\frac{x}{x^2+y^2}-\partial_y\frac{-y}{x^2+y^2}=\frac{y^2-x^2}{(x^2+y^2)^2}-\frac{y^2-x^2}{(x^2+y^2)^2}=0$.
>
> **Pourtant** : sur le cercle unité $\gamma(\theta)=(\cos\theta,\sin\theta)$, $F(\gamma)=(-\sin\theta,\cos\theta)=\gamma'$, donc
> $$\oint_\Gamma F\cdot dl=\int_0^{2\pi}1\,d\theta=2\pi\neq0.$$
> Par Thm 3.3 (ii), $F$ ne dérive d'aucun potentiel sur $\Omega_4$ (qui n'est pas simplement connexe : trou en $0$).
>
> **Sur des sous-domaines**, $F$ a un potentiel :
> - $\Omega_1=\{y>0\}$ (convexe) : $f_x=\frac{-y}{x^2+y^2}\Rightarrow f=-\operatorname{arctg}\frac xy+\alpha(y)$ ; $f_y=\frac{x}{x^2+y^2}$ force $\alpha'=0$. Donc $f=-\operatorname{arctg}(x/y)+\alpha_+$. Vérif. : $\partial_y[-\operatorname{arctg}(x/y)]=\frac{1}{1+x^2/y^2}\cdot\frac{x}{y^2}=\frac{x}{x^2+y^2}$.
> - $\Omega_2=\{y<0\}$ : même formule avec constante $\alpha_-$.
> - $\Omega_3=\mathbb R^2\setminus\{(x,0):x\le0\}$ (simplement connexe, non convexe) : il faut recoller le long de $\{y=0,x>0\}$. Limites pour $x>0$ : $y\to0^+$ donne $-\frac\pi2+\alpha_+$, $y\to0^-$ donne $+\frac\pi2+\alpha_-$. Continuité si $\alpha_+=\alpha_-+\pi$. On pose alors $f=\alpha_-+\frac\pi2$ sur $\{y=0,x>0\}$.
> - Sur $\Omega_4$, recoller aussi le long de $\{y=0,x<0\}$ est impossible : les limites sont $\frac{3\pi}2+\alpha_-$ et $-\frac\pi2+\alpha_-$, différant de $2\pi$. C'est exactement l'obstruction "angle $\theta$".
>
> Conclusion : $\Omega_1,\Omega_2,\Omega_3$ : OUI ; $\Omega_4$ : NON.

> [!example] Ex. 3.6 (corrigé) — équation exacte
> $u^2u'+\sin t=0$, $u(0)=3$. Ici $F=(\sin x,\ y^2)$ ($F_1$ multiplie le terme sans $u'$, $F_2$ multiplie $u'$), $\partial_xF_2=0=\partial_yF_1$. Potentiel $f=-\cos x+\frac{y^3}{3}$. Solution implicite $\frac{u^3}{3}-\cos t=c$. $u(0)=3$ : $9-1=8=c$. Donc $u^3=3\cos t+24$, **$u(t)=(3\cos t+24)^{1/3}$**.

> [!example] Ex. 3.7 (corrigé) — facteur intégrant
> $4t\sin(tu)+u(t^2+1)\cos(tu)+u'(t^2+1)t\cos(tu)=0$. Ici $F_1=4x\sin(xy)+y(x^2+1)\cos(xy)$, $F_2=(x^2+1)x\cos(xy)$ ; $\partial_xF_2\neq\partial_yF_1$ (non exacte).
> Avec $W=1+x^2>0$ : $WF$ dérive de $\Phi=(x^2+1)^2\sin(xy)$. Vérif. : $\Phi_y=(x^2+1)^2x\cos(xy)=WF_2$ ; $\Phi_x=4x(x^2+1)\sin(xy)+(x^2+1)^2y\cos(xy)=WF_1$.
> Solution implicite : $(t^2+1)^2\sin(tu(t))=c$.

> [!example] Test d'un champ avec trou : $F=\frac{(-x,-y)}{(x^2+y^2)^2}$ contre $G=\frac{(y^3,-xy^2)}{(x^2+y^2)^2}$ sur $\mathbb R^2\setminus\{0\}$
> Les deux ont $\operatorname{rot}=0$ (ex. 3.8). Pour $F$ : $f=\dfrac1{2(x^2+y^2)}$ convient ($\partial_xf=-x(x^2+y^2)^{-2}$, idem en $y$) : **OUI**, malgré le trou. Pour $G$ : sur le cercle unité, $G(\gamma)\cdot\gamma'=(\sin^3t,-\cos t\sin^2t)\cdot(-\sin t,\cos t)=-\sin^4t-\cos^2t\sin^2t=-\sin^2t$, donc $\oint=-\int_0^{2\pi}\sin^2t\,dt=-\pi\ne0$ : **NON**. Moralité : avec un trou, on ne conclut pas sans calcul.

## Réflexes QCM

- Premier réflexe : calculer $\operatorname{rot}F$. Non nul $\Rightarrow$ réponse NON sans discussion de domaine.
- $\operatorname{rot}F=0$ **et** domaine $\mathbb R^n$, disque, boule, demi-plan, pavé : OUI (convexe).
- $\operatorname{rot}F=0$ sur $\mathbb R^2\setminus\{0\}$ : **méfiance**. Vérifier $\oint$ sur le cercle unité. Candidat typique : $(-y,x)/(x^2+y^2)$ ($2\pi$).
- Test rapide d'une circulation : si $F=\operatorname{grad}f$ alors $\oint=0$ pour toute courbe fermée ; si l'énoncé donne un chemin et le champ potentiel, utiliser $f(B)-f(A)$.
- Le potentiel est défini à une **constante près** ; sur un domaine non connexe, une constante **par composante**.
- Vérifier vite un potentiel proposé : dériver et comparer composante par composante.
- Équation $F_1+F_2u'=0$ exacte $\iff\partial_xF_2=\partial_yF_1$. Ne pas inverser les rôles de $F_1$, $F_2$.
- Si $F=(P,Q)$ avec $P=P(x)$ seul et $Q=Q(y)$ seul : toujours potentiel (variables séparées), $f=\int P+\int Q$.

> [!warning] Pièges
> - **$\operatorname{rot}F=0\not\Rightarrow$ potentiel** sans hypothèse topologique. Contre-exemple canonique : $(-y,x)/(x^2+y^2)$ sur $\mathbb R^2\setminus\{0\}$.
> - Ne pas confondre le **domaine de définition de $F$** (qui peut avoir des trous) avec $\mathbb R^2$ : toujours chercher les points où $F$ n'est pas définie.
> - "Simplement connexe" $\ne$ "connexe" : une couronne est connexe mais pas simplement connexe.
> - $\operatorname{arctg}(y/x)$ n'est pas défini sur $x=0$ et saute de $\pi$ ailleurs : un potentiel donné par une formule en $\operatorname{arctg}$ n'est valable que sur un demi-plan ou une région fendue, pas sur $\mathbb R^2\setminus\{0\}$.
> - Dans l'intégration successive, si des termes en $x$ restent dans $\alpha'(y)$, c'est une **erreur de calcul** (ou $\operatorname{rot}F\neq0$).
> - Facteur intégrant : $W$ ne doit jamais s'annuler (sinon on perd/ajoute des solutions).
> - Thm 3.3 : "toute courbe fermée simple" suffit, mais une seule courbe avec $\oint\ne0$ réfute déjà le potentiel. Un $\oint=0$ sur **une** courbe ne prouve rien.

## Liens

- [[01_Operateurs_Differentiels]] : $\operatorname{rot}\operatorname{grad}f=0$ (c'est la raison profonde du Thm 3.2).
- [[02_Integrales_Curvilignes]] : calcul de $\int F\cdot dl$, indépendance du chemin.
- [[04_Theoreme_De_Green]] : explique pourquoi $\oint=0$ quand $\operatorname{rot}F=0$ et pas de trou ($\oint_{\partial\Omega}F\cdot dl=\iint\operatorname{rot}F$), et pourquoi le trou casse tout.
- [[07_Theoreme_De_Stokes]] : version 3D de cette idée.
- [[08_Appendice_Topologie_Courbes_Surfaces]] : convexe, connexe, simplement connexe.
- [[_MATH-203]]
