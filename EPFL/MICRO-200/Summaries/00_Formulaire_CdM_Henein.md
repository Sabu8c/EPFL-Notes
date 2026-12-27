---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [10, 11, 12, 13]
source: []
tags: [formulaire, examen]
---

# Formulaire Henein (à recopier à la main)

> [!info] Scope
> Condensé des notes 16-22 pour la feuille A4 recto-verso **manuscrite** autorisée pour la partie Henein (semaines 10-14). L'examen de janvier 2026 avait 4 exercices : Grübler, guidages flexibles, courroie, oscillateurs. Les roulements (note 23, optionnels) n'y sont pas. Détails : [[_MICRO-200]].

## Recto : ressorts, oscillateurs, cinématique (S10-S11)

**Oscillateur** : $f=\dfrac1{2\pi}\sqrt{\dfrac{k_{eq}}{m_{eq}}}=\dfrac1{2\pi}\sqrt{\dfrac{K_\alpha}J}\approx\dfrac1{2\sqrt{x_0}}$ ($x_0$ = flèche statique en m)
Une seule coordonnée : $\frac12k_{eq}x^2=\sum\frac12k_ix_i^2$, $\frac12m_{eq}v^2=\sum\left(\frac12m_iv_i^2+\frac12J_i\omega_i^2\right)$. Puis $f/f_a=\sqrt{(k/k_a)/(J/J_a)}$
$J$ : point $mr^2$ ; barre par un bout $\frac{ml^2}3$, par le centre $\frac{ml^2}{12}$ ; disque $\frac{mr^2}2$ ; anneau $mr^2$

**Combinaisons** : série $\frac1K=\sum\frac1{K_i}$ ; parallèle $\sum K_i$ ; à distance $r$ d'un pivot $K_\alpha=Kr^2$ ; levier $k\left(\frac ba\right)^2$ ($b$ côté ressort)

| Ressort | $K$ | course adm. | force adm. | énergie | $\eta_A$ |
|---|---|---|---|---|---|
| Traction $b\times h$ | $\frac{Ebh}l$ | $\frac{\sigma l}E$ | $\sigma bh$ | $\frac{\sigma^2bhl}{2E}$ | 1 |
| Flexion, moment $M$ | $\frac{Ebh^3}{12l}$ | $\frac{2\sigma l}{Eh}$ | $\frac{\sigma bh^2}6$ | $\frac{\sigma^2bhl}{6E}$ | 1/3 |
| Flexion, force $F$ | $\frac{Ebh^3}{4l^3}$ | $\frac{2\sigma l^2}{3Eh}$ | $\frac{\sigma bh^2}{6l}$ | $\frac{\sigma^2bhl}{18E}$ | 1/9 |
| Torsion, barre $d$ | $\frac{G\pi d^4}{32l}$ | $\frac{2\tau l}{Gd}$ | $\frac{\tau\pi d^3}{16}$ | $\frac{\tau^2\pi d^2l}{16G}$ | ≈ 1/3 |
| Hélicoïdal, $n$ spires | $\frac{Gd^4}{8nD^3}$ | $\frac{n\tau\pi D^2}{Gd}$ | $\frac{\tau\pi d^3}{8D}$ | $\frac{n\tau^2\pi^2d^2D}{16G}$ | ≈ 1/3 |

$G=\frac E{2(1+\nu)}\approx\frac E{2.6}$, $\tau_{adm}\approx\frac{\sigma_{adm}}2$ ; $D$ moyen $=D_a-d$ ; flambage si $L_0>5D$
Égale résistance : $h\propto\sqrt x$ ou $b\propto x$. Isolation vibratoire si $\omega/\omega_0>\sqrt2$

**Grübler** : $M=\sum d_i-6b$ (3D), $\sum d_i-3b$ (2D), $b=k-n+1$ ($n$ **avec la base** ; pivot commun à $s$ segments = $s-1$)
$DOH=DOF-M$ ($DOF$ **à vue**, le même en 2D et 3D) ; $DOF_{int}=DOF-DOS_{effecteur}$ (tige à rotules : 1 interne)
$d_i$ : pivot 1, glissière 1, cardan 2, rotule 3, appui ponctuel 5, lame 3, tige 5

