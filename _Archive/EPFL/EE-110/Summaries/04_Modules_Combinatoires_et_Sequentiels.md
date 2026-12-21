---
type: summary
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [ee110-ee207-2026_L05a_F1L_v1.0.pdf]
tags: [multiplexeur, decodeur, encodeur, additionneur, compteur, registre-a-decalage]
lectures: [L05a]
---

# 04 — Modules numériques fondamentaux

> [!info] Scope
> L05a (référence Wakerly) : MUX/DEMUX, XOR/parité, tri-state, décodeurs, encodeurs (priorité), additionneurs/soustracteurs, ALU, multiplieur, bascule T, registres, compteurs, registres à décalage, anneau, Johnson, LFSR. Liens : TP02 (décodeur 7 segments) et TP03 (additionneur/soustracteur) dans [[09_Travaux_Pratiques]] ; arithmétique dans [[07_Nombres_et_Arithmetique]].

## 1. Multiplexeur (MUX) et démultiplexeur
- **MUX 2:1** : $Z = \bar S A + S B$ (S=0 → A, S=1 → B). Circuit : inverseur sur S, 2 AND, 1 OR.
- MUX général : n entrées de b bits, **s = log₂ n** bits de sélection, éventuellement un **EN** (enable). Ex. 74x157 = 4 MUX 2:1, EN actif bas (EN_L=1 → sorties à 0).
- **Extension** : MUX 32:1 = 4 × MUX 8:1 (74x151) recevant les 3 bits faibles + **décodeur 2→4** sur les 2 bits forts qui valide un seul MUX ; sorties combinées par OR.
- **DEMUX** : 1 entrée de b bits → n sorties, **n = 2^s** ; toutes les sorties à 0 sauf la sélectionnée. MUX + DEMUX = partage d'un bus.

> [!tip] MUX = fonction universelle
> Un MUX $2^n:1$ dont les entrées de données sont les valeurs de la table de vérité réalise **n'importe quelle** fonction de n variables (variables sur les sélections). C'est exactement le principe de la **LUT** des FPGA ([[08_Conception_Hierarchique_et_Logique_Programmable]]).

## 2. XOR et parité
- $X\oplus Y = \bar XY + X\bar Y$ — pas une fonction de base, plus coûteuse.
- Cascade de XOR = **parité impaire** (1 si nombre impair de 1). En chaîne (daisy-chain, lent) ou en **arbre** (plus rapide : profondeur log₂ n).

## 3. Sortie tri-state (3 états)
- États : 0, 1 et **Hi-Z** (haute impédance : sortie comme déconnectée, ne force rien).
- EN=0 → Hi-Z ; EN=1 → OUT = A. 4 variantes : (non-)inverseur × EN actif haut/bas.
- Usage : **bus partagé**, un seul émetteur actif à la fois (sélectionné par un décodeur). Temps : $t_{pZL}, t_{pZH}$ (activation), $t_{pLZ}, t_{pHZ}$ (désactivation) ; prévoir un **temps mort (dead time)** où personne ne pilote, pour éviter les conflits.

## 4. Décodeurs
- Code d'entrée **plus court** que le code de sortie. **Binaire n → 2^n** : sortie **one-hot** (1-parmi-2^n).
- **2→4** avec EN : $Y_0=EN\,\bar I_1\bar I_0$, $Y_1=EN\,\bar I_1 I_0$, $Y_2=EN\,I_1\bar I_0$, $Y_3=EN\,I_1I_0$ (EN=0 → tout à 0).
- **74x138 (3→8)** : enables G1 (actif haut), G2A_L, G2B_L (actifs bas) ; sorties **actives bas** Y0_L…Y7_L.
- Cascade 5→32 : un décodeur 2→4 sur les bits forts active un des 4 décodeurs 3→8.
- **Décodeur 7 segments** (BCD → segments a–g) : TP02.

## 5. Encodeurs
- Code de sortie **plus court**. **Binaire 8→3** : $Y_0 = I_1+I_3+I_5+I_7$, $Y_1=I_2+I_3+I_6+I_7$, $Y_2=I_4+I_5+I_6+I_7$.
- **Problème** : plusieurs entrées actives → résultat faux (I2 et I4 → 010 OR 100 = **110** = « 6 »).
- **Encodeur à priorité** (8 entrées, I7 prioritaire) :
  - $H_7=I_7$, $H_6=I_6\bar I_7$, $H_5=I_5\bar I_6\bar I_7$, …, $H_0=I_0\bar I_1\cdots\bar I_7$ ($H_i$ = « i est la requête active la plus prioritaire »).
  - $A_2=H_4+H_5+H_6+H_7$, $A_1=H_2+H_3+H_6+H_7$, $A_0=H_1+H_3+H_5+H_7$.
  - $IDLE = \bar I_0\bar I_1\cdots\bar I_7$ (aucune requête).
  - 74x148 : entrées et sorties actives bas, EI_L/EO_L/GS_L.

