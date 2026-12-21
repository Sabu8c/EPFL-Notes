---
type: exam
area: EPFL
course: EE-202
status: active
date: 2026-12-15
updated: 2026-12-15
source: ["LaboTest_a balanc_2024.pdf"]
tags: [test-blanc, filtre-actif, diagramme-de-bode, multivibrateur-astable]
---

# Test blanc (Labo-Test, Électronique I) — corrigé de la théorie

> [!info] Scope
> Énoncé « Exam and Labo-Test (Blanc) », daté Nov 2020 dans le pied de page et 2024 dans le nom du fichier. Deux montages avec le **même** AO et les mêmes composants, qui fonctionne d'abord en filtre (ex. 1), puis en astable (ex. 2). Chaque exercice a une partie **Théorie** et une partie **Pratique**. Méthodes : [[04_Filtres_Actifs_et_Integrateur]] et [[06_Generateurs_et_Oscillateurs]].

Données : $V_{cc}=\pm15$ V, $R_1=22$ kΩ, $R_2=56$ kΩ, $R_3=4{,}7$ kΩ, $C_a=1$ nF, $C_b=10$ nF, TL071.

## Ex. 1 — Montage à AO n° 1 (filtre)

**Schéma** : $V_{in}$ → $R_3$ → nœud A, avec $C_a$ de A vers 0 V ; A sur l'entrée **+**. La sortie revient sur **−** par $R_2\|C_b$, et $R_1$ va de − vers 0 V. On a donc un **passe-bas RC passif suivi d'un non-inverseur à $Z_2=R_2\|C_b$**.

### 1. Fonction de transfert

L'entrée + ne prélève aucun courant, donc $V_+=\dfrac{V_{in}}{1+j\omega R_3C_a}$. Non-inverseur : $\dfrac{V_{out}}{V_+}=1+\dfrac{Z_2}{R_1}$ avec $Z_2=\dfrac{R_2}{1+j\omega R_2C_b}$.
$$\underline H(j\omega)=\frac{1}{1+j\omega R_3C_a}\cdot\Big(1+\frac{R_2}{R_1}\Big)\cdot\frac{1+j\omega\,(R_1\|R_2)\,C_b}{1+j\omega R_2C_b}$$
Démonstration du facteur central : $1+\frac{R_2}{R_1(1+j\omega R_2C_b)}=\frac{R_1+R_2+j\omega R_1R_2C_b}{R_1(1+j\omega R_2C_b)}$, puis on factorise $(R_1+R_2)$.

### 2–3. Cassures et gains

| Élément | Expression | Valeur |
|---|---|---|
| Gain BF $G_0$ | $1+R_2/R_1$ | 3,545 = **11,0 dB** |
| Pôle $f_{p1}$ | $\frac1{2\pi R_2C_b}$ | **284 Hz** |
| Zéro $f_z$ | $\frac1{2\pi(R_1\|R_2)C_b}$, $R_1\|R_2=15{,}8$ kΩ | **1,01 kHz** |
| Palier intermédiaire | gain HF du non-inverseur = 1 | **0 dB** (de 1 kHz à 34 kHz) |
| Pôle $f_{p2}$ | $\frac1{2\pi R_3C_a}$ | **33,9 kHz** |

**Asymptotes d'amplitude** : 11 dB jusqu'à 284 Hz ; −20 dB/déc jusqu'à 1,01 kHz (on descend bien de $20\log(1008/284)=11$ dB jusqu'à 0 dB, ce qui sert de contrôle de cohérence) ; 0 dB jusqu'à 33,9 kHz ; puis −20 dB/déc (−25 dB à 600 kHz).

**Phase** : 0° en BF ; creux vers **−35°** à $\sqrt{f_{p1}f_z}\approx535$ Hz ; remontée vers ≈ −20° autour de 3 à 10 kHz ; −46° à 33,9 kHz ; puis vers **−90°** en HF.

