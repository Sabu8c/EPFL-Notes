---
type: summary
area: EPFL
course: EE-202
status: active
date: 2026-12-15
updated: 2026-12-15
source: ["TP1 2026_ElecI.pdf", "TP5 Enoncé (2025).pdf", "LaboTest_a balanc_2024.pdf"]
tags: [fonction-de-transfert, diagramme-de-bode, filtre-rc, regime-harmonique, poles-zeros]
tps: [1, 2, 3, 5]
---

# 02 — Fonctions de transfert et diagrammes de Bode

> [!info] Scope
> Méthode générale utilisée dans **tous** les TP et au test blanc : régime harmonique, impédances complexes, mise en forme normalisée, asymptotes en amplitude et en phase, puis application aux RC passe-bas et passe-haut du TP1. Les montages à AO sont traités dans [[03_AO_Montages_Lineaires]] et [[04_Filtres_Actifs_et_Integrateur]].

## Régime harmonique

- Signal $u(t)=\hat U\sin(\omega t+\varphi)$ ↔ phaseur $\underline U=\hat U e^{j\varphi}$, avec $\omega=2\pi f$.
- Impédances : $Z_R=R$, $Z_C=\dfrac1{j\omega C}$, $Z_L=j\omega L$.
- Fonction de transfert : $\underline H(j\omega)=\dfrac{\underline U_2}{\underline U_1}$. Si $u_1=\hat U_1\sin\omega t$, alors $u_2(t)=|H|\,\hat U_1\sin(\omega t+\arg H)$.
- Diviseur de tension : $\dfrac{U_2}{U_1}=\dfrac{Z_{bas}}{Z_{haut}+Z_{bas}}$.

## Méthode de tracé de Bode (à appliquer systématiquement)

1. **Écrire $H$** à partir du schéma (diviseurs, AO idéal).
2. **Mettre $H$ sous forme normalisée** :
$$H(j\omega)=K\,(j\omega\tau)^{n}\,\frac{\prod(1+j\omega/\omega_{z,i})}{\prod(1+j\omega/\omega_{p,k})}$$
   Le gain statique $K$ (signe compris) est donné par $\omega\to0$ ou par la bande passante.
3. **Fréquences de coupure** $f=\dfrac{\omega}{2\pi}=\dfrac1{2\pi\tau}$ : les classer dans l'ordre croissant.
4. **Asymptotes d'amplitude** : partir du niveau BF, puis **chaque pôle ajoute −20 dB/déc** et **chaque zéro +20 dB/déc** à partir de sa fréquence. Un facteur $j\omega\tau$ seul donne +20 dB/déc partout et passe par 0 dB à $\omega=1/\tau$.
5. **Phase** : le signe de $K$ donne 0° ou 180°, chaque $j\omega$ donne +90°, chaque pôle 0 → −90° et chaque zéro 0 → +90°. Asymptote en marche d'escalier, ou linéaire de $0{,}1f_c$ à $10f_c$ avec ±45° à $f_c$.
6. **Corrections** : réel = asymptote −3 dB à un pôle isolé (+3 dB à un zéro) ; ±45° exactement à $f_c$.
7. **Annoter** sur le diagramme : expressions et valeurs de chaque $f_c$, gains des paliers en dB, pentes.

| Terme                    | Module asymptotique         | Phase     |     |     |
| ------------------------ | --------------------------- | --------- | --- | --- |
| $K>0$                    | $20\log K$                  | 0°        |     |     |
| $K<0$                    | $20\log K$                  | ±180°     |     |     |
| $j\omega\tau$            | +20 dB/déc, 0 dB à $1/\tau$ | +90°      |     |     |
| $1/(j\omega\tau)$        | −20 dB/déc, 0 dB à $1/\tau$ | −90°      |     |     |
| $1+j\omega/\omega_z$     | 0 puis +20 dB/déc           | 0 → +90°  |     |     |
| $1/(1+j\omega/\omega_p)$ | 0 puis −20 dB/déc           | 0 → −90°  |     |     |
| 2nd ordre, pôles réels   | deux cassures de −20        | 0 → −180° |     |     |

> [!tip] Lecture rapide d'un circuit RC
> Aux limites, un **C est un circuit ouvert en BF** ($\omega\to0$) et un **court-circuit en HF** ($\omega\to\infty$). Évaluer $H$ dans ces deux cas donne immédiatement le type de filtre et les gains des paliers. C'est la première chose à faire avant tout calcul.

