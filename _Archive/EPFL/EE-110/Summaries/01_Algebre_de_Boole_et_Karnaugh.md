---
type: summary
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [ee110-ee207-2026_L01_F1L_v1.0.pdf, ee110-ee207-2026_L02_F1L_v1.0.pdf, ee110-ee207-2026_L02b_F1L_v1.0.pdf, digital_f.pdf (TN1 ch.1-2)]
tags: [algebre-de-boole, karnaugh, portes-logiques, de-morgan]
lectures: [L01, L02, L02b]
---

# 01 — Algèbre de Boole, portes et Karnaugh

> [!info] Scope
> L01 (opérateurs, tables de vérité, portes), L02 (propriétés, De Morgan, SOP/POS, Karnaugh 2-4 variables, don't care), L02b (règles de groupement, implicants premiers), TN1 ch.1-2 (sauf §2.7.3 Quine-McCluskey, **hors examen**). Base de tout le reste : [[03_Bascules_et_Memoire]], [[06_Machines_Etats_Finis]].

## 1. Numérique vs analogique
- Un transistor peut servir d'**amplificateur** (analogique : zone de pente de la courbe de transfert, valeurs continues) ou d'**interrupteur** (numérique : seulement les deux extrémités, On ≈ VDD = 1, Off ≈ 0 V = 0).
- *Digital* = « two-valued digit ». La logique numérique = expressions logiques de **variables binaires**. Convention : **Off = False = 0 ; On = True = 1**.
- Avantages du numérique (TN1 ch.1) : reproductible (insensible au bruit, température, vieillissement), conception modulaire, stockage sans perte, précision ajustable (plus de bits), reprogrammable, portable vers nouvelles technologies.
- Histoire (1 ligne) : Boole 1847 (algèbre à deux valeurs), Shannon 1937 (applique Boole aux circuits à relais → simplification de circuits).

## 2. Opérateurs et portes

| Opération | Notation                        | Nom                                         | Table (AB → Y)      | ANSI                 | IEC            | Interrupteurs              |
| --------- | ------------------------------- | ------------------------------------------- | ------------------- | -------------------- | -------------- | -------------------------- |
| NOT       | $\bar A$, ¬A                    | complément                                  | 0→1, 1→0            | triangle + **bulle** | « 1 » + bulle  | poussoir normalement fermé |
| AND       | $A\cdot B$, ∧                   | multiplication logique                      | 00→0 01→0 10→0 11→1 | forme en D           | « & »          | **série**                  |
| OR        | $A+B$, ∨                        | addition logique (1+1=**1**)                | 00→0 01→1 10→1 11→1 | forme courbe         | « ≥1 »         | **parallèle**              |
| XOR       | $A\oplus B$                     | exclusion logique / antivalence (1+1=**0**) | 00→0 01→1 10→1 11→0 | OR à double arc      | « =1 »         | inverseurs croisés         |
| XNOR      | $A\odot B=\overline{A\oplus B}$ | équivalence / identité                      | 00→1 01→0 10→0 11→1 | XOR + bulle          | « =1 » + bulle |                            |
| NAND      | $\overline{A\cdot B}$           |                                             | 00→1 01→1 10→1 11→0 | AND + bulle          | « & » + bulle  |                            |
| NOR       | $\overline{A+B}$                |                                             | 00→1 01→0 10→0 11→0 | OR + bulle           | « ≥1 » + bulle |                            |

> [!warning] Symboles
> Dans le NOT, **seule la bulle** représente l'inversion (« Only the circle! ») ; le triangle seul = buffer. Une bulle sur une entrée ou une sortie = inversion de ce signal.

- $A\oplus B = \bar A B + A\bar B$ ; $A\odot B = \bar A\bar B + AB$. Un XOR à n entrées = **parité impaire** (1 si nombre impair de 1).
- Table de vérité : n entrées → **$2^n$ lignes**, ordre binaire croissant. Nombre de fonctions distinctes à n variables : $2^{2^n}$ (2 variables → 16).
- « Don't care » (« - » ou X) dans une table **compressée** : la variable peut valoir 0 ou 1 (ex. A∨B : `1 - | 1`).
- **Jeux complets** : {AND, NOT}, {OR, NOT}, {NAND} seul, {NOR} seul suffisent pour toute fonction.

## 3. Propriétés (à savoir par cœur, données sans preuve)

| Famille | AND | OR | XOR |
|---|---|---|---|
| Idempotence | $A\cdot A=A$ | $A+A=A$ | $A\oplus A=0$ |
| Constantes | $A\cdot0=0$, $A\cdot1=A$ | $A+0=A$, $A+1=1$ | $A\oplus0=A$, $A\oplus1=\bar A$ |
| Complément | $A\cdot\bar A=0$ | $A+\bar A=1$ | $A\oplus\bar A=1$ |
| Commutativité | $AB=BA$ | $A+B=B+A$ | $A\oplus B=B\oplus A$ |
| Associativité | $A(BC)=(AB)C$ | $A+(B+C)=(A+B)+C$ | $A\oplus(B\oplus C)=(A\oplus B)\oplus C$ |
| Distributivité | $A(B+C)=AB+AC$ | $A+BC=(A+B)(A+C)$ ⚠ | $A(B\oplus C)=AB\oplus AC$ |
| Absorption | $A(A+B)=A$ | $A+AB=A$ | |
| Double négation | $\bar{\bar A}=A$ | | |

Règles dérivées très utiles (standard, pas toutes dans les slides) :
- **Adjacence** (base de Karnaugh) : $AB + A\bar B = A$.
- $A + \bar A B = A + B$ ; $A(\bar A + B) = AB$.
- **Consensus** : $AB + \bar A C + BC = AB + \bar A C$ (le terme BC est redondant ; on le *rajoute* pour éliminer un aléa, voir [[05_Comportement_Non_Ideal]]).

> [!warning] Pièges
> - $A + BC = (A+B)(A+C)$ est vrai en Boole (faux en arithmétique).
> - $A\oplus(B\cdot C) \neq (A\oplus B)\cdot(A\oplus C)$ : le XOR **ne** se distribue **pas** sur AND (contre-exemple A=1,B=1,C=0 : gauche 1, droite 0). Mais AND se distribue sur XOR.

> [!example] Prouver une identité (L02 ex.1) : $A\oplus1=\bar A$
> (a) Table : on garde les lignes B=1 du XOR : A=0→1, A=1→0 ⇒ $\bar A$. (b) Algèbre : $A\oplus B=\bar AB+A\bar B$, avec B=1 : $\bar A\cdot1 + A\cdot0 = \bar A$. ∎
> **Méthode générale** pour réfuter : développer chaque côté avec $D\oplus E = D\bar E + \bar D E$, simplifier ($A\bar A=0$), comparer ; une ligne de table de vérité qui diffère suffit comme contre-exemple.

## 4. De Morgan et Shannon
$$\overline{A\cdot B}=\bar A+\bar B \qquad \overline{A+B}=\bar A\cdot\bar B$$
- Graphiquement : une porte AND = porte OR avec **toutes** les entrées et la sortie inversées (la bulle « traverse » la porte et change AND↔OR). NAND = OR à entrées inversées ; NOR = AND à entrées inversées.
- **Théorème de Shannon** (généralisation) : pour complémenter une expression, complémenter chaque variable **et** échanger · ↔ + et ⊕ ↔ ⊙.
- Méthode « double négation » : $Y=\overline{\overline{Y}}$, puis De Morgan sur la négation intérieure → sert à passer en NAND-NAND ou NOR-NOR.

> [!example] Conversion en NAND uniquement (TN1 p.12)
> $Y = AB + CD = \overline{\overline{AB}\cdot\overline{CD}}$ = NAND(NAND(A,B), NAND(C,D)) → **3 NAND**. Règle : un SOP à 2 niveaux AND-OR = NAND-NAND ; un POS OR-AND = NOR-NOR.

## 5. Formes canoniques

| | Forme disjonctive (SOP, somme de produits) | Forme conjonctive (POS, produit de sommes) |
|---|---|---|
| Lignes utilisées | où **Y = 1** (minterms) | où **Y = 0** (maxterms) |
| Terme | produit (AND) de **toutes** les variables | somme (OR) de toutes les variables |
| Littéral | variable **directe si 1**, complémentée si 0 | variable **directe si 0**, complémentée si 1 |
| Assemblage | OR des produits | AND des sommes |
| Réalisation | AND-OR = NAND-NAND (= structure PLA/PAL) | OR-AND = NOR-NOR |

> [!example] L02 Exemple 2 : Y=1 pour ABC = 010, 110, 111
> - SOP : $Y=\bar AB\bar C + AB\bar C + ABC$
> - POS (lignes 000,001,011,100,101) : $Y=(A+B+C)(A+B+\bar C)(A+\bar B+\bar C)(\bar A+B+C)(\bar A+B+\bar C)$
> - Minimale (Karnaugh) : $Y = B\bar C + AB = B(A+\bar C)$

> [!tip] Astuce maxterms (L02 Exemple 1)
> Si la table a peu de 0, écrire $\bar Y$ comme somme des lignes à 0 puis complémenter. Ex. Y=0 seulement en 000 : $\bar Y=\bar A\bar B\bar C$ ⇒ $Y=A+B+C$.

## 6. Diagramme de Karnaugh (K-map)

### Construction
- Une **case par ligne** de la table de vérité, contenant la valeur de Y. Axes en **code de Gray** (00, 01, 11, 10) : deux cases voisines ne diffèrent que d'**une** variable.
- La carte est un **tore** : bords gauche/droite et haut/bas sont adjacents ; les **4 coins** forment un groupe valide.
- Deux notations équivalentes (L02b) : **Type 1** = barres indiquant la zone où la variable vaut 1 ; **Type 2** = valeurs explicites (00 01 11 10) sur les axes. Toujours indiquer de quelle fonction il s'agit (Y).
- Convention du prof (L02) : 3 variables = colonnes A (0,1), lignes (B,C) en Gray ; 4 variables = colonnes (A,D), lignes (B,C). Peu importe la convention tant qu'elle est en Gray et étiquetée.
- 5 variables (TN1) : deux cartes 4×4 (E=0 / E=1) côte à côte ; cases superposées (miroir) adjacentes.

### Règles d'un groupe valide (L02/L02b)
1. Taille **$2^i$** cases (1, 2, 4, 8, 16) — un groupe de 3, 5, 6 est invalide.
2. Exactement **k − i variables constantes** dans tout le groupe (k = nb de variables), les i autres sont « don't care » (chacune vaut 1 dans exactement la moitié des cases du groupe). En pratique : un **rectangle** (au sens torique) de $2^i$ cases. Un escalier/forme en S de 4 cases est **invalide**.
3. Terme produit = les variables constantes (directes si =1, complémentées si =0).

### Procédure de minimisation
1. Remplir la carte depuis la table.
2. Identifier les groupes **maximaux** (non inclus dans un autre groupe valide) = **implicants premiers** (prime implicants).
3. Une **case distinguée** = 1 couvert par un seul implicant premier ; l'implicant qui la couvre = **implicant premier essentiel** → obligatoire.
4. Compléter avec **le moins possible** de groupes, les plus grands possibles, jusqu'à couvrir tous les 1 (chevauchements autorisés). Supprimer les groupes **redondants** (entièrement couverts par d'autres).
5. Y = OR des termes. En groupant les **0** on obtient $\bar Y$ en SOP, puis De Morgan → Y en POS minimal.

