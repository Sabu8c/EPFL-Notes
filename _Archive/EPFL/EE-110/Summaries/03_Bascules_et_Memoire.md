---
type: summary
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source:
  - ee110-ee207-2026_L04a_F1L_v1.0.pdf
  - ee110-ee207-2026_L04a2_F1L_v1.0.pdf
  - ee110-ee207-2026_L04b_F1L_v1.0.pdf
  - ee110-ee207-2026_L04b2_F1L_v1.0.pdf
  - digital_f.pdf (TN1 ch.3)
tags:
  - bascules
  - latch
  - flip-flop
  - logique-sequentielle
  - horloge
lectures:
  - L04a
  - L04a2
  - L04b
  - L04b2
---

# 03 — Éléments de mémoire : latches SR et D, bascule D, horloge

> [!info] Scope
> L04a/L04a2 (SR latch), L04b/L04b2 (D-latch, DFF, horloge, preset/clear), TN1 ch.3 §3.1-3.6. **Hors examen** : JK (§3.5.3), monostable (§3.7), astable (§3.8). Timing réel (setup/hold, métastabilité) → [[05_Comportement_Non_Ideal]]. Utilisation dans les compteurs/registres → [[04_Modules_Combinatoires_et_Sequentiels]] et les FSM → [[06_Machines_Etats_Finis]].

## 1. Combinatoire vs séquentiel
- **Combinatoire** : sortie = f(entrées actuelles). Pas de mémoire.
- **Séquentiel** : sortie dépend aussi du passé → **mémoire**, réalisée par une **rétroaction (feedback)** de la sortie vers l'entrée.
- Types de bascules (TN1) : **bistable** (2 états stables — seul examiné), monostable, astable.
- Cellule mémoire minimale : deux inverseurs bouclés (non commandable) → on remplace par NAND/NOR pour pouvoir la commander.

## 2. L'exemple de l'ascenseur (L04a) — d'où vient la mémoire
- Entrées Button (bouton d'appel), Elevator (contact d'arrivée), sortie Lamp. On appuie (Lamp=1), on relâche → Lamp doit **rester** à 1 ; l'ascenseur arrive → Lamp=0. Les contacts **rebondissent** (bouncing).
- Table naïve : (Elevator, Button)=(0,0) donne parfois 0, parfois 1 → **contradiction : mêmes entrées, sorties différentes** ⇒ il faut une entrée supplémentaire = **l'ancienne valeur de Lamp**.
- Table (Lamp_old, Elevator, Button → Lamp) : `0 0 0→0`, `- - 1→1`, `1 0 0→1`, `- 1 0→0`. Cas Button=Elevator=1 : choix = lampe allumée (bouton prioritaire).
- Karnaugh ⇒ **Lamp = Button + $\overline{\text{Elevator}}$·Lamp** → circuit avec feedback = **SR latch**.

## 3. SR latch (asynchrone)
Renommage Button = **S** (Set), Elevator = **R** (Reset), Lamp = **Q**.

| S | R | Q⁺ | Fonction |
|---|---|---|---|
| 0 | 0 | Q | **mémorisation** |
| 1 | 0 | 1 | set |
| 0 | 1 | 0 | reset |
| 1 | 1 | — | **interdit** (selon la priorité, voir ci-dessous) |

### Variantes

| Variante | Équation | Réalisation | S=R=1 |
|---|---|---|---|
| **Priorité Set** (L04a) | $Q^+ = S + \bar R\,Q$ | 2 **NAND** croisés avec **inverseurs sur S et R** : $Q=\text{NAND}(\bar S, Y)$, $Y=\text{NAND}(\bar R, Q)$ | Q=1 **et** Y=1 |
| **Priorité Reset** (L04a) | $Q^+ = \bar R\,(S + Q)$ | 2 **NOR** croisés : $Q=\text{NOR}(R, W)$, $W=\text{NOR}(S,Q)$ | Q=0, W=0 |
| NAND sans inverseurs (TN1) | entrées **actives bas** $\bar S,\bar R$ | | |
| NOR (L04a2, TN1) | entrées actives haut ; R sur le NOR qui sort Q, S sur celui qui sort QN | | Q=QN=0 |

- Vérif. De Morgan (priorité Set) : NAND$(\bar S, Z) = S + \bar Z$ avec $Z=\text{NAND}(\bar R,Q)$ ⇒ $\bar Z=\bar R Q$ ⇒ $Q = S+\bar RQ$ ✓.
- Deuxième sortie Y (ou QN) : normalement $Y=\bar Q$ (pour R=0,S=0 : $Q=\bar Y$, $Y=\bar Q$ mémorisés ; S=1 : Q=1,Y=0 ; R=1 : Q=0,Y=1).

