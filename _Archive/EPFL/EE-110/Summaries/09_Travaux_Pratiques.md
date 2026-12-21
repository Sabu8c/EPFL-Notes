---
type: summary
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [EE110-EE207-2026_TP01_v2.10.0.pdf, EE110-EE207-2026_TP02_v2.10.0.pdf, EE110-EE207-2026_TP03_v2.10.0.pdf, EE110-EE207-2026_TP04_v2.10.0.pdf]
tags: [travaux-pratiques, logisim, de10-lite, decodeur-7-segments, additionneur, comparateur]
---

# 09 — Travaux pratiques TP01–TP04 (examinables)

> [!info] Scope
> Le contenu des 4 TP fait partie de la matière d'examen. Outils : **Logisim-evolution**, carte **DE10-Lite** (Intel/Terasic, version EPFL), Dip_switch en entrée, LEDs / 7 segments en sortie. Ce qui compte pour l'examen : la **théorie** derrière chaque TP, pas la manipulation du logiciel.

## TP01 — Combinatoire et algèbre de Boole
**Partie 1 : additionneur 2 bits en cascade** (Fig. 1.1) — deux additionneurs complets :
$$S_i = A_i\oplus B_i\oplus C_{i-1} \qquad C_i = A_iB_i + C_{i-1}(A_i\oplus B_i)$$
Tâches : expressions non simplifiées de $C_1, S_1$ puis $C_2, S_2$ ; tables de vérité ; **convertir en NAND uniquement** (double négation + De Morgan, cf. [[01_Algebre_de_Boole_et_Karnaugh]]) ; simuler ; identifier la fonction.

**Partie 2 : comparateur 2 bits cascadable** (type 74x85, Fig. 1.2) — entrées $A_1A_0$, $B_1B_0$ + entrées de cascade G (>), P (<), E (=) ; sorties ZG, ZP, ZE :
- Égalité bit à bit : $E_i = \overline{A_i\oplus B_i}$ (XNOR).
- $ZG = A_1\bar B_1 + E_1A_0\bar B_0 + E_1E_0G$ ; $ZP = \bar A_1B_1 + E_1\bar A_0B_0 + E_1E_0P$ ; $ZE = E_1E_0E$ *(reconstruit du schéma)*.
- Logique : on compare du **poids fort au poids faible** ; si tout est égal, on recopie le verdict de l'étage précédent. Pour le premier étage : (G,P,E) = (0,0,1). Deux modules en cascade = comparateur 4 bits (conception **hiérarchique**).

## TP02 — Décodeur 7 segments (hexadécimal)
- Entrées W X Y Z (**W = MSB**), sorties a–g (a haut, b haut-droite, c bas-droite, d bas, e bas-gauche, f haut-gauche, g milieu). Segment allumé = 1.
- TP02 : les 16 codes sont définis (0–9, A, b, C, d, E, F) → **pas de don't care**. Livre d'exercices ex.4 : seulement 0–9, 1010–1111 = **don't care** → expressions différentes.

| WXYZ | Aff. | a | b | c | d | e | f | g |
|---|---|---|---|---|---|---|---|---|
| 0000 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 0001 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 0010 | 2 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 0011 | 3 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 0100 | 4 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 0101 | 5 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 0110 | 6 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 0111 | 7 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 1000 | 8 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 1001 | 9 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |
| 1010 | A | 1 | 1 | 1 | 0 | 1 | 1 | 1 |
| 1011 | b | 0 | 0 | 1 | 1 | 1 | 1 | 1 |
| 1100 | C | 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| 1101 | d | 0 | 1 | 1 | 1 | 1 | 0 | 1 |
| 1110 | E | 1 | 0 | 0 | 1 | 1 | 1 | 1 |
| 1111 | F | 1 | 0 | 0 | 0 | 1 | 1 | 1 |

- Recommandation du TP : **maxterms** (grouper les 0) pour a, c, f, g ; **minterms** pour b, d, e.
- Réalisations imposées : **a en NOR seuls**, **b en NAND seuls**, **c en OR + XOR seuls** (inverser avec $A\oplus1=\bar A$), **e en forme conjonctive (POS)**.
- Logisim : *Combinational Analysis* (table/expression → circuit, choix « NAND only », « Product of Sums »).
- Versions minimales 0–9 avec don't care (livre ex.4) : $a=\overline{X\bar Y\bar Z + \bar W\bar X\bar YZ}$, $b=\overline{XY\bar Z + X\bar YZ}$, $c=\overline{\bar XY\bar Z}$, $e = Y\bar Z + \bar X\bar Z$, $f=\overline{YZ + \bar XY + \bar W\bar XZ}$, $g=\overline{XYZ + \bar W\bar X\bar Y}$.