**Guidages flexibles** : lame $L_3^3$, tige $R_1^5$ (bloque **sa ligne d'action**), coin $C_1^5$, soufflet $B_1^5$ ; lame = 3 tiges dans son plan
$x_n$ bloqué $n$ fois ; $x^F$ libre ; $p$ mouvement parasite ; $L$ libre localement (conflit de mouvements parasites)
$DOF$ = nombre de $F$ ; $DOH=\sum(n-1)$ ; contrôles : $\sum$ indices = $\sum$ DOF bloqués, et $DOH=DOF-M$
Contraintes parallèles : 2 sur le même axe $x_2$ ; 2 axes $x_1rz_1$ ; 3 dans un plan $x_1rz_2$ ; 3 non coplanaires $x_1ry_1rz_1$ ; 4 : une rotation doublée

## Verso : dimensionnement, transmissions (S11-S13)

**Table à 2 lames** : $K=\dfrac{24EI}{l^3}=\dfrac{2Ebh^3}{l^3}$, $x_{adm}=\dfrac{\sigma_{adm}l^2}{3Eh}$, parasite $\lambda=\dfrac{3x^2}{5l}$, entraînement à $l/2$, $N_c=\dfrac{2\pi^2EI}{l^2}$
Cols ($\xi=2l_c/l$, $g=\xi(3-3\xi+\xi^2)$) : $K=\dfrac{2Ebh^3}{g\,l^3}$, $x_{adm}=g\dfrac{\sigma_{adm}l^2}{3Eh}$, $\xi_{opt}\approx0.3$
Col circulaire ($r>5e$) : $K\approx0.07\,Eb\,e^{2.5}r^{-0.5}$, course de table $\dfrac{3\pi\,\sigma_{adm}\,l}{4E}\sqrt{\dfrac re}$
**Pivots** ($\delta=p/L$) : $K=\dfrac{8EI}L(3\delta^2+3\delta+1)$, $\theta_{adm}=\dfrac{\sigma_{adm}L}{Eh(2+3\delta)}$, $PP'\approx\left\lvert\dfrac{(9\delta^2+9\delta+1)\theta^2L}{15\cos\alpha}\right\rvert$
Croisé $\delta=-0.5$ : $\dfrac{2EI}L$, $\dfrac{2\sigma_{adm}L}{Eh}$ ; non séparé $\delta=0$ : raideur ×4, course ÷4 ; $\delta=-0.127$ : $PP'=0$ ; RCC $\delta>0$

**Transmission** : $i=\dfrac{\omega_1}{\omega_2}$, $M_2=\eta iM_1$, $\eta=\prod\eta_k$, $M_{bâti}=M_1(i\eta\mp1)$ ($-$ : même sens)
$M_r=\dfrac M{i\eta}$, $J_r=\dfrac J{\eta i^2}$ ; masse : $m\dfrac{(v/\omega)^2}\eta$ ; vis : $v=\dfrac{\omega p}{2\pi}$, $M=\dfrac{Fp}{2\pi\eta}$
$\dot\omega=\dfrac{M_m-M_r}{J_m+J_r}$ ; $i_{opt}=\sqrt{J/J_m}$ ($\eta=1$)
**Plan incliné** ($\rho=\arctan\mu$) : $T=P\tan(\theta\pm\rho)$, $\eta_\uparrow=\dfrac{\tan\theta}{\tan(\theta+\rho)}$, $\eta_\downarrow=\dfrac{\tan(\theta-\rho)}{\tan\theta}$ ; irréversible si $\theta<\rho$ ($\eta_\uparrow<50\,\%$)

**Courroie** : $T_1=T_2e^{\mu\alpha}$ ($\alpha$ en rad, le plus petit), $C=FR$
$F=T_1-T_2=T_2(e^{\mu\alpha}-1)=T_1\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}}$ ; somme $T_0=T_1+T_2$ imposée : $F=T_0\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}+1}$
Contrainte : $\dfrac{T_1}{ab}+\dfrac{Ea}{2r}\le\sigma_{adm}$ ($a$ épaisseur). Poulie menée : brin tendu = celui qui la **tire**
**Embrayage à ressort** : serre $C=\dfrac{D^2-D_i^2}{DD_i^2}EI(e^{\mu\alpha}-1)$, $D_i$ **max** ; desserre (limiteur) $C=\dfrac{D^2-D_i^2}{DD_i^2}EI\dfrac{e^{\mu\alpha}-1}{e^{\mu\alpha}}$, $D_i$ **min** ; $\alpha=2\pi n$, $I=\dfrac{\pi d^4}{64}$ ou $\dfrac{bh^3}{12}$
Fil : $M=2\dfrac{D-D_i}{DD_i}EI$, $\sigma=\dfrac{Md}{2I}$ ; traction $\dfrac{2C}{D\cdot\text{section}}$

**Engrenages** : $i=\dfrac{z_2}{z_1}=\dfrac{d_2}{d_1}=\dfrac{O_2C}{O_1C}$ ; normale commune par le pôle fixe $C$
$d=mz$, $p=\pi m$, $d_b=d\cos\alpha$, $p_b=p\cos\alpha$, $h_a=m$, $h_f=1.25m$, $d_a=d+2m$, $d_f=d-2.5m$, $a=\frac{m(z_1+z_2)}2$
$\varepsilon_\alpha=\dfrac1{p_b}\left[\sqrt{r_{a1}^2-r_{b1}^2}+\sqrt{r_{a2}^2-r_{b2}^2}-a\sin\alpha\right]\ge1$ (**rayons**) ; crémaillère $z_{min}=\dfrac2{\sin^2\alpha}$
$z_{2,min}=\sqrt{z_1^2+\dfrac{4(1+z_1)}{\sin^2\alpha}}-z_1$ ; $z_{2,max}=\dfrac{\left(\frac{z_1}2\sin\alpha\right)^2-1}{1-\frac{z_1}2\sin^2\alpha}$
Entraxe plus grand : $i$ égal, $\alpha$ augmente, $\varepsilon_\alpha$ diminue
