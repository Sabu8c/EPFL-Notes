---
type: summary
area: EPFL
course: EE-202
status: active
date: 2026-12-15
updated: 2026-12-15
source: ["TP1 2026_ElecI.pdf", "LaboTest_a balanc_2024.pdf"]
tags: [instrumentation, oscilloscope, valeur-efficace, decibel, mesure-de-phase]
tps: [1]
---

# 01 — Instrumentation et mesures (théorie utile)

> [!info] Scope
> TP1 partie 1 (oscilloscope HMO724/HMO2024, générateur HMF2525, multimètre HMC8012, alimentation HMP2030) réduit à ce qui sert à **calculer et justifier une mesure** : valeurs crête / efficace / moyenne, dB, calibres, couplage AC/DC, trigger, mesure de phase et de fréquence de coupure. La manipulation pure des menus est laissée de côté. Suite logique : [[02_Fonctions_de_Transfert_et_Bode]].

## Grandeurs d'un signal

| Grandeur | Définition | Sinus $\hat U\sin\omega t$ | Carré $\pm\hat U$ | Triangle $\pm\hat U$ |
|---|---|---|---|---|
| Crête (peak) | $\hat U$ | $\hat U$ | $\hat U$ | $\hat U$ |
| Crête à crête (pp) | $U_{pp}=U_{max}-U_{min}$ | $2\hat U$ | $2\hat U$ | $2\hat U$ |
| Moyenne (mean, DC) | $\frac1T\int_0^T u\,dt$ | 0 | 0 | 0 |
| Efficace (RMS) | $\sqrt{\frac1T\int_0^T u^2dt}$ | $\hat U/\sqrt2$ | $\hat U$ | $\hat U/\sqrt3$ |

- Signal avec offset $u=U_{DC}+\hat U\sin\omega t$ : $U_{eff,tot}=\sqrt{U_{DC}^2+\hat U^2/2}$. Exemple TP1 ($U_{DC}=1$ V, $\hat U=1$ V) : $U_{eff,tot}=\sqrt{1{,}5}=1{,}22$ V, $U_{eff,AC}=0{,}707$ V, $U_{DC}=1$ V.
- Le multimètre en **AC V** donne la valeur efficace de la **composante alternative seule** (sans le DC), et **DC V** donne la moyenne.

> [!warning] « Amplitude » du générateur = **crête à crête**
> HMF2525 : « Amplitude 2.000 V » ⇒ $\hat U=1$ V. Pour $\hat U_{in}=3$ V, il faut régler 6 V. Le générateur a une **résistance interne de 50 Ω** : la tension réellement appliquée chute si la charge est faible, donc **mesurer $u_1$ aux bornes du circuit**, pas se fier à l'affichage.

## Décibels

$$G_{dB}=20\log_{10}\frac{|U_2|}{|U_1|}$$

| Rapport | ×1000 | ×100 | ×10 | ×3,16 | ×2  | ×1,414 | ×1  | ×0,707 | ×0,5 | ×0,1 |
| ------- | ----- | ---- | --- | ----- | --- | ------ | --- | ------ | ---- | ---- |
| dB      | 60    | 40   | 20  | 10    | 6   | 3      | 0   | −3     | −6   | −20  |

- **dB-mètre du multimètre** : mesurer $U_{in,eff}$ (ex. $3/\sqrt2=2{,}12$ V), « 2nd Function » → dB → **Null** : cette valeur devient la référence 0 dB. Chaque lecture ultérieure donne alors directement $20\log(U_2/U_{in})$.
- −20 dB/décade ⇔ −6 dB/octave (×2 en fréquence).

## Oscilloscope : calibres

- Écran : $N_v=8$ divisions verticales, $N_h=10$ horizontales. Séquence des calibres : 1–2–5 (COARSE), FINE pour les valeurs intermédiaires.
- **Calibre de tension** ≥ $\dfrac{2\hat U}{N_v}$ (signal sur toute la hauteur). Pour $\hat U=1$ V : 0,25 V/div → 500 mV/div en COARSE (ou 250 mV/div en FINE).
- **Calibre de temps** = $\dfrac{n\,T}{N_h}$ pour $n$ périodes. Pour $f=1$ kHz et 2 périodes : 200 µs/div.
- Petit signal (10 mV crête) : le bruit devient visible, la précision verticale est limitée et le trigger devient instable. Utiliser un câble **coaxial** (blindé) plutôt que des fils volants pour réduire le bruit capté.

## Couplage et trigger

| Réglage | Effet |
|---|---|
| **DC** | affiche tout le signal (DC + AC). C'est le couplage par défaut, obligatoire pour lire un offset ou une saturation. |
| **AC** | un condensateur série (passe-haut, quelques Hz) **supprime la composante continue**. Utile pour zoomer sur une petite ondulation ou du bruit sur un grand DC (TP3 c). Déforme les signaux très basse fréquence. |
| **GND** | trace la référence 0 V. |
| Trigger source | doit être le signal à observer (ou un signal **synchrone**). Une source sans lien avec le signal donne une image qui défile. |
| Trigger level | doit être compris entre $u_{min}$ et $u_{max}$, sinon il n'y a pas de déclenchement (affichage instable en mode AUTO). |
| SINGLE + NORM | capture un transitoire unique (démarrage d'un oscillateur, cf. [[06_Generateurs_et_Oscillateurs]]). |
| XY | trace $CH2=f(CH1)$, soit une caractéristique de transfert (bascule de Schmitt, cf. [[05_Comparateurs_et_Bascule_de_Schmitt]]). |

## Mesure de phase et de fréquence de coupure

- Déphasage à partir du décalage temporel : $\varphi=-360°\cdot\dfrac{\Delta t}{T}$, où $\Delta t>0$ si la sortie est **en retard** sur l'entrée. Le résultat est négatif quand la sortie est en retard.
- Automeasure → Phase, Source = CH2 (sortie), Ref = CH1 (entrée) donne le déphasage de la sortie par rapport à l'entrée.
- **Mesurer $f_c$** : régler $f$ jusqu'à ce que le gain soit à **−3 dB du gain de la bande passante** ($|H|=0{,}707\,|H|_{max}$). Vérifier ensuite par la phase : elle vaut ±45° pour un 1er ordre, ou −45° de plus que la phase en bande passante. Prendre 3 à 5 points par décade sur papier lin-log et resserrer les points autour de $f_c$.

## Alimentations et masses

- HMP2030 = source **flottante** (bornes + et −, pas reliées à la terre ⊥), avec limite de courant réglable. Quand la limite est atteinte, la LED passe au rouge et la tension tombe à 0.
- Le générateur et l'oscilloscope ont leur masse reliée à la **terre** : **toutes les masses d'oscilloscope et de générateur doivent être au même nœud** (0 V du circuit). Si une source est empilée sur une autre (offset par l'alimentation flottante), seule la source flottante peut être placée « en haut ». Inverser l'ordre court-circuite une source par la terre.
- Le multimètre a une **bande passante limitée** (typiquement quelques dizaines de kHz pour garder ±10 %). Au-delà, utiliser l'oscilloscope.

> [!warning] Pièges
> - Confondre crête, crête à crête et efficace. Le multimètre affiche des valeurs **efficaces** et le générateur des valeurs **crête à crête**.
> - Mesurer un offset en couplage AC, ce qui le fait disparaître.
> - Oublier de recalibrer le 0 dB si l'amplitude d'entrée change.
> - Lire le gain en dB avec un rapport de puissances ($10\log$) au lieu d'un rapport de tensions ($20\log$).