> [!warning] Pourquoi S=R=1 est interdit (L04a2)
> - **Logique** : Q et QN ne sont plus complémentaires (tous deux 0 en NOR, tous deux 1 en NAND).
> - **Électrique** : si S et R repassent **simultanément** à 0, les deux portes basculent ensemble → course → **état métastable**, Q finit à 0 ou 1 de façon **imprévisible** (balle au sommet d'une colline).

- Usages : **anti-rebond** d'un interrupteur inverseur (le 1er contact fixe le latch, les rebonds ne changent rien) ; brique de base de toutes les mémoires.

## 4. Latch SR « gated » et D-latch (sensibles au niveau)
- **SR gated** (TN1) : $S'=S\cdot E$, $R'=R\cdot E$ : si E=0, S et R sont ignorés.
- **D-latch** : entrées D (donnée), E (enable). $S=D$, $R=\bar D$ ⇒ supprime l'état interdit.

| E | D | Q⁺ |
|---|---|---|
| 1 | 0 | 0 |
| 1 | 1 | 1 |
| 0 | – | Q |

$$Q^+ = E\cdot D + \bar E\cdot Q$$
(= un MUX 2:1 avec feedback : E sélectionne entre D et Q.)
- **E=1 : transparent** (Q suit D, y compris les glitches). **E=0 : mémorisation** de la valeur de D au moment où E passe 1→0.
- Le latch est **sensible au niveau** (level-sensitive).

## 5. Niveaux et fronts
- **Niveau** : intervalle où le signal vaut 0 ou 1. **Front montant** (positive/rising edge) : 0→1 ; **front descendant** : 1→0.

## 6. Bascule D (D flip-flop, DFF) — sensible au front
- Construction **maître-esclave** : 2 D-latches en série + inverseurs. Latch 1 (maître) enable = $\bar C$, latch 2 (esclave) enable = $C$.
  1. C=0 : maître transparent ($Q_i = D$), esclave mémorise (Q inchangé).
  2. Front montant de C : maître se fige sur la valeur de D **juste avant** le front ; esclave devient transparent → Q = cette valeur.
  3. C=1 : D peut changer, le maître est fermé → rien ne passe. C retombe : esclave mémorise.
- ⇒ **Q prend la valeur de D uniquement au front montant de C** : $Q^+ = D$ (au front), sinon Q.
- Symbole : rectangle D/Q avec **triangle (>)** sur l'entrée d'horloge (= déclenché par front) ; bulle devant le triangle = front descendant.

> [!tip] Latch vs flip-flop
> **Latch = niveau (transparent), flip-flop = front (jamais transparent).** Grâce à ça on peut chaîner des flip-flops (registres, registres à décalage) sans que la donnée traverse toute la chaîne en un cycle. Une FSM utilise des **DFF** car la transition doit avoir lieu à un instant précis.

- Le SR maître-esclave de TN1 (§3.5.1) est encore sensible au niveau ; le D maître-esclave est déclenché par le front.

### Équations caractéristiques (récap)

| Bascule | $Q^+$ | Remarque |
|---|---|---|
| SR | $S+\bar RQ$ (SR=0) | |
| D | $D$ | la plus utilisée |
| T | $T\oplus Q$ | T flip-flop = DFF avec $\bar Q$ rebouclé sur D → bascule à chaque front (diviseur par 2) |
| JK | $J\bar Q+\bar KQ$ | **hors examen** |

## 7. Entrées asynchrones preset / clear (L04b2, TN1 §3.6)
- Après la mise sous tension, l'état des DFF est inconnu → tout système doit avoir un **reset** vers un état connu.
- **Preset (Set)** force Q=1, **Clear (Reset)** force Q=0, **immédiatement, indépendamment de l'horloge** (asynchrones). Souvent **actives bas** (bulle ; ex. 7474 : $\bar P$, $\bar R$). Ne **jamais** activer les deux en même temps.

## 8. Horloge
- Signal périodique : $T_1$ (temps à 1), $T_0$ (temps à 0), **période** $T_p=T_1+T_0$.
$$f = \frac{1}{T_p} \qquad \text{duty cycle} = \frac{T_1}{T_p}$$
- Duty cycle 50 % ⇔ $T_1=T_0$. Exercice typique : lire f et duty cycle sur un chronogramme (ex. $T_1 = 2$ ms, $T_0 = 6$ ms → 125 Hz, 25 %).

## 9. Paramètres temporels (TN1 §3.3, détails dans [[05_Comportement_Non_Ideal]])
- **Setup $t_{su}$** : D stable **avant** l'instant de mémorisation. **Hold $t_h$** : D stable **après**. **$t_w$** : largeur minimale de l'impulsion de commande. **$t_d$** (ou $t_{clk\to Q}$) : retard commande → sortie.

## Exercice type : chronogramme
> [!example] Méthode pour tracer Q
> 1. Repérer le type : latch (niveau) ou DFF (front montant / descendant ?) ; repérer les entrées asynchrones (prioritaires).
> 2. Latch : pendant E=1, Q recopie D ; à la chute de E, figer.
> 3. DFF : à **chaque front actif uniquement**, Q ← valeur de D juste avant le front ; ailleurs Q constant. Ignorer les glitches de D entre fronts.
> 4. SR : appliquer la table ; signaler l'état interdit.
> 5. Si l'état initial est inconnu, hachurer Q jusqu'au premier front/reset.

## Pièges fréquents
> [!warning]
> - Confondre latch (transparent) et flip-flop.
> - Oublier que preset/clear agissent **sans** horloge et sont souvent actifs bas.
> - SR NOR vs NAND : les entrées actives et le résultat de S=R=1 diffèrent.
> - Mémorisation ≠ « Q=0 » : c'est « Q garde sa valeur ».
