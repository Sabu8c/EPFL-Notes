---
type: exercise
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [exercise_book.pdf, solutions_book.pdf]
tags: [exercices, karnaugh, logique-sequentielle, nombres, fsm]
---

# Catalogue des exercices (Digital Logic Exercise Book, ch.1–4)

> [!info] Scope
> Livre d'exercices Kluter/Habegger/Corne (2015) + corrigé, **chapitres 1 à 4 examinés**. Classés par **type de question** avec un exemple résolu par type. Méthodes détaillées dans les résumés liés. Pour s'entraîner : refaire chaque exemple sans regarder, puis les autres numéros du même type.

## Ch.1 — Logique combinatoire (10 ex.)

| Type | Exercices | Résumé |
|---|---|---|
| C-A Table/K-map → forme minimale (minterms ou maxterms) + schéma | 1, 2 (5 var. + don't care), 9 (5 var., entrées/sortie actives bas), 4(b) | [[01_Algebre_de_Boole_et_Karnaugh]] |
| C-B Lire un circuit → expression → table → est-ce minimal ? | 3, 5, 6, 7 | idem |
| C-C Décodeur 7 segments | 4 | [[09_Travaux_Pratiques]] |
| C-D Réaliser avec des portes imposées (OR + XOR) | 8, 4(c) | idem |
| C-E Preuve algébrique | 10 | idem |

> [!example] Ex.1 (maxterms) — Y(ABC) = 1 pour 000, 010, 011, 111
> Zéros en 001, 100, 101, 110. Groupes de 0 : {001,101} = $\bar BC$, {100,110} = $A\bar C$ ⇒ $\bar Y = \bar BC + A\bar C$ ⇒ $Y = \overline{\bar BC + A\bar C} = (B+\bar C)(\bar A + C)$.

> [!example] Ex.3 — circuit : $Y = \overline{(\bar B\oplus C)\cdot AC\cdot(A+\bar B)}$
> Table : Y = 0 seulement pour ABC = 111 ⇒ minimal : $Y = \overline{ABC}$ (un seul NAND3). Le circuit donné n'est **pas** minimal.

> [!example] Ex.5 — $Y = A\bar B + CB$ = **MUX 2:1** sélectionné par B (B=0 → A, B=1 → C). Savoir reconnaître les fonctions classiques.

> [!example] Ex.6 / Ex.7 — réduction algébrique
> Ex.6 se réduit à $Y = AB + AC = A(B+C)$ ; ex.7 se réduit à la **constante 1**. Outils : De Morgan, $x\bar x = 0$, $x+\bar x = 1$, absorption.

> [!example] Ex.8 — portes OR et XOR uniquement
> $V = \bar F\bar V + F(X\oplus Z)$ ⇒ $V = \overline{(F+V)\cdot(\bar F + \overline{X\oplus Z})}$, et chaque inversion se fait par **$A\oplus1 = \bar A$** ; AND via De Morgan : $AB = \overline{\bar A+\bar B}$. (V dépend de V ⇒ séquentiel.)

> [!example] Ex.9 — entrées E, C et sortie Y actives bas (IEC)
> Le **petit triangle** de polarité indique « actif bas » : ce n'est pas une inversion logique mais une convention électrique ; logiquement on ajoute un inverseur. Solution : $\bar Y = D\bar E + \bar BD + \bar BC\bar E + \bar A\bar C\bar E + AB\bar DE + A\bar B\bar CE$ (2e solution : dernier terme $A\bar C\bar DE$), puis $Y = \overline{\bar Y}$.

> [!example] Ex.10 — $\overline{C\oplus D} = \bar C\oplus D = C\oplus\bar D$
> $\bar C\oplus D = C D + \bar C\bar D = \overline{C\oplus D}$. Inverser une entrée d'un XOR ⇔ inverser sa sortie.

## Ch.2 — Logique séquentielle (5 ex.)

| Type | Exercices |
|---|---|
| S-A K-map où la sortie est aussi une entrée → expression + « séquentiel ? » | 1, 2 |
| S-B Analyse d'un circuit à rétroaction (latches maître-esclave) + chronogramme | 3 |
| S-C SR latch NOR avec délai $t_d$ : chronogramme + table | 4 |
| S-D Registre chargement/décalage : table → K-maps → circuit | 5 |

> [!example] Ex.2 — latch avec enable
> $Q = Q\bar E + ESB + \overline{A\oplus B}\,E\bar S$ → **séquentielle** (Q dépend de Q ; si E=0, Q mémorise) ; $C = \overline{\bar AB + \bar B\bar E} = (A+\bar B)(B+E)$ → **combinatoire**.

> [!example] Ex.3 — maître-esclave
> $X = \bar C(AB + \bar BX)$ : C=1 → reset ; B=1 → X = A (transparent) ; B=0 → mémorise. $Y = \bar C(\bar BX + BY)$ : transparent quand B=0. ⇒ X puis Y = **flip-flop maître-esclave déclenchée sur le front descendant de B**, reset asynchrone C.

> [!example] Ex.4 — SR latch NOR
> R S → Q Q̄ : 00 → mémoire ; 01 → 1 0 ; 10 → 0 1 ; 11 → 0 0 (interdit). Chronogramme : chaque sortie change $t_d$ après sa cause ; Q̄ suit Q d'un $t_d$ de plus. Passage simultané 11 → 00 ⇒ indéterminé.

> [!example] Ex.5 — registre (L,S) : 00 garde, 10 charge (A1,A0), 01 décale (R1,R0) ← (R0, 0), 11 don't care
> $R_0 = LA_0 + \bar L\bar SR_0$ ; $R_1 = LA_1 + SR_0 + \bar L\bar SR_1$.

## Ch.3 — Nombres et représentations (6 ex.)

| Type | Exercices |
|---|---|
| N-A Valeur d'un mot selon binaire / signe-grandeur / C1 / C2 / Excess-N, avec virgule fixe | 1, 3, 5 |
| N-B Base quelconque : chiffres, conversion, division posée, erreur de résolution | 2 (B=5), 4 (B=9), 6 (B=5) |

> [!example] Ex.5 — U = 11001.001₂
> Binaire : 16+8+1+0.125 = **25.125**. Signe-grandeur : −(1001.001) = **−9.125**. C1 : inverser → 00110.110 = 6.75 ⇒ **−6.75**. C2 : 00110.110 + 0.001 = 6.875 ⇒ **−6.875**. Excess-15 : 25.125 − 15 = **10.125**.

> [!example] Ex.1 / Ex.3 (autres valeurs pour s'entraîner)
> 0x7D : 125 dans toutes les représentations signées (MSB=0), Excess-64 → 61. 100110.01 : bin 38.25, SG −6.25, C1 −25.5, C2 −25.75, Ex-64 −25.75. 101101.10 : bin 45.5, SG −13.5, C1 −18.25, C2 −18.5, Ex-128 −82.5.

> [!example] Ex.2 / Ex.4 / Ex.6 — bases
> 191 = **1231₅** ; 3411₅ / 122₅ = **23₅** (481/37 = 13). 303 = **366₉**. 306 = **2211₅**, 19 = **34₅**, 2211₅/34₅ = 31.02₅.
> Ex.4 : 6/10 en virgule fixe 4.4 bits : **0000.1001** = 0.5625 ; erreur de résolution 0.6 − 0.5625 = 0.0375 (6.25 %). (Le corrigé écrit 0000.1010 par erreur avant de recalculer.)

## Ch.4 — FSM (2 ex.)

> [!example] Ex.1 — Moore 3 DFF, états IDLE 111, INIT 110, CALC 101, LATCH 100, ERROR 000
> IDLE : $\bar S$ boucle, S → INIT ; INIT : Z → ERROR, $\bar Z$ → CALC ; CALC : $\bar Z$ boucle, Z → LATCH ; LATCH, ERROR → IDLE.
> (a) 8 − 5 = **3 états manquants** (001, 010, 011). (b) les envoyer vers ERROR. (c) table avec don't care. (d) avec un **reset synchrone R** (INIT, CALC → IDLE) : complet ($\bar Z + Z + R = 1$) mais **incohérent** ($ZR \neq 0$). Correction : **R prioritaire** : conditions $\bar RZ$, $\bar R\bar Z$, R.

> [!example] Ex.2 — analyse : $D_0 = X\oplus Q_0$, $D_1 = Q_0\oplus Q_1$
> (a) **Medvedev** (pas de logique de sortie). (b) X **actif bas** (triangle de polarité). (c) table Q1Q0X → D1D0 : 000→00, 001→01, 010→11, 011→10, 100→10, 101→11, 110→01, 111→00. (d) chaque état a deux flèches X / $\bar X$. (e) $X + \bar X = 1$ et $X\bar X = 0$ ⇒ complet et consistant.
