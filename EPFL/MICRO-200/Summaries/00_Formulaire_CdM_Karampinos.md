---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [6, 7, 8, 9, 10]
source: []
tags: [formulaire, examen]
---

# Formulaire Karampinos (à recopier à la main)

> [!info] Scope
> Condensé des notes 08-15 pour la feuille A4 recto-verso **manuscrite** autorisée pour la partie Karampinos (semaines 6-10). Aux examens 2022 et 2025 : flambage d'une section creuse, puis poutre composite hyperstatique. Détails : [[_MICRO-200]].

## Recto : efforts internes, contraintes, sections (S6-S7)

**Signes** : $y$ haut, $q>0$ **bas**. Face droite d'un morceau de gauche : $N\to$, $V\downarrow$, $M$ antihoraire. $M>0$ : concave vers le haut, **bas tendu**.

**Relations** : $V'=-q$, $M'=V$, $EIw''=M$, $EIw'''=V$, $EIw''''=-q$, $\theta=w'$
Force $F\uparrow$ : $V$ saute de $+F$, $M$ a une cassure. Couple antihoraire $M_0$ : $M$ saute de $-M_0$. $M$ extrémal si $V=0$, ou à un saut, ou à un bout.
Couper **avec** la charge répartie, une coupe par zone. Résultante $\int q\,dx$ en $x_C=\int xq\,dx/\int q\,dx$ (triangle : à $2/3$ de la longueur depuis la pointe).

**Flexion** : $\varepsilon_x=-\dfrac{y-y_0}{\rho}$, $\kappa=\dfrac1\rho=\dfrac{M}{EI}$, $\sigma_x=-\dfrac{M(x)}{I_{z,y_0}}(y-y_0)$, $\lvert\sigma\rvert_{max}=\dfrac{\lvert M\rvert c}{I}=\dfrac{\lvert M\rvert}{S}$

**Sections** : $y_0=\dfrac{\sum A_iy_i}{\sum A_i}$, $I=\sum\left[I_i+A_i(y_i-y_0)^2\right]$ (trou : $A_i,I_i<0$)
Rectangle $\dfrac{bh^3}{12}$ ($h$ dans la direction de flexion), $S=\dfrac{bh^2}6$ ; disque $\dfrac{\pi r^4}4$, $S=\dfrac{\pi r^3}4$ ; tube mince $\pi r^3t$ ; triangle $\dfrac{bh^3}{36}$, $y_0=\dfrac h3$ de la base ; demi-disque $y_0=\dfrac{4r}{3\pi}$, $I=0.11\,r^4$

**Axial + flexion** : $\sigma=\dfrac NA-\dfrac MI(y-y_0)$, axe neutre $y_0'=y_0+\dfrac{N\,I}{M\,A}$

**Composite** : $y_0=\dfrac{\sum E_iA_iy_i}{\sum E_iA_i}$, $\langle EI\rangle=\sum E_i\left[I_i+A_i(y_i-y_0)^2\right]$, $M=\kappa\langle EI\rangle$
$\sigma=-\dfrac{E(y)M}{\langle EI\rangle}(y-y_0)$ : $\varepsilon$ continue, $\sigma$ saute. Max : comparer $E\lvert y-y_0\rvert$ aux faces **et des deux côtés** des interfaces.

**Énergie** : $U=\dfrac12F\delta=\dfrac12M\theta=\displaystyle\int\dfrac{M^2}{2EI}dx$ (superposer $M$, jamais $U$)
Impact : $\delta_{max}=\delta_0\left(1+\sqrt{1+\dfrac{2h}{\delta_0}}\right)$, $\delta_0=\dfrac{Mg}k$ ; $h=0$ : facteur 2 ; mêmes facteurs pour $F$ et $\sigma$

## Verso : flèches, hyperstatique, lames, flambage (S8-S10)

**Conditions** : encastrement $w=w'=0$ ; pivot $w=0,M=0$ ; libre $M=V=0$ ; glissière $w'=0,V=0$ ; raccord : $w$, $w'$ continues

**Console** ($x=0$ encastré, $w<0$ vers le bas)

| Charge | $w(x)$ | $w(L)$ | $w'(L)$ |
|---|---|---|---|
| $F\downarrow$ en $a$, $x\le a$ | $-\frac{Fx^2}{6EI}(3a-x)$ | $a=L$ : $-\frac{FL^3}{3EI}$ | $-\frac{FL^2}{2EI}$ |
| $F\downarrow$ en $a$, $x\ge a$ | $-\frac{Fa^2}{6EI}(3x-a)$ | $-\frac{Fa^2(3L-a)}{6EI}$ | $-\frac{Fa^2}{2EI}$ |
| $M_0$ antihoraire en $L$ | $\frac{M_0x^2}{2EI}$ | $\frac{M_0L^2}{2EI}$ | $\frac{M_0L}{EI}$ |
| $q$ sur $0..L$ | $-\frac{qx^2}{24EI}(6L^2-4Lx+x^2)$ | $-\frac{qL^4}{8EI}$ | $-\frac{qL^3}{6EI}$ |

