---
type: summary
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [digital_2_fr.pdf (DE2 ch.1-2), ee110-ee207-2026_L09a_F1L_v1.0.pdf, ee110-ee207-2026_L09b_F1L_v1.0.pdf]
tags: [conception-hierarchique, pal, gal, cpld, fpga, lut, logique-programmable]
lectures: [L09a, L09b]
---

# 08 — Conception hiérarchique et logique programmable

> [!info] Scope
> DE2 ch.1 (diviser pour régner, data-path/control-path, master-slave, handshake) et ch.2 (PAL, GAL, PLD, CPLD, FPGA), L09a (ASIC, PAL, GAL, CPLD, IOB), L09b (FPGA, LUT, routage, P&R, évolution). Questions typiques : comparer les architectures, programmer un PAL, remplir une LUT, découper une fonction de 5 variables sur des LUT à 4 entrées.

## 1. Conception hiérarchique (DE2 ch.1)
- **Diviser pour régner** : décomposer le problème racine (**root**) en sous-problèmes jusqu'à des **feuilles (leaves)** compréhensibles et réalisables.
  - Phase 1 **Top-Down** : décomposition + identification de la **communication** entre feuilles.
  - Phase 2 **Bottom-Up** : réaliser les feuilles puis assembler.
- Communication :
  - **Data-path** : bits sur lesquels on calcule (entiers, additions…). **Control-path** : bits qui commandent les opérations (cours centré là-dessus).
  - **Master-Slave** : le maître dit à l'esclave quand agir ; le plus simple = signal **enable** (1 = agir).
  - **Handshake** (master-master, slave-slave, slave-master) : **request** → **acknowledge** (accepté) ou **nack** (refusé) ; formalisé par des protocoles.

> [!example] Lampe clignotante (DE2 §1.3)
> Horloge 500 Hz, lampe à 1 Hz ⇒ changer d'état toutes les 0.5 s = **250 cycles**. Décomposition : un **compteur modulo 250** (maître) génère une impulsion **enable** tous les 250 cycles → une **bascule T / toggle** (esclave) inverse la lampe quand enable=1. (Le compteur est à son tour une FSM.)

## 2. Pourquoi la logique programmable
- Un **ASIC** (circuit intégré spécifique) : conception > 1 an, coût initial 100 k$ à 5 M$, fonction **figée** → seulement pour les gros volumes. Un **PLD** est un ASIC générique, programmé par l'utilisateur au niveau des fonctions logiques.

## 3. Architectures

### PAL — Programmable Array Logic (MMI, 1978)
- Toute fonction = **somme de produits** ⇒ **réseau AND programmable + réseau OR fixe**. Chaque entrée fournit A et $\bar A$ ; un élément programmable à chaque croisement entrée/AND.
- **Macro-cell** = AND-array + OR (+ sortie) ; un PAL contient plusieurs macro-cells dont les sorties peuvent être renvoyées vers les autres.
- Programmation : haute tension dans un programmateur. Slides L09a : **antifusibles** grillés pour **créer** une connexion ; DE2 : **fusibles** grillés pour **supprimer** les connexions indésirables. Dans les deux cas : **OTP** (une seule fois, une erreur = composant à jeter).
- AND inutilisé : laisser **toutes** les connexions ⇒ $A\bar A\cdots = 0$ (ne perturbe pas le OR).
- Délai **fixe** et prévisible : $t_{io} = t_{not}+t_{and}+t_{or}$.

### GAL — Generic Array Logic (Lattice, 1985)
- Antifusibles remplacés par des **commutateurs E² (transistors à grille flottante, FGMOS)** — même techno que la Flash.
  - Programmation (~12 V grille de contrôle ↔ bulk) : électrons injectés/retirés par **effet tunnel** dans la grille flottante (SET / ERASE).
  - Fonctionnement normal : grille flottante chargée → canal n → **connexion fermée** ; non chargée → **isolation**.
- **ISP / ICP** (In-System Programming) : reprogrammable sur la carte.
- Limites : ~**10 000** cycles de programmation, rétention ~**10–20 ans**.
- **GAL 2e génération = PLD** : une **bascule D** en sortie de chaque macro-cell (sortie registrée ou combinatoire, Q renvoyé dans le réseau) ⇒ **logique séquentielle / FSM** possibles.

### CPLD — Complex PLD
- « Complex » = taille : des dizaines à centaines de macro-cells (type GAL 2e gén.) dans un boîtier.
- **Routing array** central = **crossbar** avec un commutateur E² à **chaque** croisement (lignes « from macrocells » × « to macrocells ») ⇒ toute connexion possible ; nombre de commutateurs = entrées × sorties (ex. 4×8 = 32).
- **IOB** (Input/Output Block) : sortie = D-FF optionnel → buffer **tri-state** (Tristate Enable) → plot ; entrée directe ou synchronisée par un D-FF ⇒ broche en entrée, sortie ou bidirectionnelle.
- Ex. Altera EPM7032 : 32 macro-cells, 2 routing arrays.
- Limite : le grand routing array unique **ne passe pas à l'échelle**.