> [!example] 3 variables (L02, TN1 fig. 2.12)
> Y=1 pour ABC = 001, 010, 011, 101, 111. Groupe de 4 (C=1) → **C** ; reste 010 groupé avec 011 → $\bar AB$. **$Y = C + \bar A B$**.

> [!example] 4 variables (L02)
> Carte (lignes BC, colonnes AD) avec les 1 formant le carré bas-gauche et les bords gauche/droite des deux lignes du haut : $Y=\bar AB + \bar B\bar D$. En groupant les 0 : $\bar Y = AB + \bar BD$ ⇒ $Y=(\bar A+\bar B)(B+\bar D) = \bar AB + \bar A\bar D + \bar B\bar D$, où $\bar A\bar D$ est le terme de consensus, redondant ⇒ même fonction.

### Fonctions incomplètement définies (don't care)
- Combinaisons qui n'arrivent jamais ou dont la sortie est indifférente : « - » ou X dans la carte.
- On compte un don't care comme **1 seulement s'il agrandit un groupe** ; on n'est **pas obligé** de le couvrir ; ne jamais faire un groupe uniquement de don't care.
- Ex. L02 : avec le « - » pris à 1 on obtient un groupe de 8 → $Y=\bar A + \bar B\bar D$.
- Ex. TN1 fig 2.17 : Y=1 en 001,111, don't care en 000,101,110 ⇒ $Y=\bar A\bar B + AB = A\odot B$.

### Damier (échiquier)
- 1 en damier : aucun groupe possible ⇒ utiliser XOR/XNOR : $A\bar B+\bar AB=A\oplus B$. Damier sur n variables = parité (XOR de toutes les variables, ou XNOR).

## Pièges fréquents
> [!warning]
> - Oublier l'ordre de Gray (écrire 00 01 10 11) → groupes faux.
> - Oublier le repliement (bords, coins).
> - Groupes non puissance de 2, ou non rectangulaires.
> - Prendre des groupes trop petits (on veut les plus grands) ou garder un groupe redondant.
> - Confondre minterm (lignes à 1, variable directe si 1) et maxterm (lignes à 0, variable directe si 0).
> - Toujours vérifier le résultat sur 2-3 lignes de la table de vérité.