## TP03 — Additionneur/soustracteur 4 bits + séquentiel
**Partie 1** : A, B sur 4 bits (non signés) → A+B (P3..P0) + **Overflow O** ; A−B (M3..M0) + **Underflow U**.
- Additionneur ripple-carry de 4 FA : $O = C_4$ (retenue sortante du MSB : A+B > 15).
- Soustracteur de 4 soustracteurs complets : $D = A\oplus B\oplus B_{in}$, $B_{out} = \bar AB + B_{in}\,\overline{A\oplus B}$ ; $U$ = emprunt sortant (A < B). Cf. [[07_Nombres_et_Arithmetique]].

**Partie 2 : feu à un seul bouton** — l'état change à **chaque pression ET chaque relâchement** ; séquence (L1 L2 L3) : 000 → 100 → 110 → 111 → 011 → 001 → 000 (6 états = **compteur de Johnson 3 bits**).
- À réaliser avec des **SR latches asynchrones** + portes (pas d'horloge). Logisim n'a qu'un SR **flip-flop** synchrone → construire le latch avec deux NOR/NAND rebouclées. Problèmes possibles : rebonds, glitches (cf. [[05_Comportement_Non_Ideal]]).

## TP04 — Machines d'états finis
**Partie 1 : compteur 3 chiffres en base 3** (000₃ → 222₃ → 000₃) affiché sur 7 segments.
- Codage d'un chiffre sur 2 bits : **0 → 11, 1 → 10, 2 → 00**, **01 = invalide (don't care / état fantôme)**.
- **Divide and conquer** ([[08_Conception_Hierarchique_et_Logique_Programmable]]) : un compteur-chiffre = FSM à 3 états 11 → 10 → 00 → 11 ; le chiffre supérieur avance (enable) quand le chiffre inférieur repasse de 2 à 0 ; trois compteurs identiques LSB / Middle / MSB chaînés (master-slave par enable).

> [!example] FSM d'un chiffre (code C1C0, entrée EN)
> Table : EN=0 → reste ; EN=1 : 11→10, 10→00, 00→11 ; 01 → don't care.
>
> | EN C1 C0 | 000 | 001 | 011 | 010 | 100 | 101 | 111 | 110 |
> |---|---|---|---|---|---|---|---|---|
> | D1 | 0 | – | 1 | 1 | 1 | – | 1 | 0 |
> | D0 | 0 | – | 1 | 0 | 1 | – | 0 | 0 |
>
> K-maps (avec les don't care) : $D_1 = C_0 + (EN\oplus C_1)$ ; $D_0 = \overline{EN}\,C_0 + EN\,\bar C_1$.
> Retenue vers le chiffre suivant (on est à « 2 » = 00 et on avance) : $carry = EN\,\bar C_1\bar C_0$, simplifiable en $EN\,\bar C_1$ grâce au don't care 01.

**Partie 2 : contrôle asynchrone** — un bouton bref (asynchrone) inverse le **sens de comptage** lorsque le compteur atteint **111₃** (… 102, 110, 111, 110, 102 …). Notions : mémoriser le sens dans une bascule, **synchroniser** l'entrée asynchrone, horloge ralentie pour voir le comptage.

## Projet (30 %, déjà rendu le 07.12.2026)
Réveil de voyage multifonction sur DE10-Lite (heure, alarme, réglage, affichage, buzzer passif), rapport A4 3 pages avec FSM générale et FSM spécifiques, fichiers Logisim, vidéo ≤ 3 min. Non examiné à l'écrit en tant que tel, mais la conception de FSM hiérarchiques l'est.

## Pièges
> [!warning]
> - SR **latch** (asynchrone, niveau) ≠ SR **flip-flop** (synchrone).
> - Bien distinguer overflow (addition non signée : retenue sortante) et underflow (soustraction : A < B).
> - Décodeur 7 segments : vérifier si la table a des don't care (0–9) ou pas (0–F).
