---
type: exercise
area: EPFL
course: EE-202
status: active
date: 2026-12-15
updated: 2026-12-15
source: ["TP1 2026_ElecI.pdf", "TP2 Enoncé_2025.pdf", "TP3 Enoncé_2026.pdf", "TP4 Enoncé_2026.pdf", "TP5 Enoncé (2025).pdf", "LaboTest_a balanc_2024.pdf"]
tags: [catalogue-exercices, tp-note]
---

# Catalogue des questions théoriques (TP1–TP5 + test blanc)

> [!info] Scope
> Toutes les questions **théoriques** des énoncés, regroupées par type, avec la réponse courte et le lien vers la solution détaillée. Un exemple résolu par type. Les questions de diodes sont regroupées à la fin (probablement non évaluées).

## Type 1 — Filtre passif RC : $H$, $f_c$, sortie à une fréquence donnée

| Question | Réponse | Détail |
|---|---|---|
| TP1 §2.1 : $\hat u_2$, $u_2(t)$ (R = 1 kΩ, C = 100 nF, 3 V, 1 kHz) | 2,54 V ; $-32{,}1°$ | [[02_Fonctions_de_Transfert_et_Bode]] |
| TP1 §2.2 : $H$ passe-bas, Bode, $f_c$ | $\frac1{1+j\omega RC}$, 1,59 kHz | idem |
| TP1 §3.1 : $H$ passe-haut | $\frac{j\omega RC}{1+j\omega RC}$ | idem |

> [!example] Exemple résolu — Phase du passe-haut à 800 Hz
> $f/f_c=800/1592=0{,}503$ ⇒ $\varphi=90°-\arctan(0{,}503)=90-26{,}7=$ **+63,3°**, et $|H|=0{,}503/\sqrt{1{,}253}=0{,}449$ (−7 dB).

## Type 2 — Dimensionner un amplificateur à AO

| Question | Réponse | Détail |
|---|---|---|
| TP2 §1.2 : gain 4,3 | $R_1=10$ k, $R_2=33$ k | [[03_AO_Montages_Lineaires]] |
| TP2 §1.4 : $R_2=0$, $R_1=\infty$ / + à la masse | suiveur / inverseur −3,3 | idem |
| TP2 §2.2 : sommateur −2,2 / −0,33 avec $R_2=33$ k | $R_{11}=15$ k, $R_{12}=100$ k | idem |
| TP3 : $R_2$ pour 15 V avec 15 µA | 1 MΩ | idem |
| TP3 PPG : $R_3$ pour $V_{CC}/2$ avec 8 µA ; $\Delta V_{pre}$ | 1 MΩ ; 40 mV | [[04_Filtres_Actifs_et_Integrateur]] |
| TP5 §5 : gain A | $1+R_2/R_1$ | [[06_Generateurs_et_Oscillateurs]] |

> [!example] Exemple résolu — Sommateur
> $v_s=-R_2(v_{e1}/R_{11}+v_{e2}/R_{12})$ ⇒ $R_{11}=33/2{,}2=15$ kΩ et $R_{12}=33/0{,}33=100$ kΩ. Les deux valeurs sont dans la plage [1 k ; 100 k] et sont normalisées (E12).

## Type 3 — Filtre actif : $H(j\omega)$ et Bode

| Question | Réponse | Détail |
|---|---|---|
| TP2 §3.2 : gain DC sans / avec $R_2$ | ∞ / $-R_2/R_1=-100$ | [[04_Filtres_Actifs_et_Integrateur]] |
| TP2 §3.3 : domaine d'intégration | $f\gg f_c=10{,}3$ Hz | idem |
| TP2 §3.4 : rôle de $R_2$ | limite le gain DC, évite la saturation | idem |
| TP2 §3.5 : réponse au carré, triangle, sinus | triangle ±1,61 V ; paraboles ±0,81 V ; cosinus 1,03 V | idem |
| TP2 §3.9 : $R_2=33$ k | DC 20 dB, $f_c=103$ Hz, 0 dB à 1,03 kHz | idem |
| TP3 : $C$ = 150 pF ou 4,7 µF sur la transimpédance | $f_c$ = 1,06 kHz ou 0,034 Hz | [[03_AO_Montages_Lineaires]] |
| TP3 PPG : $C_3$ pour 1 kHz ; $H=V_s/I_R$ | 150 pF ; 160 dBΩ, 1 Hz–1 kHz | [[04_Filtres_Actifs_et_Integrateur]] |
| Test blanc ex. 1 | 11 dB, 284 Hz, 1,01 kHz, 33,9 kHz | [[Test_Blanc_2024_Corrige]] |

