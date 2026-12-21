---
type: summary
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [ee110-ee207-2026_L05b_F1L_v1.0.pdf, digital_f.pdf (TN1 §3.3, §3.9)]
tags: [aleas, glitch, metastabilite, timing, chemin-critique, anti-rebond]
lectures: [L05b]
---

# 05 — Comportement non idéal : aléas, timing, métastabilité

> [!info] Scope
> L05b + TN1 §3.3 (comportement temporel) et §3.9 (aléas). Ce qui se passe quand les portes ont un **délai** : glitches, horloges gatées, setup/hold, fréquence max, anti-rebond.

## 1. Délai de porte
- Des **capacités parasites** existent partout → chaque porte répond avec un retard $t_{delay}$ (ou $\tau$). Deux chemins de longueurs différentes ⇒ arrivées décalées.
- **Modèle à délai nul** (zero-delay) = comportement **logique** ; **avec délais** = comportement **électrique** (réel).

## 2. Aléas statiques
| Type | Définition |
|---|---|
| **Statique-1** | deux combinaisons d'entrée qui diffèrent d'**une** variable, toutes deux → **1**, mais pendant la transition un **0** momentané apparaît |
| **Statique-0** | idem avec 0 → 0 et un **1** momentané |
| **Dynamique** | la sortie change **plus d'une fois** pour une seule transition d'entrée (0→1→0→1) |

> [!example] Aléa statique-1 classique (L05b)
> $F = X\bar Z + YZ$ avec X=Y=1 ⇒ F = $\bar Z + Z$ = 1 en théorie. Quand Z passe 1→0 : YZ tombe tout de suite, mais $\bar Z$ (après l'inverseur) monte **en retard** ⇒ pendant $t_{inv}$, XZ̄=0 et YZ=0 ⇒ **F=0 (glitch)**.
> Chronogramme : Z ↓ ; ZP = $\bar Z$ ↑ décalé de $t$ ; YZ ↓ décalé de $t$ ; X·ZP ↑ décalé de 2t ; F présente un creux de largeur ≈ $t_{inv}$.

### Détection et élimination par Karnaugh
- **Un aléa statique-1 est possible quand deux cases à 1 adjacentes appartiennent à deux groupes différents sans groupe commun.**
- Remède : ajouter le **terme de consensus** (groupe redondant) qui couvre ces deux cases. Ex. : $F = X\bar Z + YZ + \mathbf{XY}$. Le circuit n'est plus minimal mais il est **sans aléa**.
- (TN1 fig. 3.26) Quand **deux** entrées changent (ex. 0000→0101), l'ordre réel de commutation choisit un chemin sur la carte ; si ce chemin traverse un 0 → glitch. Les changements multiples simultanés ne sont pas corrigeables par consensus.
- **Les aléas dynamiques ne peuvent pas être évités** par la logique (contrairement aux statiques).

### Tracer un chronogramme réel (exercice type)
1. Tracer les entrées.
2. Pour chaque porte, dans l'ordre de la source vers la sortie : calculer la sortie idéale puis la **décaler de $t_{delay}$**.
3. Combiner les signaux décalés ; repérer et annoter les glitches.

## 3. Horloges gatées (gated clocks)
- Utiliser une sortie combinatoire Y comme **horloge** d'un DFF (pour économiser de l'énergie).
- En logique idéale Y a 2 fronts montants ; en réel, ses **glitches** créent des fronts parasites → le DFF capture à de mauvais instants.
- ⇒ **Mauvaise idée.** Mettre Y en **entrée de la logique de transition** (ou en enable), jamais sur l'horloge.
- TN1 §3.9.2 : **jamais de logique combinatoire pour générer clock, set ou reset** (signaux critiques) ; **synchroniser** les signaux sensibles (les passer par une bascule) ; préférer la conception **synchrone**.
- Un aléa sur une entrée D synchrone est sans danger tant qu'il est fini avant le setup du front suivant.

## 4. DFF réel et métastabilité
- **$t_{clk\to Q}$** : Q change avec un retard après le front.
- **$t_{setup}$** : D doit être stable **avant** le front ; **$t_{hold}$** : stable **après** le front. ⇒ D stable pendant toute la fenêtre $t_{setup}+t_{hold}$.
- Violation ⇒ **métastabilité** : Q reste à un niveau intermédiaire / oscille, puis se stabilise sur 0 ou 1 **indépendamment de D**.
- Entrées asynchrones (bouton, capteur) dans une FSM : les **synchroniser** par un DFF en entrée (coût : 1 cycle de retard), voir [[06_Machines_Etats_Finis]].

## 5. Chemin critique et fréquence maximale
- Les délais s'additionnent le long d'un chemin combinatoire. **Chemin critique = le chemin de plus grand délai** entre deux registres.
$$T_{clk} \ge t_{clk\to Q} + t_{critical\,path} + t_{setup} \qquad f_{max} = \frac{1}{t_{clk\to Q} + t_{cp} + t_{setup}}$$
- (Contrainte de hold : $t_{clk\to Q} + t_{cp,min} \ge t_{hold}$.)

> [!example] Calcul
> $t_{clk\to Q}=2$ ns, chemin critique = 3 portes × 2 ns = 6 ns, $t_{setup} = 2$ ns ⇒ $T_{min}=10$ ns ⇒ $f_{max}=100$ MHz.

## 6. Anti-rebond (switch debouncing)
- Un contact mécanique **rebondit** ≈ **10–20 ms** → plusieurs fronts parasites.
- **Solution matérielle** : interrupteur inverseur (2 positions) sur un **SR latch** : le premier contact fixe l'état, les rebonds suivants ne changent rien.
- **Solution logique** : FF1 → FF2 échantillonnent le bouton ; un **XOR**(FF1, FF2) détecte tout changement et **remet à zéro un compteur** ; quand le compteur atteint son overflow (signal stable assez longtemps) il valide FF3 qui recopie le signal → sortie propre. Choisir la période d'overflow ≈ $2^n/f_{clk}$ > durée du rebond.
- Aussi : circuits dédiés (MAX6818) ou anti-rebond logiciel.

## Pièges fréquents
> [!warning]
> - Setup = **avant** le front, hold = **après**.
> - Le terme de consensus ne supprime que l'aléa statique dû au changement d'**une** variable.
> - Ne jamais mettre une logique combinatoire sur clock/set/reset.
> - $f_{max}$ inclut $t_{clk\to Q}$ et $t_{setup}$, pas seulement la logique.
