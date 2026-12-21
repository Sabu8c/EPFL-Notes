---
type: summary
area: EPFL
course: EE-202
status: active
date: 2026-12-15
updated: 2026-12-15
source: ["TP3 Enoncé_2026.pdf", "TP4 Enoncé_2026.pdf"]
tags: [diode, redressement, diode-zener, redresseur-sans-seuil, led]
tps: [3, 4]
evaluated: probablement-non
---

# 07 — Annexe : diodes (probablement non évaluée)

> [!warning] Probablement NON évalué
> D'après le message rapporté du prof (« pas de diode, d'imperfection, de convertisseur ») : amplification, filtrage, comparateurs, générateurs et oscillateurs seulement. Cette annexe couvre TP3 (dimensionnement des LED) et TP4 §1–3 **au cas où**. À lire en dernier, après [[06_Generateurs_et_Oscillateurs]].

## Modèle de diode utilisé

Diode passante : chute **constante** $U_j$ (≈ 0,6–0,7 V pour une diode Si comme la BAW62, ≈ 1,3 V pour la LED IR TSUS5400). Diode bloquée : circuit ouvert.

## LED : résistance série (TP3)

$$R=\frac{U_{alim}-U_j}{I_F}\qquad P_R=RI_F^2=(U_{alim}-U_j)I_F$$
- TP3 : $(5-1{,}3)/0{,}09=$ **41 Ω** → 39 Ω ou 47 Ω (E12). $P=3{,}7\cdot0{,}09=$ **0,33 W**, ce qui dépasse 1/4 W et est en limite de 1/3 W ⇒ il faut une **résistance de 0,5 W** (ou deux de 82 Ω en parallèle).

## Redressement simple alternance + filtrage (TP4 §1)

$u_G=10\sin(2\pi50t)$, $R_L=1{,}5$ kΩ.
- $u_S$ suit $u_G-U_j$ près des crêtes (diode passante), puis $C$ se décharge dans $R_L$ (diode bloquée) jusqu'à la crête suivante. On obtient une « dent de scie » de crête $\hat U_S=10-0{,}7\approx$ **9,3 V**.
- Ondulation (décharge linéaire pendant ≈ $T$) : $\dfrac{\Delta U}{\hat U_S}\approx\dfrac{T}{R_LC}=\dfrac1{fR_LC}$. Pour une **double alternance**, remplacer $T$ par $T/2$.
- ≤ 15 % ⇒ $C\ge\dfrac1{0{,}15\cdot50\cdot1500}=$ **89 µF** → **100 µF**, qui donne une ondulation de $\frac1{50\cdot1500\cdot10^{-4}}=$ **13,3 %**. Avec une décharge exponentielle exacte, on trouve $1-e^{-T/R_LC}=12{,}5$ %.
- Divergences : $U_j$ dépend du courant (pic de courant de recharge important), tolérance de $C$ (électrolytique ±20 %), résistance interne du générateur (50 Ω).

## Stabilisateur Zener (TP4 §2)

Données : $u_{T,eff}=15$ V (crête 21,2 V), $I_{Z,min}=5$ mA, $I_L$ de 0 à 40 mA, $U_Z=12$ V, $u_C\ge18$ V. Simple alternance (une diode).
- $\hat u_C\approx21{,}2-0{,}7=20{,}5$ V.
- **R** (pire cas : $u_C$ minimum et charge maximum) : $R\le\dfrac{u_{C,min}-U_Z}{I_{Z,min}+I_{L,max}}=\dfrac{18-12}{45\,mA}=133$ Ω → **120 Ω**.
- **C** : ondulation admissible $20{,}5-18=2{,}5$ V. Courant dans R ≤ $(20{,}5-12)/120=71$ mA. $C\ge\dfrac{I\,T}{\Delta U}=\dfrac{0{,}071\cdot0{,}02}{2{,}5}=570$ µF → **680 µF** (ou 1000 µF).
- **Puissances** (pire cas : $u_C$ maximum et sans charge) : $P_R=\frac{(20{,}5-12)^2}{120}\approx$ **0,6 W**, donc résistance de 1 W. $P_Z=12\cdot71\,\text{mA}\approx$ **0,85 W**, à comparer aux 1 W de la 1N4742A ⇒ compatible, mais juste.
- Le transformateur (9 VA) délivre plus de 15 V à vide : sa régulation est mauvaise, et $u_T$ chute en charge.
- En faisant varier $R_L$ : tant que $I_Z>I_{Z,min}$, $U_Z\approx12$ V reste constant. Si $R_L$ est trop faible, $I_Z\to0$, la Zener se bloque et $U_L$ chute (diviseur R–$R_L$).

## Redresseur sans seuil (redresseur de précision, TP4 §3)

AO inverseur, $R_1=R_2=10$ kΩ. $D_1$ va de l'entrée − (anode) à la sortie AO $v_1$ (cathode) ; $D_2$ va de $v_1$ (anode) à $v_2$ (cathode) ; $R_2$ relie − à $v_2$.

| $v_e$ | Sortie AO | Diode passante | $v_1$ | $v_2$ |
|---|---|---|---|---|
| $>0$ | négative | $D_1$ (réaction directe) | $-U_j$ | 0 (aucun courant dans $R_2$) |
| $<0$ | positive | $D_2$ (réaction par $R_2$) | $-v_e+U_j$ | $-\frac{R_2}{R_1}v_e=|v_e|$ |

- $v_2=\max(0,-v_e)$ : **redressement simple alternance inversé, sans seuil**. Le gain de boucle compense $U_j$, donc cela fonctionne même si $\hat v_e<U_j$ (contrairement à une diode seule). $v_1$ saute de $2U_j$ au passage par zéro.
- Diodes inversées : $v_2=\min(0,-v_e)$, ce qui donne l'alternance négative.
- En HF, la sortie AO doit sauter de ≈ $2U_j$ à chaque passage par zéro, ce que le slew rate limite. On observe une distorsion près de zéro (741 : visible dès quelques kHz).

> [!warning] Pièges
> - Ondulation simple ou double alternance : $T$ ou $T/2$.
> - Zener : dimensionner $R$ au pire cas ($u_{C,min}$ et $I_{L,max}$), mais la puissance au pire cas inverse ($u_{C,max}$, $I_L=0$).
> - Puissance LED : 0,33 W > 1/4 W.
