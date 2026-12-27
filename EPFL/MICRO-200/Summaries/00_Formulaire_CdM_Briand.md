---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-23
updated: 2026-12-23
lectures: [1, 2, 3, 4, 5]
source: []
tags: [formulaire, examen]
---

# Formulaire Briand (à recopier à la main)

> [!info] Scope
> Condensé des notes 01-07 pour la feuille A4 recto-verso **manuscrite** autorisée pour la partie Briand (semaines 1-5). Détails : [[_MICRO-200]].

## Recto : barres, Hooke, énergie (S1-S3)

**Statique** : $\sum F_x=\sum F_y=\sum M_z=0$. Pivot $F_x,F_y$ ; roulette $F_\perp$ ; encastrement $F_x,F_y,M$ ; glissière $F_\perp,M$. $N>0$ = traction, toujours dessiné sortant de la coupe.

**1D** : $\sigma=N/A$, $\tau=V/A_\parallel$, $\sigma=E\varepsilon$, $\tau=G\gamma$, $\varepsilon=du/dx$, $\dfrac{dN}{dx}+q+B_xA=0$

**Barre** : $\delta=\dfrac{NL}{EA}+\alpha\Delta T L=\int\left(\dfrac{N}{EA}+\alpha\Delta T\right)dx$ ; $k=EA/L$ ; série $1/k=\sum1/k_i$ ; parallèle $k=\sum k_i$
Bloquée : $\sigma=-E\alpha\Delta T$. Jeu $d$ : $R=(\sum\alpha_iL_i\Delta T-d)/\sum f_i$, $f=L/EA$
$\int\dfrac{dx}{(a+bx)^2}=\dfrac{-1}{b(a+bx)}$
 donc B descend).

Frottement : sens imposé
𝐹𝑓𝑟 =𝜇𝑁 avec 𝜇 >0 : la relation fixe le signe, donc le frottement doit être dessiné dans son sens physique, contre le mouvement (ou le mouvement éventuel).


￼￼￼Liaisons élastiques (S1, p. 31-32)
**Hooke 3D** : $\varepsilon_x=\frac1E[\sigma_x-\nu(\sigma_y+\sigma_z)]$ (+ permutations), $\gamma=\tau/G$, $G=\dfrac{E}{2(1+\nu)}$
$\sigma_x=\dfrac{E}{(1+\nu)(1-2\nu)}[(1-\nu)\varepsilon_x+\nu(\varepsilon_y+\varepsilon_z)]$
$\Delta V/V=\sum\varepsilon=\dfrac{1-2\nu}{E}\sum\sigma$ ; $\gamma_{xy}=\partial_yu+\partial_xv=2\varepsilon_{xy}$

**Contraintes planes** $\sigma_z=0$ : $\sigma_x=\dfrac{E}{1-\nu^2}(\varepsilon_x+\nu\varepsilon_y)$, $\varepsilon_z=-\dfrac\nu E(\sigma_x+\sigma_y)$
**Déformations planes** $\varepsilon_z=0$ : $\sigma_z=\nu(\sigma_x+\sigma_y)$
**Équilibre** : $\sigma_{ij,j}+B_i=0$

**Réservoirs** ($t<0.1r$, $p=P_{int}-P_{ext}$) : cylindre $\sigma_\theta=pr/t$, $\sigma_l=pr/2t$ ; sphère $pr/2t$
$\varepsilon_\theta=\frac{pr}{2tE}(2-\nu)$, $\varepsilon_l=\frac{pr}{2tE}(1-2\nu)$, sphère $\frac{pr}{2tE}(1-\nu)$

**Énergie** : $U=\dfrac{F\delta}2=\sum\dfrac{N_i^2L_i}{2E_iA_i}$ ; $u_0=\frac12\sum(\sigma\varepsilon+\tau\gamma)$ ; thermique : $u_0=\frac12E(\varepsilon-\alpha\Delta T)^2$

## Verso : transformation, défaillance, torsion (S4-S5)

$\sigma_{x'}=\dfrac{\sigma_x+\sigma_y}2+\dfrac{\sigma_x-\sigma_y}2\cos2\theta+\tau_{xy}\sin2\theta$
$\tau_{x'y'}=-\dfrac{\sigma_x-\sigma_y}2\sin2\theta+\tau_{xy}\cos2\theta$ ($\theta>0$ antihoraire, $\sigma_{x'}+\sigma_{y'}$ constant)
Déformations : idem avec $\varepsilon$ et $\gamma/2$
$\sigma_{1,2}=\sigma_{ave}\pm R$, $R=\sqrt{\left(\frac{\sigma_x-\sigma_y}2\right)^2+\tau_{xy}^2}=\tau_{max}$, $\tan2\theta_p=\dfrac{2\tau_{xy}}{\sigma_x-\sigma_y}$, $\theta_s=\theta_p\pm45^\circ$
3D : $\det(\sigma-\lambda I)=0$, $\tau_{max}=(\sigma_1-\sigma_3)/2$ (compter $\sigma_3=0$)
Mohr : $A(\sigma_x,\tau_{xy})$, $B(\sigma_y,-\tau_{xy})$, $\tau+$ vers le bas, angles $2\theta$
$\sigma_{VM}=\sqrt{\frac12[(\sigma_1-\sigma_2)^2+(\sigma_2-\sigma_3)^2+(\sigma_1-\sigma_3)^2]}$ ; plan : $\sqrt{\sigma_x^2-\sigma_x\sigma_y+\sigma_y^2+3\tau^2}$
$FS=\sigma_{yield}/\sigma_{max}$ (ou $/\sigma_{VM}$). Traction + torsion, contrainte normale max $\sigma_a$ : $\sigma=\sigma_a-\tau^2/\sigma_a$

**Torsion** : $\gamma=r\phi/L$, $\tau=Tr/I_p$ ($T$ interne), $\phi=\sum\dfrac{T_iL_i}{G_iI_{pi}}=\int\dfrac{T\,dx}{GI_p}$, $k_t=GI_p/L$
$I_p=\pi d^4/32=\pi c^4/2$ ; creux $\pi(c^4-b^4)/2$ ; mince $2\pi r^3t$ ; plein $\tau_{max}=16T/\pi d^3$
Couple distribué : $T(x)=\int_x^L t\,dx'$ ; concentrique : $k=\sum k_i$
$P=T\omega$, $\omega=2\pi f=2\pi n/60$ ; concentration : $\tau_{max}=K\,Tc/I_p$
Non circulaire : $\tau=\dfrac{T}{C_1ab^2}$, $\phi=\dfrac{TL}{C_2ab^3G}$ ; carré $C_1=0.208$, $C_2=0.1406$
$U=\dfrac{T\phi}2=\dfrac{T^2L}{2GI_p}$
