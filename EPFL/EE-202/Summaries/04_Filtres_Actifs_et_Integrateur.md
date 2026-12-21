---
type: summary
area: EPFL
course: EE-202
status: active
date: 2026-12-15
updated: 2026-12-15
source: ["TP2 Enoncé_2025.pdf", "TP3 Enoncé_2026.pdf", "LaboTest_a balanc_2024.pdf"]
tags: [filtre-actif, integrateur, passe-bande, diagramme-de-bode, amplificateur-operationnel]
tps: [2, 3]
---

# 04 — Filtres actifs et intégrateur

> [!info] Scope
> TP2 §3 (intégrateur pur et intégrateur avec $R_2$, réponse aux carré, triangle et sinus, Bode), TP3 §2 (chaîne PPG : transimpédance passe-bas + passe-bande inverseur, $H=V_s/I_R$) et **test blanc ex. 1** (non-inverseur avec $Z_2=R_2\|C_b$ et RC d'entrée, voir [[Test_Blanc_2024_Corrige]]). Prérequis : [[02_Fonctions_de_Transfert_et_Bode]] et [[03_AO_Montages_Lineaires]].

## Règle d'or

Avec des impédances : **inverseur** $H=-Z_2/Z_1$, **non-inverseur** $H=1+Z_2/Z_1$. Un réseau RC passif **devant** l'entrée + se multiplie simplement, car l'entrée + ne prélève pas de courant. Ensuite on met sous forme normalisée et on trace les asymptotes.

| $Z_2$ (contre-réaction) | $Z_1$ (entrée) | Inverseur $-Z_2/Z_1$ | Type |
|---|---|---|---|
| $R_2\|C$ | $R_1$ | $-\frac{R_2}{R_1}\frac1{1+j\omega R_2C}$ | passe-bas, palier $R_2/R_1$, $f_c=\frac1{2\pi R_2C}$ |
| $R_2$ | $R_1+\frac1{j\omega C_1}$ | $-\frac{R_2}{R_1}\frac{j\omega R_1C_1}{1+j\omega R_1C_1}$ | passe-haut, $f_c=\frac1{2\pi R_1C_1}$ |
| $R_2\|C_2$ | $R_1+\frac1{j\omega C_1}$ | $-\frac{j\omega R_2C_1}{(1+j\omega R_1C_1)(1+j\omega R_2C_2)}$ | **passe-bande**, palier $-R_2/R_1$ |
| $C$ | $R_1$ | $-\frac1{j\omega R_1C}$ | **intégrateur pur** |

Non-inverseur avec $Z_2=R_2\|C$, $Z_1=R_1$ :
$$H=1+\frac{R_2}{R_1(1+j\omega R_2C)}=\Big(1+\frac{R_2}{R_1}\Big)\frac{1+j\omega (R_1\|R_2)C}{1+j\omega R_2C}$$
Le gain passe de $1+R_2/R_1$ en BF à **1** en HF : il ne descend **jamais sous 0 dB**. Le pôle est en $\frac1{2\pi R_2C}$ et le zéro en $\frac1{2\pi(R_1\|R_2)C}$.

## Intégrateur (TP2 §3) — $R_1=3{,}3$ kΩ, $C=47$ nF, $R_2=330$ kΩ

**Intégrateur pur** (sans $R_2$) : $v_s(t)=-\dfrac1{R_1C}\displaystyle\int v_e\,dt+v_s(0)$ et $H=-\dfrac1{j\omega R_1C}$.
- Module : −20 dB/déc sur toute la plage, 0 dB à $f_1=\frac1{2\pi R_1C}=$ **1,03 kHz**. Phase : **+90°** constante ($v_s$ en avance de 90° sur $v_e$, car $-1/j=+j$).
- **Gain DC infini** : le moindre offset d'entrée (mV) ou courant de polarisation est intégré, et la sortie **dérive jusqu'à la saturation**. En pratique, le montage ne fonctionne pas sans $R_2$.

**Avec $R_2$ en parallèle sur $C$** (intégrateur pratique = passe-bas inverseur) :
$$H=-\frac{R_2}{R_1}\,\frac1{1+j\omega R_2C}$$
- Gain DC = $-R_2/R_1=$ **−100 (40 dB)**. Un offset de 5 mV donne 0,5 V en sortie, sans saturation.
- $f_c=\dfrac1{2\pi R_2C}=$ **10,3 Hz**. Pour $f\gg f_c$ (en pratique $f>10f_c\approx100$ Hz), $H\approx-\dfrac1{j\omega R_1C}$ : **le montage intègre**. En dessous, c'est un simple amplificateur inverseur.
- Asymptotes : 40 dB jusqu'à 10,3 Hz, puis −20 dB/déc, qui croise 0 dB à 1,03 kHz. Phase : 180° en BF, 135° à $f_c$ et 90° en HF.
- **Rôle de $R_2$** : limiter le gain DC, donc stabiliser le point de fonctionnement continu et empêcher la saturation. Le prix à payer est que l'intégration n'est valable qu'au-dessus de $f_c$.

| $f$ | 10 Hz | 100 Hz | 1 kHz |
|---|---|---|---|
| $R_2=330$ kΩ : gain / phase | 37,1 dB / 135,7° | 20,2 dB / 95,9° | 0,2 dB / 90,6° |
| $R_2=33$ kΩ ($f_c=103$ Hz, DC 20 dB) | 20,0 dB / 174,4° | 17,1 dB / 135,7° | 0,2 dB / 95,9° |

(Phase de $v_s$ par rapport à $v_e$. Une phase de +180° équivaut à −180°.)

> [!example] TP2 §3.5 — Réponse à 1 kHz ($f\approx f_1$, donc $|H|\approx1$), $\pm1$ V, $T=1$ ms
> $R_1C=155$ µs ⇒ pente $=\dfrac{\hat V_e}{R_1C}=6450$ V/s.
> - **Carré ±1 V** → **triangle** inversé : sur une demi-période, $\Delta v_s=6450\cdot0{,}5\,\text{ms}=3{,}22$ V crête à crête, soit **±1,61 V** ; la sortie descend quand $v_e=+1$ V.
> - **Triangle ±1 V** → arcs de **paraboles** (allure quasi sinusoïdale) : $\Delta v_s=\frac{\text{aire d'une demi-période}}{R_1C}=\frac{\frac12\cdot0{,}5\,\text{ms}\cdot1\,\text{V}}{155\,\mu s}=1{,}61$ V crête à crête, soit **±0,81 V**. Les extremums de $v_s$ tombent aux passages par zéro de $v_e$.
> - **Sinus 1 V** → **cosinus** : $v_s=\frac{1}{\omega R_1C}\cos\omega t=$ **1,03 cos ωt** V (avance de 90°).
> - **Composante continue de sortie** : idéalement 0, mais en pratique $-\frac{R_2}{R_1}V_{off}$. Il faut donc régler l'offset du générateur à 0.
> - En augmentant $f$, l'amplitude diminue en $1/f$ ; en descendant sous ~100 Hz, l'amplitude plafonne à $R_2/R_1$ et la phase tend vers 180° (perte de l'intégration).

## Chaîne PPG (TP3 §2) — $H=V_s/I_R$

Étage 1 (TL072A) : transimpédance $R_3\|C_3$. Étage 2 (TL072B) : passe-bande inverseur $C_1$–$R_1$ en entrée, $R_2\|C_2$ en contre-réaction.

**Dimensionnement**
- Repos $I_{R0}=8$ µA et $V_{pre}=V_{CC}/2=7{,}5$ V ⇒ $R_3=7{,}5/8\,\mu=937{,}5$ kΩ → **1 MΩ**.
- Battement $\Delta I_R=40$ nA ⇒ $\Delta V_{pre}=R_3\Delta I_R=$ **40 mV** (37,5 mV avec 937,5 kΩ).
- $f_c=1$ kHz ⇒ $C_3=\dfrac1{2\pi R_3f_c}=159$ pF → **150 pF** ($f_c=1{,}06$ kHz).

**Fonction de transfert complète**
$$\underline H(j\omega)=\frac{V_s}{I_R}=\underbrace{\frac{R_3}{1+j\omega R_3C_3}}_{V_{pre}/I_R}\cdot\underbrace{\left(-\frac{j\omega R_2C_1}{(1+j\omega R_1C_1)(1+j\omega R_2C_2)}\right)}_{V_s/V_{pre}}$$

| Grandeur | Expression | Valeur ($R_1=33$ kΩ, $C_1=4{,}7$ µF, $R_2=3{,}3$ MΩ, $C_2=47$ pF) |
|---|---|---|
| Gain en bande passante | $-R_3\frac{R_2}{R_1}$ | $-10^8$ Ω = **160 dBΩ** (étage 2 : −100 = 40 dB) |
| $f_L$ (zéro en 0 + pôle) | $\frac1{2\pi R_1C_1}$ | **1,03 Hz** |
| $f_{H}$ étage 2 | $\frac1{2\pi R_2C_2}$ | **1,03 kHz** |
| $f$ transimpédance | $\frac1{2\pi R_3C_3}$ | **1,06 kHz** |

- Asymptotes : +20 dB/déc jusqu'à 1 Hz, palier à 160 dBΩ de 1 Hz à environ 1 kHz, puis **−40 dB/déc** (deux pôles quasi confondus).
- Phase : $-1\cdot j\omega$ ⇒ 270° ≡ **−90°** en BF ; **180°** dans la bande ; **0°** en HF (−90° par pôle).
- $C_1$ **bloque le DC** de 7,5 V de $V_{pre}$, ce qui évite la saturation de l'étage 2 (sinon la sortie vaudrait $-100\cdot7{,}5$ V). Le pouls (~1–2 Hz) donne $\Delta V_s\approx100\cdot40$ mV = **4 V**. Il est proche de $f_L$, donc légèrement atténué.
- $C_2$ et $C_3$ coupent le bruit HF au-dessus de 1 kHz. Le 50 Hz, lui, reste dans la bande.

> [!warning] Pièges
> - Un non-inverseur avec $C$ en contre-réaction a un gain HF égal à **1 (0 dB)**, pas 0. Ne pas faire descendre l'asymptote sous 0 dB tant qu'aucun autre pôle n'intervient.
> - Une fonction de transfert courant→tension a des **Ω (dBΩ)** comme unité : préciser $20\log(|H|/1\,\Omega)$.
> - Intégrateur : la phase de $-1/(j\omega RC)$ vaut **+90°** (et non −90°) à cause de l'inversion.
> - Réponse de l'intégrateur à un carré : triangle **inversé** et d'amplitude crête-à-crête $\hat V_eT/(2RC)$.
> - Vérifier qu'aucun étage ne sature avec le gain DC (offset × gain).