| $f$ | 10 Hz | 100 Hz | 284 Hz | 535 Hz | 1 kHz | 3 kHz | 10 kHz | 33,9 kHz | 100 kHz | 600 kHz |
|---|---|---|---|---|---|---|---|---|---|---|
| $|H|$ dB (exact) | 11,0 | 10,5 | 8,3 | 5,5 | 2,7 | 0,4 | −0,3 | −3,0 | −9,9 | −25,0 |
| $\varphi$ | −1,5° | −14° | −30° | −35° | −31° | −18° | −21° | −46° | −72° | −87° |

> [!tip] Ce que fait le circuit
> C'est un **passe-bas à deux étages** : une première atténuation douce de 11 dB vers 0 dB (≈ 300 Hz–1 kHz), puis une coupure franche à 34 kHz. Autrement dit, un amplificateur de gain 3,5 pour les basses fréquences et un suiveur pour les fréquences moyennes, avec un filtrage anti-HF.

### Pratique (rappels de méthode)

- 10 Hz–600 kHz, $\hat U_{in}=1$ V, 5 points par décade (×1,6 environ : 10, 16, 25, 40, 63…). Resserrer les points autour de 284 Hz, 1 kHz et 34 kHz.
- **Mesurer $f_c$** : chercher le gain du palier −3 dB. Pour $f_{p1}$, on cherche ≈ 8 dB (11 − 3) ; pour $f_{p2}$, on cherche −3 dB (car le palier vaut 0 dB). Lire la phase associée : environ −30° et −46° d'après le tableau, et non ±45° pur, car les cassures interagissent.
- Divergences possibles : tolérances (5 % sur R, 10 % sur C) ; impédance de sortie du générateur (50 Ω) négligeable devant $R_3$ ; à 600 kHz, le TL071 (GBW ≈ 3 MHz) est en gain 1, donc son pôle propre est vers 3 MHz et son effet reste faible. Le slew rate n'intervient pas : à 600 kHz, la sortie ne fait que ≈ 0,06 V.

## Ex. 2 — Montage à AO n° 2 (astable)

**Transformation** : la source est retirée, la sortie est reliée à l'entrée via $R_3$, les entrées + et − sont inversées, et $C_a$ est remplacé par $C_b=10$ nF. Le nœud $V_C$ ($R_3$–$C_b$) va sur **−**, et le diviseur $R_2$/$R_1$ va sur **+**, ce qui fait une **réaction positive**.

### 1. Type de montage

**Multivibrateur astable**, ou oscillateur de relaxation : bascule de Schmitt inverseuse avec un réseau RC qui charge et décharge $C_b$.

### 2. Formes d'onde théoriques

- $\beta=\dfrac{R_1}{R_1+R_2}=\dfrac{22}{78}=0{,}282$. Seuils : $\pm\beta V_{sat}=$ **±4,23 V** (±3,8 V si $V_{sat}=13{,}5$ V).
- $T=2R_3C_b\ln\dfrac{1+\beta}{1-\beta}=2\cdot47\,\mu s\cdot\ln(1{,}786)=$ **54,5 µs**, soit **f ≈ 18,3 kHz**, indépendant de $V_{sat}$.
- $V_{out}$ : carré **±15 V** (±13,5 V en pratique) de période 54,5 µs et de rapport cyclique 50 %.
- $V_C$ : arcs d'exponentielles **entre −4,23 et +4,23 V**, presque triangulaires, à la même fréquence. Chaque basculement de $V_{out}$ coïncide avec un sommet de $V_C$.
- À l'esquisse : dessiner les deux signaux sur le même axe temporel, $V_C$ concave quand il monte (il ralentit à l'approche de $+V_{sat}$), et noter les valeurs de $T$, de $\pm V_{sat}$ et de $\pm\beta V_{sat}$.

### Divergences attendues

- $V_{sat}<15$ V, ce qui réduit les amplitudes de $V_{out}$ et de $V_C$ dans le même rapport mais ne change pas $f$.
- **Slew rate** (13 V/µs) : un front de ±13,5 V dure ≈ 2 µs, soit ~8 % de $T/2$. On observe des fronts trapézoïdaux et une **fréquence mesurée un peu plus basse** (≈ 17 kHz).
- Tolérances de $R_3$ et $C_b$ (±10 % ⇒ $f$ ± 10 %).
- Saturation asymétrique, d'où un rapport cyclique ≠ 50 %.