## 6. Additionneurs et soustracteurs
| Bloc | Sorties |
|---|---|
| **Demi-additionneur (HA)** | $S = X\oplus Y$, $C_{out}=XY$ |
| **Additionneur complet (FA)** | $S = X\oplus Y\oplus C_{in}$, $C_{out}=XY + XC_{in} + YC_{in}$ |
| **Soustracteur complet** | $D = X\oplus Y\oplus B_{in}$, $B_{out}=\bar XY + \bar XB_{in} + YB_{in}$ |

- **Additionneur à propagation de retenue (ripple-carry)** n bits : $C_{out}$ de l'étage i → $C_{in}$ de l'étage i+1, $c_0=0$. Simple mais **lent** (la retenue traverse tous les étages : délai ∝ n).
- Soustracteur à partir d'additionneurs : inverser Y et la chaîne de retenue (= complément), voir l'additionneur/soustracteur en complément à 2 dans [[07_Nombres_et_Arithmetique]] : $B_i \oplus (+/-)$ et $C_{in,0} = (+/-)$.

## 7. ALU et multiplieur
- **ALU** (74x181, 4 bits) : M sélectionne logique (M=1) / arithmétique (M=0), S3–S0 l'opération ; sorties F, Cout, A=B. Symbole générique : Result, Zero, Overflow, CarryOut.
- **Multiplieur combinatoire** n×n → 2n bits : produits partiels $x_i y_j$ = **portes AND**, puis matrice d'additionneurs (HA/FA).

## 8. Bascule T, registres
- **T flip-flop** : change d'état à chaque front (si EN=1) ; réalisée par un DFF avec $\bar Q$ → D. ⇒ **diviseur de fréquence par 2**.
- **Registre** : ≥ 2 DFF avec **horloge commune** (+ clear, + output enable tri-state possible).

## 9. Compteurs
- Compteur = FSM qui parcourt cycliquement ses états ; **modulo m** = nombre d'états (aussi diviseur par m). Compteur binaire n bits : **$2^n$ états** 0…$2^n-1$.

| | Compteur **asynchrone (ripple)** | Compteur **synchrone** |
|---|---|---|
| Horloges | seule la 1re bascule reçoit CLK ; l'horloge de l'étage i = $\bar Q$ de l'étage i−1 | **toutes** les bascules sur CLK |
| Logique | aucune | $EN_0 = CNTEN$, $EN_1=CNTEN\cdot Q_0$, $EN_2=CNTEN\,Q_0Q_1$, … (AND en cascade) |
| + | peu de composants | rapide, toutes les sorties changent ensemble |
| − | **lent**, sorties valides seulement après propagation (états transitoires) | plus de portes |

## 10. Registres à décalage et compteurs dérivés
- **Registre à décalage** n bits : Q de chaque DFF → D du suivant, horloge commune ; un bit entré sur SERIN sort sur SEROUT après **n** fronts (FIFO). Variantes série/parallèle en entrée/sortie ; chargement parallèle par un **MUX** devant chaque D (signal LOAD/SHIFT).
- **Compteur en anneau (ring)** : sortie du dernier étage → entrée du premier ; un seul **1** circule ; **n états** (one-hot). Ex. 0001 → 0010 → 0100 → 1000.
- **Compteur de Johnson** : **complément** de la sortie du dernier étage → entrée ; **2n états** : 0000, 0001, 0011, 0111, 1111, 1110, 1100, 1000.
- Robustesse : tels quels, ils restent bloqués dans un état non prévu (ex. 0000 pour l'anneau) → ajouter de la logique **auto-correctrice**.
- **LFSR** (Linear Feedback Shift Register) : rétroaction par **XOR** de certaines sorties ; au plus **$2^n-1$** états (l'état tout-0 est bloquant) ; séquence **pseudo-aléatoire**. Ex. n=3 : $X_3 = X_1\oplus X_0$ ; n=4 : $X_4=X_1\oplus X_0$.

> [!example] Compter les états
> 4 bascules : binaire 16, anneau 4, Johnson 8, LFSR max 15.

## Pièges fréquents
> [!warning]
> - log₂ n bits de sélection pour n entrées (8:1 → 3 bits).
> - Encodeur simple avec plusieurs entrées actives = résultat faux → encodeur à priorité.
> - Bien lire actif haut / actif bas (suffixe `_L`, bulle).
> - Compteur ripple : glitches transitoires sur les sorties pendant la propagation.