## RC passe-bas (TP1 §2)

R en série, C en sortie, $u_2=u_C$ :
$$H(j\omega)=\frac{1}{1+j\omega RC}\qquad |H|=\frac1{\sqrt{1+(f/f_c)^2}}\qquad \varphi=-\arctan\frac f{f_c}\qquad f_c=\frac1{2\pi RC}$$

## RC passe-haut (TP1 §3)

C en série, R en sortie, $u_2=u_R$ :
$$H(j\omega)=\frac{j\omega RC}{1+j\omega RC}\qquad |H|=\frac{f/f_c}{\sqrt{1+(f/f_c)^2}}\qquad \varphi=90°-\arctan\frac f{f_c}$$

> [!example] TP1 : $R=1$ kΩ, $C=100$ nF, $u_1=3\sin(2\pi\cdot1000\,t)$
> $f_c=\dfrac1{2\pi\cdot10^3\cdot10^{-7}}=$ **1,59 kHz**. À 1 kHz, $f/f_c=0{,}628$.
> - Passe-bas : $|H|=0{,}847$ (−1,44 dB), donc $\hat u_2=$ **2,54 V** ; $\varphi=$ **−32,1°**, soit un retard $\Delta t=89$ µs. On obtient $u_2(t)=2{,}54\sin(2\pi1000t-0{,}561)$ V.
> - Passe-haut : $|H|=0{,}532$, $\hat u_R=1{,}60$ V, $\varphi=+57{,}9°$ (avance).
>
> | $f$ | 100 Hz | 800 Hz | 1,5 kHz | 1,6 kHz | 10 kHz |
> |---|---|---|---|---|---|
> | PB $|H|$ / $\varphi$ | 0,998 / −3,6° | 0,893 / −26,7° | 0,728 / −43,3° | 0,705 / −45,2° | 0,157 / −81,0° |
> | PH $|H|$ / $\varphi$ | 0,063 / +86,4° | 0,449 / +63,3° | 0,686 / +46,7° | 0,709 / +44,8° | 0,988 / +9,0° |
>
> Remarque : les modules PB et PH sont **complémentaires en phasor**, $H_{PB}+H_{PH}=1$, et non en module.

## Passe-bande et combinaisons

- En cascade **sans interaction**, ce qui est le cas à travers un AO (sortie basse impédance), on a $H=H_1H_2$ : les dB **s'additionnent** et les phases aussi.
- En cascade passive (RC–RC), le 2e étage **charge** le 1er : il faut recalculer avec les impédances (cas du réseau de Wien, [[06_Generateurs_et_Oscillateurs]]).
- Passe-bande du 1er ordre : $H=K\dfrac{j\omega/\omega_1}{(1+j\omega/\omega_1)(1+j\omega/\omega_2)}$ avec $\omega_1\ll\omega_2$. Il a un palier $K$ entre $f_1$ et $f_2$, une pente de +20 en dessous et de −20 au-dessus.

## Pôles et zéros

- Pôles = racines du **dénominateur** en $s=j\omega$, zéros = racines du **numérateur**. Un pôle réel en $s=-1/\tau$ correspond à $f_c=1/(2\pi\tau)$.
- 2nd ordre $1+a s+b s^2$ : discriminant $a^2-4b>0$ ⇒ deux pôles réels, que l'on factorise en $(1+s\tau_1)(1+s\tau_2)$ avec $\tau_1\tau_2=b$ et $\tau_1+\tau_2=a$.

> [!warning] Pièges
> - Lire $f_c$ en **ω** au lieu de **f** : erreur d'un facteur $2\pi$.
> - Oublier le signe d'un inverseur, qui ajoute 180° à toute la courbe de phase.
> - Placer −3 dB par rapport à 0 dB au lieu du **gain de la bande passante** (ex. palier 11 dB ⇒ coupure à 8 dB).
> - Asymptotes de phase : 45° est exact à $f_c$ seulement pour un pôle **isolé**. Si deux cassures sont proches (moins d'une décade d'écart), la phase réelle n'atteint jamais l'asymptote.
> - Papier lin-log : une décade = même longueur. Placer 2, 3, 5 correctement ($\log2=0{,}30$, $\log3=0{,}48$, $\log5=0{,}70$).
