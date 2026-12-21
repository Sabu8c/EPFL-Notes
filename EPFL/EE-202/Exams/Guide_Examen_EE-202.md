---
type: exam
area: EPFL
course: EE-202
status: active
date: 2026-12-15
updated: 2026-12-15
source: ["LaboTest_a balanc_2024.pdf", "TP1 2026_ElecI.pdf", "TP2 Enoncé_2025.pdf", "TP3 Enoncé_2026.pdf", "TP4 Enoncé_2026.pdf", "TP5 Enoncé (2025).pdf"]
tags: [guide-examen, tp-note, methodes]
---

# Guide — TP noté EE-202 (Électronique I)

> [!info] Scope
> Préparation au **TP noté sur place du 2026-12-16** : manipulations pratiques et calculs théoriques. Ce guide couvre la théorie ; la pratique sera ajoutée plus tard. Le périmètre vient du TP test blanc ([[Test_Blanc_2024_Corrige]]) et du message d'un camarade rapportant les propos du prof (**à confirmer**).

## Périmètre

| Évalué (probable) | Notes |
|---|---|
| Calculer $H(j\omega)$ et tracer **Bode** (amplitude + phase), dire **ce que fait le circuit** | [[02_Fonctions_de_Transfert_et_Bode]], [[04_Filtres_Actifs_et_Integrateur]] |
| **Amplification** (non-inverseur, inverseur, suiveur, sommateur, transimpédance) | [[03_AO_Montages_Lineaires]] |
| **Filtrage** (RC, intégrateur, passe-bas, passe-bande actifs) | [[04_Filtres_Actifs_et_Integrateur]] |
| **Comparateurs** (simple, Schmitt) | [[05_Comparateurs_et_Bascule_de_Schmitt]] |
| **Générateurs de signaux et oscillateurs** (astable, carré-triangle, Wien) | [[06_Generateurs_et_Oscillateurs]] |
| Mesures : RMS, dB, phase, $f_c$ | [[01_Instrumentation_et_Mesures]] |

| Probablement exclu | Note |
|---|---|
| Diodes (redressement, Zener, redresseur sans seuil, LED) | [[07_Annexe_Diodes_Non_Evaluee]] |
| Imperfections de l'AO comme sujet de calcul (offset, courants de polarisation) | elles servent seulement à expliquer les divergences |
| Convertisseurs analogique ↔ numérique | non traités |

## Format (d'après le test blanc)

- 2 exercices sur **le même schéma** : un montage en régime linéaire (filtre), puis le **même** montage modifié en régime non linéaire (astable).
- Chaque exercice comprend une partie **Théorie** ($H(j\omega)$, Bode annoté, identifier le montage, esquisser des signaux avec amplitudes et fréquences) et une partie **Pratique** (relever une courbe de réponse avec 5 points par décade, mesurer $f_c$ et la phase, expliquer les divergences).
- Le papier fourni est lin-log de 10 Hz à 1 MHz et de −40 à +12 dB : **vérifier que les gains calculés tombent dans cette plage**, ce qui sert de contrôle de cohérence.

## Méthodes par type de question

### A. « Établir $H(j\omega)$ »
1. Repérer la réaction : sur **−**, c'est linéaire (on pose $V_+=V_-$) ; sur **+**, c'est une bascule (voir C).
2. Découper en blocs : un réseau passif devant l'entrée + se multiplie simplement ; l'étage AO vaut $-Z_2/Z_1$ ou $1+Z_2/Z_1$.
3. Écrire $Z$ ($R\|C=\frac{R}{1+j\omega RC}$), puis mettre sous la forme $K\frac{\prod(1+j\omega/\omega_z)}{\prod(1+j\omega/\omega_p)}$.
4. Contrôler en BF (C ouvert) et en HF (C court-circuit) directement sur le schéma.

### B. « Tracer Bode et reporter $f_c$ et gains »
1. Classer les cassures, calculer $f=\frac1{2\pi\tau}$ en **Hz**.
2. Tracer les paliers en dB et les pentes de ±20 dB/déc par cassure.
3. Phase : valeur de départ (0° ou 180°), puis ±90° par cassure.
4. Annoter **expression + valeur** de chaque $f_c$ et de chaque gain de palier.

### C. Comparateur / Schmitt
1. Écrire $V_+$ et $V_-$ en fonction de l'entrée et de $V_s=\pm V_{sat}$.
2. Basculement : $V_+=V_-$, à écrire pour **chaque** état.
3. Tracer la caractéristique $V_s=f(V_e)$ avec le sens de parcours.

### D. « De quel montage s'agit-il ? » / générateur
- Réaction positive avec RC sur − ⇒ **astable** : $T=2RC\ln\frac{1+\beta}{1-\beta}$.
- Schmitt suivie d'un intégrateur en boucle ⇒ **générateur carré-triangle** : $f=\frac{R_2}{4R_1RC}$.
- Amplificateur et réseau sélectif en réaction positive ⇒ **oscillateur sinusoïdal** (Barkhausen $A\beta=1$).

### E. « Expliquer les divergences »
Tolérances R/C ; $V_{sat}<V_{CC}$ ; **slew rate** (fronts, triangle au lieu de sinus à fort signal) ; **GBW** (bande limitée) ; 50 Ω du générateur ; précision de lecture et charge de l'instrument ; bande passante du multimètre ; bruit (50 Hz).

## Valeurs à connaître

| AO | GBW | Slew rate | $V_{sat}$ sous ±15 V |
|---|---|---|---|
| LM741 | ~1 MHz | 0,5 V/µs | ≈ ±13–14 V |
| TL071 / TL072 | ~3 MHz | 13 V/µs | ≈ ±13,5 V |

$\frac1{2\pi}=0{,}159$ ; $\ln3=1{,}10$ ; $\log2=0{,}30$ ; $\log3=0{,}48$ ; $\log5=0{,}70$ ; −3 dB = ×0,707.

## Checklist le jour J

- [ ] Type de réaction identifié (− ou +) avant tout calcul
- [ ] $H$ sous forme normalisée, avec le signe du gain (inverseur ⇒ 180°)
- [ ] $f_c$ en Hz (et non en rad/s), valeurs numériques reportées sur le diagramme
- [ ] Gain HF d'un non-inverseur ≥ 0 dB
- [ ] Phase cohérente avec les pentes (−20 dB/déc ⇔ −90°)
- [ ] Bascule : les deux seuils calculés, avec le bon état de $V_s$
- [ ] Esquisses : amplitudes, période et références 0 V indiquées
- [ ] Générateur réglé en crête à crête, oscilloscope en couplage DC, masses communes

## Instructions pour un tuteur IA

- Interroger Sacha **en français**, une question à la fois, en partant du schéma : demander d'abord le **type de montage**, puis $H$, puis les cassures, puis l'allure de Bode.
- Varier les montages : remplacer $R$ par $R\|C$ ou $R+C$, inverser + et −, retirer une source pour obtenir un oscillateur.
- Exiger des valeurs numériques en Hz et en dB, et vérifier les ordres de grandeur avec le tableau ci-dessus.
- Pour chaque réponse fausse, renvoyer à la note correspondante et à son encadré `[!warning]`.
- Ne pas poser de questions sur les diodes, sauf si Sacha le demande explicitement.