> [!example] Exemple résolu — Intégrateur, $R_2=33$ kΩ
> $H=-\frac{10}{1+j\omega R_2C}$, $f_c=\frac1{2\pi\cdot33k\cdot47n}=103$ Hz. Le palier vaut 20 dB, puis −20 dB/déc, avec passage à 0 dB à $10\cdot103=1{,}03$ kHz (identique au cas sans $R_2$). Phase : 180° → 135° (à 103 Hz) → 90°.

## Type 4 — Comparateur / bascule de Schmitt

| Question | Réponse | Détail |
|---|---|---|
| TP4 §4.1 : seuils ($R_1=10$ k, $R_2=100$ k, $V_{ref}=3$ V, ±15 V) | $V_{T1}=4{,}8$ V, $V_{T2}=1{,}8$ V | [[05_Comparateurs_et_Bascule_de_Schmitt]] |
| TP4 §4.2 : choix de l'AO | slew rate, $V_{sat}$, entrée différentielle | idem |

> [!example] Exemple résolu — Seuils
> $V_+=\frac{R_2v_1+R_1V_s}{R_1+R_2}=V_{ref}$ ⇒ $v_1=1{,}1\cdot3-0{,}1V_s$. Avec $V_s=-15$ V : 4,8 V. Avec $V_s=+15$ V : 1,8 V.

## Type 5 — Générateur / oscillateur

| Question | Réponse | Détail |
|---|---|---|
| TP5 §1 : $\beta(j\omega)$, pôles, zéros | $\frac{j\omega RC}{1+3j\omega RC+(j\omega RC)^2}$ ; zéro en 0 ; pôles $-0{,}382/RC$ et $-2{,}618/RC$ | [[06_Generateurs_et_Oscillateurs]] |
| TP5 §2 : RC pour 1 kHz ; $|\beta(\omega_0)|$ | 159 µs ; 1/3 | idem |
| TP5 §3 : R pour ≤ 1 mA ; C | 15 kΩ ; 10 nF | idem |
| TP5 §6 : démarrage, équilibre | $R_2>2R_1$ ; $R_2=2R_1$ | idem |
| TP5 §7 : CTN ou CTP | CTN en $R_2$ | idem |
| Test blanc ex. 2 : montage, $V_{out}$, $V_C$ | astable, 18,3 kHz, ±15 V, ±4,23 V | [[Test_Blanc_2024_Corrige]] |

> [!example] Exemple résolu — Démarrage avec une CTN de 4,7 kΩ et $R_1=2{,}2$ kΩ
> $A=1+4{,}7/2{,}2=3{,}14>3$ ⇒ l'oscillation démarre. La CTN chauffe jusqu'à $R_2=4{,}4$ kΩ ($A=3$). Avec $R_1=2{,}5$ kΩ, on aurait $A=2{,}88<3$ et aucune oscillation.

## Type 6 — Mesure (théorie de l'instrument)

| Question | Réponse | Détail |
|---|---|---|
| TP1 : calibres pour 1 V, 1 kHz | ≥ 0,25 V/div ; 200 µs/div pour 2 périodes | [[01_Instrumentation_et_Mesures]] |
| TP1 : $U_{eff}$ d'un sinus de 1 V + 1 V DC | 0,707 V (AC) ; 1,22 V (AC+DC) | idem |
| TP1 : calibration du dB-mètre | Null sur $U_{in,eff}$ = 2,12 V | idem |

## Annexe — Diodes (probablement non évaluées)

| Question | Réponse | Détail |
|---|---|---|
| TP3 : R LED pour 90 mA ; puissance | 41 Ω → 39 Ω ; 0,33 W ⇒ 0,5 W | [[07_Annexe_Diodes_Non_Evaluee]] |
| TP4 §1 : C pour ondulation ≤ 15 % | ≥ 89 µF → 100 µF (13 %) | idem |
| TP4 §2 : R, C, puissances Zener | 120 Ω, 680 µF, 0,6 W, 0,85 W | idem |
| TP4 §3 : redresseur sans seuil | $v_2=\max(0,-v_e)$ | idem |
