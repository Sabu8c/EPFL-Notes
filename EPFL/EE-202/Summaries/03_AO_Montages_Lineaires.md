---
type: summary
area: EPFL
course: EE-202
status: active
date: 2026-12-15
updated: 2026-12-15
source: ["TP2 Enoncé_2025.pdf", "TP3 Enoncé_2026.pdf"]
tags: [amplificateur-operationnel, contre-reaction, amplificateur-non-inverseur, amplificateur-inverseur, sommateur, convertisseur-courant-tension]
tps: [2, 3]
---

# 03 — AO : montages linéaires (contre-réaction)

> [!info] Scope
> TP2 §1–2 (non-inverseur, suiveur, inverseur, sommateur) et TP3 (convertisseur courant-tension ou transimpédance). Ce sont les briques de base de [[04_Filtres_Actifs_et_Integrateur]]. Les limites réelles (saturation, GBW, slew rate) servent uniquement à **expliquer les divergences** entre théorie et mesure.

## AO idéal (Ideal op-amp) et règles de calcul

| Propriété | Valeur idéale | Conséquence |
|---|---|---|
| Gain différentiel $A_0$ | ∞ | en contre-réaction (réaction sur **−**) : $V_+=V_-$ (**court-circuit virtuel**) |
| Impédance d'entrée | ∞ | $I_+=I_-=0$ |
| Impédance de sortie | 0 | $V_s$ ne dépend pas de la charge ; les étages se cascadent ($H=H_1H_2$) |

**Méthode** : (1) vérifier que la réaction va sur l'entrée **−**, ce qui garantit un fonctionnement linéaire ; (2) poser $V_-=V_+$ ; (3) écrire la loi des nœuds (Millman) en $V_-$ avec $I_-=0$ ; (4) isoler $V_s$. Avec des impédances $Z$ au lieu de $R$, on obtient directement $H(j\omega)$.

Millman au nœud $V_-$ : $\displaystyle V_-=\frac{\sum V_i/Z_i}{\sum 1/Z_i}$.

Alimentation de l'AO 741 : ±15 V sur les broches 7 (+) et 4 (−). Entrée − = broche 2, entrée + = broche 3, sortie = broche 6. **Les résistances doivent être comprises entre 1 kΩ et 100 kΩ** pour le 741 : en dessous, le courant de sortie est trop fort ; au-dessus, les courants de polarisation et le bruit deviennent gênants.

## Formulaire des montages