### FPGA — Field Programmable Gate Array
- Macro-cells remplacées par des **LUT** (Look-Up Tables) ; **routage distribué** : chaque LUT a son petit routing array, cellule (routing + LUT) répliquée en grille, IOB sur le pourtour.
- **LUT 4 entrées** = mémoire de **16 bits** (la table de vérité) + **MUX 16:1** dont A,B,C,D sont les **sélections** + **D-FF optionnel** en sortie (sortie combinatoire Y ou registrée X).
- Configuration **volatile** : bits stockés dans des **bascules D en registre à décalage** (TDI → … → TDO, horloge TCK, type JTAG). Routing : **pass-gates (tri-state)** commandées par ces bits.
- Deux plans : **programming pane** (configuration) et **use pane** (fonctionnement).
- À chaque mise sous tension : chargement du **bit-file (bitstream)** généré par le logiciel **Place & Route** (Quartus) → temps de démarrage $T_{conf}$.
- **Place & Route** : placement (quelle LUT) + routage (quelles connexions) ; problèmes **NP-difficiles**, résolus par heuristiques.
- Délai **non prévisible** : ~**80 % routage**, ~20 % LUT.
- Évolution : + multiplicateurs, + RAM (→ MAC), + blocs IP (DDR3, Ethernet, PCIe), + processeur ARM ⇒ **SoC** (Zynq, Cyclone V). FPGA ~300–600 MHz mais **parallélisme massif** et reconfigurable. Conçu en **HDL** (VHDL, Verilog).

### Comparaison (à savoir)

| | PAL | GAL | PLD (GAL 2e gén.) | CPLD | FPGA |
|---|---|---|---|---|---|
| Élément de configuration | (anti)fusible | E² / FGMOS | E² | E² | bascules D (SRAM) + pass-gates |
| Reprogrammable | **non (OTP)** | oui, ISP, ~10⁴ cycles | oui | oui | oui, illimité, même en fonctionnement |
| Volatile | non | non | non | non | **oui** (bit-file à chaque démarrage) |
| Logique | combinatoire | combinatoire | + séquentielle (D-FF) | + séquentielle | + séquentielle |
| Bloc de base | AND-OR (SOP) | AND-OR | AND-OR + D-FF | macro-cells + crossbar | **LUT** (table de vérité) |
| Délai E/S | **fixe** | fixe | fixe | fixe | **variable** (routage) |
| Extensibilité | faible | faible | faible | limitée | **très grande** |
| Consommation | faible | faible | faible | faible | élevée |

## 4. Exercices LUT (L09b, DE2 fig. 2.13)

> [!example] Remplir une LUT
> Écrire la table de vérité dans l'ordre des entrées de sélection (0000 → 1111) : la colonne Y **est** le contenu des 16 bits. Ex. L09b : Y(ABCD = 0000…1111) = 0010 1101 0110 1010.

> [!example] Exercice 1 : $X = \bar A(B\oplus C) + D\bar CE$ (5 variables, LUT à 4 entrées)
> 5 variables > 4 ⇒ au moins 2 LUT. **LUT1** (C, D, E) : $Y_1 = \bar C D E$. **LUT2** (A, B, C, $Y_1$) : $X = \bar A(B\oplus C) + Y_1$. Routage : C, D, E → LUT1 ; A, B, C, $Y_1$ → LUT2 ; sortie LUT2 → X. *(Solution reconstruite, les slides n'en donnent pas.)*

> [!example] Fonction quelconque de 5 variables : décomposition de Shannon
> $F = \bar E\cdot F|_{E=0}(A,B,C,D) + E\cdot F|_{E=1}(A,B,C,D)$ : LUT1 = cofacteur E=0, LUT2 = cofacteur E=1, LUT3 = MUX 2:1 commandé par E (3 LUT, 48 bits ; avec un vrai MUX : 2 LUT).

> [!example] Programmer un PAL pour $Y = A\bar B + \bar AB$
> Macro-cell à 4 AND : AND1 connecté à A et $\bar B$, AND2 à $\bar A$ et B, AND3 et AND4 avec **toutes** les connexions (= 0) ; OR → Y.

## Pièges fréquents
> [!warning]
> - FPGA = **volatile**, CPLD/GAL = non volatile (E²), PAL = OTP.
> - CPLD = somme de produits (macro-cells), FPGA = tables de vérité (LUT).
> - Délai fixe : PAL/GAL/CPLD ; délai dépendant du placement/routage : FPGA.
> - PAL/GAL d'origine : **combinatoire seulement** ; il faut la bascule D (PLD/CPLD) pour une FSM.