**Deux appuis** (symétrique : $x\to L-x$, $a\leftrightarrow b$)

| Charge | $w(x)$ | $w(L/2)$ | $w'(0)$ |
|---|---|---|---|
| $F$ au milieu, $x\le L/2$ | $-\frac{Fx}{48EI}(3L^2-4x^2)$ | $-\frac{FL^3}{48EI}$ | $-\frac{FL^2}{16EI}$ |
| $F$ en $a$, $x\le a$, $b=L-a$ | $-\frac{Fbx}{6LEI}(L^2-b^2-x^2)$ | | $-\frac{Fab(L+b)}{6LEI}$ |
| $F$ en $a$ et $L-a$, $x\le a$ | $-\frac{Fx}{6EI}(3aL-3a^2-x^2)$ | $-\frac{Fa(3L^2-4a^2)}{24EI}$ | $-\frac{Fa(L-a)}{2EI}$ |
| $q$ sur $0..L$ | $-\frac{qx}{24EI}(L^3-2Lx^2+x^3)$ | $-\frac{5qL^4}{384EI}$ | $-\frac{qL^3}{24EI}$ |
| $M_0$ antihoraire en $L$ | $-\frac{M_0x}{6LEI}(L^2-x^2)$ | $-\frac{M_0L^2}{16EI}$ | $-\frac{M_0L}{6EI}$ |
| $M_0$ aux deux bouts ($M=M_0$) | $-\frac{M_0x(L-x)}{2EI}$ | $-\frac{M_0L^2}{8EI}$ | $-\frac{M_0L}{2EI}$ |

**Hyperstatique** : redondants = inconnues − équations (2 si aucune force en $x$, sinon 3). Libérer, superposer, compatibilité : force $\to w=0$, moment $\to w'=0$, ressort $w=-R/k$, spirale $w'=-M_s/k_R$. Puis statique, $M=EIw''$, $\sigma$.
Encastré-appui, $q$ : $R_B=\frac38qL$, $M_A=\frac18qL^2$. Bi-encastrée : $q$ : $\frac{qL^2}{12}$ ; $F$ milieu : $\frac{FL}8$, $w=-\frac{FL^3}{192EI}$. Câble $k=\frac{EA}L$ ; console $k=\frac{3EI}{L^3}$

**Lames** : libre $\frac{3EI}{L^3}$, guidée $\frac{12EI}{L^3}$ ($M=\frac{FL}2$), table à 2 lames $\frac{24EI}{L^3}$ ; avec poids $P$ : $K\approx K_0(1-P/P_{cr})$, $P_{cr}=\frac{2\pi^2EI}{L^2}$
Bout : $\begin{bmatrix}F\\M\end{bmatrix}=\begin{bmatrix}12EI/L^3&-6EI/L^2\\-6EI/L^2&4EI/L\end{bmatrix}\begin{bmatrix}w\\\theta\end{bmatrix}$ ; pivot : $K_\theta=\frac{8EI}L\left(3\frac{r^2}{L^2}+3\frac rL+1\right)$

**Flambage** : $F_{cr}=\left(\dfrac{n\pi}{L_{eff}}\right)^2EI$, $\sigma_{cr}=\pi^2E\left(\dfrac{nr}{L_{eff}}\right)^2$, $r^2=\dfrac IA$
$L_{eff}/L$ : pivot-pivot 1 ; encastré-libre 2 ; bi-encastré 0.5 ; encastré-pivot 0.7
Plan $x$-$y$ : $I_z$ ; plan $x$-$z$ : $I_y$ ; appui au milieu dans un plan : $n=2$. **Comparer les $F_{cr}$ des deux plans**, puis $F_{mat}=\sigma_{yield}A$ (section creuse). Croisement : $L_{eff}/r=\pi\sqrt{E/\sigma_{yield}}$ ($n=1$)
Thermique, seulement si les **deux** bouts sont bloqués en $x$ : $\Delta T=\dfrac{\pi^2}\alpha\left(\dfrac r{L_{eff}}\right)^2$
Excentrique : $w_{max}=e\left[\sec\left(\tfrac L2\sqrt{\tfrac F{EI}}\right)-1\right]$, $\sigma_{max}=\dfrac FA\left[1+\dfrac{ec}{r^2}\sec\left(\tfrac L{2r}\sqrt{\tfrac F{EA}}\right)\right]$ (compression, radians)