| Montage | Schéma | $V_s$ | Gain | $Z_{in}$ |
|---|---|---|---|---|
| **Non-inverseur** | $v_e$ sur +, $R_2$ de la sortie vers −, $R_1$ de − vers la masse | $\left(1+\frac{R_2}{R_1}\right)v_e$ | ≥ 1 | ∞ |
| **Suiveur** (buffer) | $R_2=0$, $R_1=\infty$ | $v_e$ | 1 | ∞ (adaptateur d'impédance) |
| **Inverseur** | + à la masse, $v_e$ via $R_1$ vers −, $R_2$ en contre-réaction | $-\frac{R_2}{R_1}v_e$ | négatif | $R_1$ |
| **Sommateur inverseur** | $v_{e,i}$ via $R_{1i}$ vers − | $-R_2\sum\frac{v_{e,i}}{R_{1i}}$ | | $R_{1i}$ par entrée |
| **Transimpédance** (I→V) | courant $I$ injecté ou extrait au nœud −, $R$ en contre-réaction | $V_s=\mp R\,I$ | en Ω | ≈ 0 (court-circuit virtuel) |
| **Généralisé** | remplacer $R_1,R_2$ par $Z_1,Z_2$ | inv. $-\frac{Z_2}{Z_1}$ ; non-inv. $1+\frac{Z_2}{Z_1}$ | | |

> [!example] TP2 §1.2 — Non-inverseur de gain 4,3
> $1+R_2/R_1=4{,}3$ ⇒ $R_2/R_1=3{,}3$. La plus petite vaut 10 kΩ ⇒ **$R_1=10$ kΩ, $R_2=33$ kΩ**.
> - §1.4 a : $R_2=0$, $R_1=\infty$ ⇒ **suiveur**, gain 1.
> - §1.4 b : entrée 3 à la masse, signal appliqué à $R_1$ ⇒ **inverseur**, gain $-R_2/R_1=$ **−3,3**.

> [!example] TP2 §2 — Sommateur $v_s=-2{,}2\,v_{e1}-0{,}33\,v_{e2}$, $R_2=33$ kΩ
> $R_2/R_{11}=2{,}2$ ⇒ **$R_{11}=15$ kΩ** ; $R_2/R_{12}=0{,}33$ ⇒ **$R_{12}=100$ kΩ**.
> Avec $v_{e1}=1$ V DC et $v_{e2}=3\sin\omega t$, on obtient $v_s=-2{,}2-0{,}99\sin\omega t$ V : sinus de 0,99 V crête centré sur −2,2 V. On le vérifie en couplage **DC**.

> [!example] TP3 — Convertisseur courant-tension (capteur de distance)
> La photodiode $D_2$ est polarisée en inverse (anode à $-V_{CC}$, cathode au nœud virtuel 0 V). Le courant inverse $I_R$ **sort** du nœud − vers $D_2$ ; comme $I_-=0$, il vient de la sortie à travers $R_2$, d'où $V_{pre}=+R_2I_R$.
> - $I_{R,max}=15$ µA pour $V_{pre,max}=15$ V ⇒ **$R_2=1$ MΩ**.
> - Avec $C$ en parallèle sur $R_2$ : $Z_2=\dfrac{R_2}{1+j\omega R_2C}$, donc $V_{pre}=\dfrac{R_2}{1+j\omega R_2C}I_R$, un **passe-bas** :
>   - $C=150$ pF : $f_c=\dfrac1{2\pi\cdot10^6\cdot150\cdot10^{-12}}=$ **1,06 kHz**. Le bruit HF (RF, commutations) est coupé, le signal utile passe.
>   - $C=4{,}7$ µF : $f_c=0{,}034$ Hz. Presque tout le bruit est supprimé, mais la réponse devient très lente (constante de temps $R_2C=4{,}7$ s).
> - Bruit observé en couplage AC : surtout du **50 Hz** (secteur) et du **100 Hz** (éclairage au néon), captés par le nœud à haute impédance (1 MΩ), plus du bruit HF. Il faut des connexions courtes.

## Limites réelles (pour expliquer les divergences)

| Limite | Ordre de grandeur | Effet observé |
|---|---|---|
| **Saturation** $V_{sat\pm}$ | ≈ ±13–14 V (741 sous ±15 V) ; TL071 ≈ ±13,5 V | sortie écrêtée dès que $|G\,\hat v_e|>V_{sat}$ (gain 4,3 : $\hat v_e>3{,}1$ V) |
| **GBW** (produit gain-bande) | 741 : ~1 MHz ; TL071/TL072 : ~3 MHz | bande passante en boucle fermée $f_{max}\approx\dfrac{GBW}{1+R_2/R_1}$ (non-inv.) : pôle supplémentaire, −20 dB/déc |
| **Slew rate** SR | 741 : 0,5 V/µs ; TL071 : 13 V/µs | sinus déformé en triangle si $2\pi f\hat V_s>SR$, donc $f_{max,SR}=\dfrac{SR}{2\pi\hat V_s}$ ; fronts d'un carré de pente finie |
| Offset d'entrée | quelques mV | sortie décalée de $G\cdot V_{os}$ ; **saturation de l'intégrateur pur** |

> [!example] TP2 §1.3 — Pourquoi $f_{max}$ dépend de l'amplitude (741, gain 4,3)
> - GBW : $f_{max}\approx1\,\text{MHz}/4{,}3\approx230$ kHz, **indépendant de l'amplitude**.
> - Slew rate, $\hat v_e=0{,}2$ V ⇒ $\hat V_s=0{,}86$ V ⇒ $f_{SR}=\dfrac{0{,}5\cdot10^6}{2\pi\cdot0{,}86}\approx$ **93 kHz**.
> - Slew rate, $\hat v_e=2$ V ⇒ $\hat V_s=8{,}6$ V ⇒ $f_{SR}\approx$ **9,3 kHz**, avec une sortie triangulaire au-delà.
> Conclusion : à fort signal, c'est le **slew rate** (non linéaire) qui limite ; à faible signal, c'est le GBW.

> [!warning] Pièges
> - Gain non-inverseur : $1+R_2/R_1$ et non $R_2/R_1$. Gain inverseur : **négatif**, ce qui ajoute 180° de phase.
> - Les tensions d'entrée doivent rester inférieures aux alimentations.
> - Si la réaction va sur l'entrée **+**, il n'y a plus de court-circuit virtuel : c'est un comparateur ou une bascule ([[05_Comparateurs_et_Bascule_de_Schmitt]]).
> - Sommateur : l'entrée + doit être à la masse ; les gains se règlent indépendamment par $R_{1i}$.
> - Transimpédance : le signe de $V_s$ dépend du sens du courant. Il faut vérifier sur le schéma où va $I_R$.
