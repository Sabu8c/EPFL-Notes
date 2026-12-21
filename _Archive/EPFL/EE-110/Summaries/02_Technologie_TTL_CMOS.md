---
type: summary
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [ee110-ee207-2026_L03_F1L_v1.0.pdf, ee110-ee207-2026_L05b_F1L_v1.0.pdf (s.2-9)]
tags: [ttl, cmos, transistors, niveaux-logiques]
lectures: [L03]
---

# 02 — Technologie : TTL, CMOS, aspects analogiques

> [!info] Scope
> L03 complet (+ rappel L05b s.2-9). Comment une porte est réalisée physiquement, pourquoi CMOS a gagné, niveaux de tension et interfaçage. Questions typiques : théorie/QCM, construire une porte avec réseaux pull-up/pull-down. Suite logique : délais et aléas dans [[05_Comportement_Non_Ideal]].

## 1. Familles et boîtiers
- **TTL** (Transistor-Transistor Logic) : transistors **bipolaires (BJT)**. **CMOS** (Complementary Metal Oxide Silicon) : **MOSFET**.
- Portes vendues en circuits intégrés (IC). Ex. **7404** = 6 inverseurs, DIP-14 : **broche 14 = Vcc, broche 7 = masse**, encoche/point = broche 1. Une porte a **toujours** besoin d'une alimentation et d'une masse.

## 2. Modèle : deux interrupteurs + une charge
- Sortie = point milieu de deux interrupteurs en série : **haut** (vers VDD) et **bas** (vers masse). Chaque nœud voit une **charge parasite** (R ∥ C vers la masse).
- Écrire un 1 : interrupteur haut fermé → courant fourni → la capacité **se charge** jusqu'à VDD. Écrire un 0 : interrupteur bas fermé → la capacité **se décharge** vers la masse. → les transitions prennent du temps (exponentielle RC) ⇒ **délai de porte**.

## 3. Inverseurs TTL

| Montage | Schéma | Comportement |
|---|---|---|
| **Single-ended** | Vcc → R (pull-up) → collecteur NPN ; émetteur à la masse ; Y au collecteur ; A sur la base via R | A=1 : NPN conduit → Y=0 **rapide** (décharge par le transistor) ; A=0 : NPN bloqué → Y remonte via R → **1 lent**. Courant statique Vcc→masse quand Y=0. |
| **Open-collector** | pas de R propre ; plusieurs sorties partagent **une seule** pull-up | fil commun à 0 dès qu'une unité tire à 0 (ET câblé) |
| **Push-pull / totem-pole** | PNP en haut + NPN en bas, collecteurs reliés = Y, même entrée A | interrupteurs **complémentaires** → **0 rapide ET 1 rapide** |

## 4. Aspect analogique
- Courbe de transfert de l'inverseur : sortie haute pour entrée basse, chute dans une zone intermédiaire, puis basse.
- Dans la zone **analogique** (milieu) les deux interrupteurs conduisent partiellement → **court-circuit** Vcc–masse (consommation). ⇒ il faut des **transitions rapides** (flancs raides) pour minimiser le temps passé dans cette zone.

## 5. Portes : réseaux pull-up / pull-down
- Le **réseau pull-up (PUN)** relie la sortie à Vcc, le **réseau pull-down (PDN)** à la masse ; ils sont **complémentaires (duaux)** : série ↔ parallèle.

| Porte | Pull-down (vers 0) | Pull-up (vers 1) | Équation |
|---|---|---|---|
| NOT | 1 N | 1 P | $Y=\bar A$ |
| **NOR** | 2 N en **parallèle** (A=1 ou B=1 tire à 0) | 2 P en **série** (A=0 et B=0) | $Y=\overline{A+B}=\bar A\bar B$ |
| **NAND** | 2 N en **série** | 2 P en **parallèle** | $Y=\overline{AB}=\bar A+\bar B$ |
| OR / AND | NOR / NAND + inverseur de sortie | | |
| XOR | PU : $Y=(A+B)(\bar A+\bar B)$ ; PD : $\bar Y=\bar A\bar B+AB$ | | $A\oplus B$ |
| XNOR | XOR avec **deux connexions croisées** : PU $(A+\bar B)(\bar A+B)$ ; PD $\bar Y=\bar AB+A\bar B$ | | $\overline{A\oplus B}$ |

> [!tip] Pourquoi NAND/NOR sont « naturelles »
> Un étage CMOS/TTL est intrinsèquement **inverseur** : NAND et NOR coûtent 4 transistors, AND et OR en coûtent 6 (porte + inverseur).

## 6. BJT vs MOSFET

| | BJT (TTL) | MOSFET (CMOS) |
|---|---|---|
| Bornes | base, émetteur, collecteur | grille (gate), source, drain |
| Commande | **courant de base** (consomme en continu) | **charge de grille** (grille isolée, pas de courant continu) |
| Conduit pour entrée = **1** | NPN | N-MOS |
| Conduit pour entrée = **0** | PNP | P-MOS |

> [!tip] Mnémonique
> **P conduit à 0, N conduit à 1.** Les P forment le pull-up (vers VDD), les N le pull-down (vers masse).

## 7. TTL vs CMOS

| Critère | TTL | CMOS |
|---|---|---|
| Vitesse | **rapide** (petit courant suffit) | plus lent (charger la capacité de grille) |
| Puissance statique | **toujours** (courant Vcc→masse) | **≈ 0** (un des deux transistors toujours bloqué) |
| Puissance dynamique | plus élevée | plus faible (court-circuit transitoire + charge des C) |
| Entrée non connectée | flottante = lue comme **1** (OK) | **interdit** : niveau indéfini → mettre pull-up ou pull-down |
| Sur/sous-tension | supporte jusqu'au claquage des diodes | **latch-up** (thyristor parasite → court-circuit destructeur) |
| ESD | robuste | **très sensible** (oxyde de grille) |
| Densité | faible | **très élevée** |

- **Pourquoi tout est en CMOS** : dissipation de puissance (un CPU moderne en TTL fondrait) + densité. TTL reste utilisé combiné : **BiCMOS**.

## 8. Niveaux logiques et interfaçage (alim 5 V)

| | V_IL max | V_IH min | V_OL max | V_OH min |
|---|---|---|---|---|
| **TTL** | 0.8 V | 2.0 V | 0.5 V | 2.7 V |
| **CMOS** (5 V) | 1.5 V | 3.5 V | 0.05 V | 4.95 V |

- Marges de bruit TTL : haut = 2.7 − 2.0 = **0.7 V** ; bas = 0.8 − 0.5 = **0.3 V**. Entre V_IL et V_IH : zone interdite.
- **TTL → CMOS** : le 0 passe (0.5 < 1.5), mais le **1 ne passe pas** (2.7 V < 3.5 V) → ajouter une **résistance pull-up vers 5 V** sur la sortie TTL.
- **CMOS → TTL** : niveaux OK, mais TTL tire du courant → **buffer** (tampon : ne change pas la valeur logique, adapte le courant).

## Pièges fréquents
> [!warning]
> - Single-ended : **0 rapide, 1 lent** (pas l'inverse).
> - Ne jamais laisser une entrée CMOS flottante.
> - Série/parallèle : dans le PDN, série = AND (NAND), parallèle = OR (NOR) ; le PUN est le dual.
> - « Plus rapide » = TTL ; « moins de puissance » = CMOS.
