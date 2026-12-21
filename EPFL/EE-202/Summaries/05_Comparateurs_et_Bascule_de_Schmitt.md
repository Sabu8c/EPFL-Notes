---
type: summary
area: EPFL
course: EE-202
status: active
date: 2026-12-15
updated: 2026-12-15
source: ["TP4 Enoncé_2026.pdf", "LaboTest_a balanc_2024.pdf"]
tags: [comparateur, bascule-de-schmitt, hysteresis, reaction-positive, caracteristique-de-transfert]
tps: [4]
---

# 05 — Comparateurs et bascule de Schmitt

> [!info] Scope
> TP4 §4 (bascule de Schmitt non inverseuse avec $V_{ref}$) et ses variantes (comparateur simple, Schmitt inverseur). Ce sont les briques des générateurs de [[06_Generateurs_et_Oscillateurs]], y compris le test blanc ex. 2. Les autres parties du TP4 (diodes) sont dans [[07_Annexe_Diodes_Non_Evaluee]].

## Principe : AO en régime non linéaire

- **Sans contre-réaction** (boucle ouverte) ou avec **réaction positive** (sur l'entrée +), il n'y a **pas de court-circuit virtuel** : $V_+\neq V_-$.
- La sortie ne prend que deux valeurs : $V_s=V_H\approx+V_{sat}$ si $V_+>V_-$, et $V_s=V_L\approx-V_{sat}$ si $V_+<V_-$.
- On garde $I_+=I_-=0$. **Méthode** : exprimer $V_+$ et $V_-$ en fonction de l'entrée et de $V_s$, puis écrire la condition de basculement $V_+=V_-$ **pour chacun des deux états** de $V_s$.

## Comparateur simple (boucle ouverte)

$v_e$ sur une entrée, $V_{ref}$ sur l'autre. Il bascule à $v_e=V_{ref}$. Il est sensible au bruit : près du seuil, la sortie **oscille plusieurs fois** (rebonds). L'hystérésis résout ce problème.

## Bascule de Schmitt **inverseuse** (entrée sur −)

$v_e$ sur −, diviseur $R_1$ (vers la masse ou $V_{ref}$) et $R_2$ (vers la sortie) sur + :
$$V_+=\beta V_s+(1-\beta)V_{ref},\qquad \beta=\frac{R_1}{R_1+R_2}$$
Seuils ($V_{ref}=0$) : $V_{T\pm}=\pm\beta V_{sat}$. La caractéristique a la sortie haute pour $v_e$ bas ; elle bascule vers le bas quand $v_e$ monte au-dessus de $+\beta V_{sat}$ et vers le haut quand $v_e$ descend sous $-\beta V_{sat}$.

## Bascule de Schmitt **non inverseuse** (entrée sur + via $R_1$) — TP4 §4

$v_1$ via $R_1$ vers +, $R_2$ de + à la sortie, $V_{ref}$ sur −. Superposition :
$$V_+=\frac{R_2}{R_1+R_2}v_1+\frac{R_1}{R_1+R_2}V_s$$
Basculement quand $V_+=V_{ref}$ :
$$v_1=V_{ref}\Big(1+\frac{R_1}{R_2}\Big)-\frac{R_1}{R_2}V_s$$
$$\boxed{V_{T,haut}=V_{ref}\Big(1+\frac{R_1}{R_2}\Big)-\frac{R_1}{R_2}V_L\qquad V_{T,bas}=V_{ref}\Big(1+\frac{R_1}{R_2}\Big)-\frac{R_1}{R_2}V_H}$$
- Largeur d'hystérésis : $\Delta V_T=\dfrac{R_1}{R_2}(V_H-V_L)$. Centre : $V_{ref}(1+R_1/R_2)$ si $V_H=-V_L$.

> [!example] TP4 §4.1 — $R_1=10$ kΩ, $R_2=100$ kΩ, $V_{ref}=3$ V, $V_H=+15$ V, $V_L=-15$ V
> $R_1/R_2=0{,}1$ ⇒ centre $=3\cdot1{,}1=3{,}3$ V et demi-largeur $=0{,}1\cdot15=1{,}5$ V.
> - $V_s=V_L=-15$ V (état bas) : bascule vers le haut quand $v_1$ **monte** à $V_{T1}=3{,}3+1{,}5=$ **4,8 V**.
> - $V_s=V_H=+15$ V (état haut) : bascule vers le bas quand $v_1$ **descend** à $V_{T2}=3{,}3-1{,}5=$ **1,8 V**.
> - Hystérésis = **3 V**. Le cycle est **non inverseur** : $v_s$ est haute pour $v_1$ grand. Sur l'oscilloscope en XY ($v_1$ en X, $v_s$ en Y), on obtient un rectangle de 1,8 à 4,8 V en X et de −15 à +15 V en Y, parcouru dans le sens trigonométrique (montée à droite, descente à gauche).
> - Valeurs réelles : $V_{sat}\approx\pm13{,}5$ V ⇒ $V_{T1}\approx4{,}65$ V et $V_{T2}\approx1{,}95$ V. Les seuils mesurés sont plus serrés. Le slew rate arrondit aussi les fronts, et la saturation peut être asymétrique.
> - Mesure : $v_1$ = triangle d'amplitude supérieure à 4,8 V **avec offset** ≈ 3,3 V (ou de grande amplitude). On mesure les seuils au curseur en XY.

## Critères de choix de l'AO en comparateur (TP4 §4.2)

| Critère | Pourquoi |
|---|---|
| **Slew rate élevé** | fronts raides : le temps de transition vaut $\frac{V_H-V_L}{SR}$ (741 : 30 V / 0,5 V/µs = 60 µs ; TL071 : ≈ 2,3 µs) |
| **Tension de saturation** (rail-to-rail) et symétrie | fixe directement $V_H$, $V_L$, donc les seuils |
| Plage de tension différentielle d'entrée élevée | en comparateur, $V_+-V_-$ peut atteindre plusieurs volts |
| Temps de sortie de saturation court | l'AO est toujours saturé |
| Pas besoin de stabilité en boucle fermée | un **comparateur dédié** (LM311, sortie collecteur ouvert) est meilleur qu'un AO |

> [!warning] Pièges
> - **Ne jamais** appliquer $V_+=V_-$ comme une égalité permanente : c'est seulement la **condition de basculement**.
> - Se tromper d'état : le seuil haut est calculé avec $V_s$ dans l'état **bas** (et inversement).
> - Non-inverseur avec $V_{ref}$ : le centre vaut $V_{ref}(1+R_1/R_2)$ et **non** $V_{ref}$.
> - L'inverseur et le non-inverseur ont des seuils de forme différente : $\pm\beta V_{sat}$ avec $\beta=\frac{R_1}{R_1+R_2}$ pour le premier, $\pm\frac{R_1}{R_2}V_{sat}$ pour le second.
