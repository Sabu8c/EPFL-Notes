---
type: exam
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [EE110-EE207-2026_MWEEXA_v2.8.pdf, EE110-EE207-2026_MWEEXAS_v2.8.pdf]
tags: [examen-blanc, karnaugh, fsm, complement-a-deux, qcm]
---

# Examen type corrigé (Test théorique HS16, distribué en 2026)

> [!info] Scope
> Seul examen passé fourni (Kluter, 16.12.2016, repris par A. Schmid v2.8). « Ne constitue pas un exemple rigoureux du contrôle écrit 2026 », mais c'est le meilleur modèle de **format** et de **niveau**. **12 points** : Pb1 = 3, Pb2 = 3, Pb3 = 2, Pb4 = 4. Énoncés EN + FR. Méthode à refaire à la main, chronométrée (1 h 40). Guide général : [[Guide_Examen_EE-110]].

> [!warning] Sous-questions supprimées « not for IC »
> Pb2(d), Pb3(a) (inverseur à transistor bipolaire) et un item de Pb3(b) ont été barrés pour la section IC. Cela ne garantit **pas** que la technologie ([[02_Technologie_TTL_CMOS]]) soit hors examen pour SMT en 2026 : elle figure dans la matière (L03).

## Problème 1 — Fonctions logiques (3 pts)
**Énoncé.** Jeu avec 4 pièces A, B, C, D (pile/face). Le jeu est **gagné** si 3 ou 4 pièces sont égales. « Gagné » est représenté par les **maxterms** de Y (gagné ⇔ Y = 0).
(a) Table de vérité (D = MSB) ; (b) K-map ; (c) forme minimale en **minterms** ; (d) schéma **ANSI**.

**Solution.**
(a) Y = 1 ⇔ **exactement deux** pièces à 1 (perdu) ; 0, 1, 3 ou 4 bits à 1 ⇒ gagné ⇒ Y = 0.

| DCBA | Y | DCBA | Y |
|---|---|---|---|
| 0000 | 0 | 1000 | 0 |
| 0001 | 0 | 1001 | 1 |
| 0010 | 0 | 1010 | 1 |
| 0011 | 1 | 1011 | 0 |
| 0100 | 0 | 1100 | 1 |
| 0101 | 1 | 1101 | 0 |
| 0110 | 1 | 1110 | 0 |
| 0111 | 0 | 1111 | 0 |

(b) Six 1 **isolés** (aucun voisin à 1 : deux mots de poids 2 diffèrent toujours d'au moins 2 bits) ⇒ aucun regroupement.
(c) $Y = AB\bar C\bar D + A\bar BC\bar D + \bar ABC\bar D + A\bar B\bar CD + \bar AB\bar CD + \bar A\bar BCD$
(d) 4 inverseurs, 6 AND à 4 entrées, 1 OR à 6 entrées (formes ANSI).

> [!tip] Leçon
> Lire attentivement « représenté par les maxterms » : ça inverse la convention. Une fonction sans adjacence ne se simplifie pas — dire pourquoi.

## Problème 2 — Algèbre de Boole (3 pts)
**Énoncé.** $Q = A\bar C + CDQ + BC\bar D$.
(a) Combinatoire ou séquentielle ? (b) Les **trois autres** formes (NAND-NAND, OR-NAND, NOR-OR) avec schémas **IEC**. (c) Montrer algébriquement que $AB\oplus C \neq A\bar BC + AB\bar C$.

**Solution.**
(a) **Séquentielle** : Q apparaît dans sa propre expression (rétroaction ⇒ mémoire, latch).
(b) Par double négation + De Morgan :
1. **NAND-NAND** : $Q = \overline{\overline{A\bar C}\cdot\overline{CDQ}\cdot\overline{BC\bar D}}$ — 3 NAND (2, 3, 3 entrées) → NAND à 3 entrées.
2. **OR-NAND** : $Q = \overline{(\bar A + C)(\bar C+\bar D+\bar Q)(\bar B+\bar C+D)}$ — 3 OR à entrées complémentées → NAND.
3. **NOR-OR** : $Q = \overline{\bar A + C} + \overline{\bar C+\bar D+\bar Q} + \overline{\bar B+\bar C+D}$ — 3 NOR → OR.
Vérif : $\overline{\bar A + C} = A\bar C$ etc.
(c) Priorité : $AB\oplus C = (AB)\oplus C = AB\bar C + \overline{AB}\,C = AB\bar C + (\bar A+\bar B)C$. Le membre de droite n'a pas le terme $\bar AC$ : contre-exemple A=0, B=0, C=1 → gauche 1, droite 0 ⇒ différents.

## Problème 3 — QCM (0 à 2 pts)
Barème : bonne case cochée **+0.2**, mauvaise **−0.3**, non cochée 0 ⇒ **ne cocher que si sûr**.

**(b) Interprétation de U = 110001.110₂** (6 bits entiers, 3 fractionnaires)

| Proposition | Réponse | Pourquoi |
|---|---|---|
| Binaire : U+U produit un overflow | **Vrai** | 49.75 × 2 = 99.5 > 63.875 ; retenue sortante |
| C2 : U+U produit un underflow | **Faux** | U = −14.25, U+U = −28.5 ∈ [−32, 31.875] et 0.5 est représentable |
| C2 : U = −14.25 | **Vrai** | inverser + 1 LSB : 001110.010 = 14.25 |
| Le LSB de U est 0 | **Vrai** | |
| U est en virgule flottante | **Faux** | le point = virgule **fixe** |
| Sans précision, U vaut 49.75 | **Indécidable** | il faut connaître/supposer un format |

**(c) FSM**

| Proposition | Réponse |
|---|---|
| k états codés sur n bits ⇒ exactement $2^n - k$ états fantômes | **Vrai** |
| Complet ⇔ la table de transition a $2^{n+m}$ lignes | **Faux** (complet = OR des conditions sortantes de chaque état = 1) |
| Consistant ⇔ au plus une transition active par état pour toute entrée | **Vrai** |
| Mealy n'a pas de logique de sortie | **Faux** (c'est Medvedev ; Mealy : sorties = f(état, entrées)) |

## Problème 4 — FSM de Medvedev (4 pts)
**Énoncé.** 8 états (code Q2Q1Q0 = sortie), entrée D. Depuis l'état $q$ : D=0 → $(2q) \bmod 8$, D=1 → $(2q+1) \bmod 8$ (000 boucle sur $\bar D$, 111 boucle sur D).
(a) Ajouter un reset **asynchrone** vers 000. (b) Structure générique de Medvedev. (c) Table de transition (N = état suivant). (d) K-maps minimales. (e) Schéma IEC avec D, Q, N. (f) Chronogramme.

**Solution.**
(a) Flèche « POR-RESET » venant de nulle part vers 000 (indépendante de l'horloge et de D).
(b) Bloc **LT** (logique de transition) : entrées (k bits) + Q rebouclé → **N** (n bits) → registre de n **DFF** (horloge commune, SET/CLR asynchrones reliés au power-on-reset) → **Q** = état = sortie.
(c)

| D | Q2Q1Q0 | N2N1N0 | | D | Q2Q1Q0 | N2N1N0 |
|---|---|---|---|---|---|---|
| 0 | 000 | 000 | | 1 | 000 | 001 |
| 0 | 001 | 010 | | 1 | 001 | 011 |
| 0 | 010 | 100 | | 1 | 010 | 101 |
| 0 | 011 | 110 | | 1 | 011 | 111 |
| 0 | 100 | 000 | | 1 | 100 | 001 |
| 0 | 101 | 010 | | 1 | 101 | 011 |
| 0 | 110 | 100 | | 1 | 110 | 101 |
| 0 | 111 | 110 | | 1 | 111 | 111 |

(Le corrigé officiel imprime 010 pour D=1, Q=001 : **coquille**, c'est 011.)
(d) **$N_2 = Q_1$, $N_1 = Q_0$, $N_0 = D$** (chaque K-map = deux rangées/colonnes pleines). ⇒ **registre à décalage 3 bits**, aucune porte.
(e) D → DFF0 → Q0 → DFF1 → Q1 → DFF2 → Q2 ; même horloge ; reset sur les CLR.
(f) Reset=1 ⇒ Q = 000. Ensuite, à chaque front montant, Q0 ← D échantillonnée, Q1 ← ancien Q0, Q2 ← ancien Q1 (chaque bit = le précédent retardé d'un cycle). Les glitches de D entre deux fronts sont **ignorés**.

> [!tip] Leçon générale
> Avant de faire les K-maps, chercher une structure (« décalage », « compteur ») : ici l'état suivant est « Q décalé à gauche + D ». La démarche (table, K-maps, groupes) doit quand même apparaître : « The way coming to your solutions needs to be clearly visible! »
