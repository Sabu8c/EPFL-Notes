---
type: summary
area: EPFL
course: EE-202
status: active
date: 2026-12-15
updated: 2026-12-15
source: ["TP5 Enoncé (2025).pdf", "LaboTest_a balanc_2024.pdf"]
tags: [oscillateur, pont-de-wien, critere-de-barkhausen, multivibrateur-astable, generateur-de-signaux, thermistance]
tps: [5]
---

# 06 — Générateurs de signaux et oscillateurs

> [!info] Scope
> Deux familles d'oscillateurs :
> 1. **Oscillateurs de relaxation** (bascule de Schmitt + RC ou intégrateur), qui produisent des signaux carrés, exponentiels ou triangulaires. C'est le **test blanc ex. 2** (voir [[Test_Blanc_2024_Corrige]]), et ce n'est dans aucun TP.
> 2. **Oscillateur sinusoïdal** à réaction positive : le pont de Wien du **TP5**.
>
> Prérequis : [[05_Comparateurs_et_Bascule_de_Schmitt]], [[04_Filtres_Actifs_et_Integrateur]] et [[02_Fonctions_de_Transfert_et_Bode]].

## 1. Multivibrateur astable (Schmitt inverseuse + RC)

Schéma (test blanc ex. 2) : sortie → $R_3$ → nœud $V_C$ → $C$ → masse, avec $V_C$ sur l'entrée **−**. Diviseur $R_2$ (de la sortie vers +) et $R_1$ (de + vers la masse), soit $V_+=\beta V_s$ avec $\beta=\dfrac{R_1}{R_1+R_2}$.

**Fonctionnement**
1. $V_s=+V_{sat}$ : $C$ se charge vers $+V_{sat}$ à travers $R_3$ ; $V_+=+\beta V_{sat}$.
2. Quand $V_C$ atteint $+\beta V_{sat}$, la bascule passe à $V_s=-V_{sat}$ et $V_+=-\beta V_{sat}$.
3. $C$ se décharge vers $-V_{sat}$ jusqu'à $-\beta V_{sat}$, puis la bascule repart à l'étape 1.

Charge exponentielle : $V_C(t)=V_\infty+(V_0-V_\infty)e^{-t/RC}$. Temps pour aller de $-\beta V_{sat}$ à $+\beta V_{sat}$ (cible $+V_{sat}$) :
$$t_1=RC\ln\frac{1+\beta}{1-\beta}\qquad\boxed{T=2RC\ln\frac{1+\beta}{1-\beta}=2RC\ln\Big(1+\frac{2R_1}{R_2}\Big)}$$
- $V_s$ : **carré** ±$V_{sat}$ de rapport cyclique 50 % (si $V_{sat+}=|V_{sat-}|$).
- $V_C$ : **arcs d'exponentielles** entre $\pm\beta V_{sat}$. Ils sont quasi triangulaires si $\beta$ est petit, car on n'utilise que le début de l'exponentielle.
- $T$ ne dépend **pas** de $V_{sat}$ (si la saturation est symétrique). Cas $R_1=R_2$ : $T=2RC\ln3\approx2{,}2RC$.

> [!example] Test blanc ex. 2 — $R_1=22$ kΩ, $R_2=56$ kΩ, $R_3=4{,}7$ kΩ, $C_b=10$ nF, TL071 sous ±15 V
> $\beta=22/78=0{,}282$ ⇒ $\ln\frac{1{,}282}{0{,}718}=0{,}580$ ⇒ $T=2\cdot47\,\mu s\cdot0{,}580=$ **54,5 µs**, soit **f ≈ 18,3 kHz**.
> - $V_{out}$ = carré **±15 V** en théorie (±13,5 V en pratique).
> - $V_C$ = exponentielles entre **±4,23 V** (avec ±15 V) ou ±3,8 V (avec $V_{sat}=13{,}5$ V).
> - Divergences : $V_{sat}<V_{CC}$ ; le **slew rate** du TL071 (13 V/µs) fait durer chaque front ≈ 2 µs pour 27 V, ce qui est non négligeable devant $T/2=27$ µs : $f$ mesurée un peu plus basse et fronts trapézoïdaux ; tolérances de R et C (5–10 %) ; saturation asymétrique ⇒ rapport cyclique ≠ 50 %.

## 2. Générateur carré-triangle (Schmitt non inverseuse + intégrateur)

Une Schmitt **non inverseuse** ($R_1$ en entrée, $R_2$ en réaction, référence à 0) commande un **intégrateur** $R$, $C$, dont la sortie revient sur l'entrée de la Schmitt.
- Seuils de la bascule : $\pm\frac{R_1}{R_2}V_{sat}$, donc **triangle** d'amplitude $\hat V_{tri}=\frac{R_1}{R_2}V_{sat}$.
- Pente de l'intégrateur : $V_{sat}/(RC)$. Parcourir $2\hat V_{tri}$ en $T/2$ donne :
$$T=\frac{4R_1RC}{R_2}\qquad f=\frac{R_2}{4R_1RC}$$
- Sorties : **carré** ±$V_{sat}$ (sortie de la bascule) et **vrai triangle** (sortie de l'intégrateur, pentes linéaires et non exponentielles).
- Condition de fonctionnement : $R_1<R_2$, sinon le triangle devrait dépasser $V_{sat}$.

## 3. Oscillateur sinusoïdal : critère de Barkhausen

Boucle : amplificateur $A$ suivi d'un réseau de réaction $\beta$ ramené sur l'entrée **+** (réaction positive). Oscillation entretenue à $\omega_0$ si :
$$A\,\beta(j\omega_0)=1\iff |A\beta(j\omega_0)|=1\ \text{ et }\ \arg(A\beta(j\omega_0))=0\ [360°]$$
- **Condition de phase** : elle fixe la fréquence $f_0$.
- **Condition de module** : elle fixe le gain $A$. Pour **démarrer**, il faut $|A\beta|>1$ (légèrement) : le bruit est amplifié jusqu'à ce qu'une non-linéarité réduise le gain effectif à exactement 1. Cette non-linéarité est la saturation (qui donne un signal écrêté et distordu) ou un élément stabilisateur (thermistance, qui donne un sinus propre).

## 4. Pont de Wien (TP5)

**Réseau $\beta$** : $Z_s=R+\frac1{j\omega C}$ (série) suivi de $Z_p=R\|C$ (vers la masse), $\beta=V_3/V_2=\frac{Z_p}{Z_s+Z_p}$.
$$\beta(j\omega)=\frac{j\omega RC}{1+3j\omega RC+(j\omega RC)^2}=\frac{1}{3+j\big(\omega RC-\frac1{\omega RC}\big)}$$
- **Zéro** : $s=0$. **Pôles** : racines de $R^2C^2s^2+3RCs+1=0$, soit $s=\frac{-3\pm\sqrt5}{2RC}$, donc $s_1=-\frac{0{,}382}{RC}$ et $s_2=-\frac{2{,}618}{RC}$ (réels). On a $\beta=\dfrac{j\omega/\omega_0}{(1+j\omega/0{,}382\omega_0)(1+j\omega/2{,}618\omega_0)}$ avec $\omega_0=1/RC$.
- Phase nulle ⇔ $\omega RC=1/(\omega RC)$ ⇔ $\boxed{\omega_0=\frac1{RC},\ f_0=\frac1{2\pi RC}}$. Là, $|\beta(j\omega_0)|=\frac13$ (**−9,54 dB**).
- $f_0=1$ kHz ⇒ **$RC=159{,}2$ µs**.
- **Bode de β** : asymptote +20 dB/déc jusqu'à $0{,}382f_0=382$ Hz, palier à −8,4 dB jusqu'à $2{,}618f_0=2{,}62$ kHz, puis −20 dB/déc. La courbe réelle culmine à −9,54 dB à $f_0$. Phase : +90° → 0° (à $f_0$) → −90°, avec ±36,7° aux deux pôles.

| $f$ | 100 Hz | 382 Hz | 1 kHz | 2,62 kHz | 10 kHz |
|---|---|---|---|---|---|
| $|\beta|$ dB | −20,3 | −11,5 | −9,54 | −11,5 | −20,3 |
| $\arg\beta$ | +73° | +37° | 0° | −37° | −73° |

**Choix de R (courant ≤ 1 mA crête pour $V_2=15$ V)** : $Z_s+Z_p$ a une partie réelle $R\big(1+\frac1{1+x^2}\big)>R$, donc $|Z_s+Z_p|>R$ et le cas le plus défavorable est la HF, où $|Z|\to R$. Il faut $R\ge\frac{15\,V}{1\,mA}=$ **15 kΩ**, ce qui donne $C=\frac{159{,}2\,\mu s}{15\,k\Omega}=10{,}6$ nF → **10 nF**. Avec ces valeurs normalisées, **$f_0=1{,}06$ kHz**.

**Amplificateur A** (non-inverseur) : $A=1+\dfrac{R_2}{R_1}$.
- Équilibre : $A\cdot\frac13=1$ ⇒ $A=3$ ⇒ **$R_2=2R_1$**. Démarrage : $A>3$ ⇒ **$R_2>2R_1$**.
- **Thermistance en $R_2$ : CTN (NTC)**. Si l'amplitude augmente, la puissance dissipée augmente, la thermistance chauffe et $R_2$ diminue, ce qui fait baisser $A$ vers 3 : c'est une contre-réaction sur l'amplitude. (Une thermistance placée en $R_1$ devrait être une CTP.)
- Avec une CTN de 4,7 kΩ à froid :

| $R_1$ | $A$ au démarrage | $R_2$ à l'équilibre | Comportement attendu |
|---|---|---|---|
| 1,8 kΩ | 1+4,7/1,8 = **3,61** | 3,6 kΩ | démarrage rapide ; la CTN doit beaucoup chauffer, d'où une **amplitude plus grande** et un risque d'écrêtage ou de distorsion |
| 2,2 kΩ | 1+4,7/2,2 = **3,14** | 4,4 kΩ | démarrage lent (marge faible), amplitude plus petite, sinus plus propre |
| > 2,35 kΩ | < 3 | — | **pas d'oscillation** |

- Transitoire (SINGLE) : l'enveloppe croît de façon exponentielle, puis se stabilise lentement à cause de l'**inertie thermique** de la thermistance. On peut observer un dépassement suivi d'une stabilisation en quelques dixièmes de seconde à quelques secondes.
- Divergences : tolérances R/C (donc $f_0$ décalée, ex. 1,06 kHz), $A$ réel ≠ 3 exactement, GBW et SR négligeables à 1 kHz pour un TL071.

> [!warning] Pièges
> - Barkhausen : il faut **deux** conditions (module ET phase). La phase donne $f_0$, le module donne $A$.
> - $|\beta(\omega_0)|=1/3$, donc $A=3$ et non $A=1/3$.
> - Il faut $A$ légèrement **> 3** pour démarrer. Avec $A=3$ pile, l'oscillation ne démarre jamais en pratique ; avec $A\gg3$, le sinus est écrêté.
> - Astable : les seuils de $V_C$ sont $\pm\beta V_{sat}$ avec $\beta=\frac{R_1}{R_1+R_2}$ (et non $R_1/R_2$). Le $\ln$ vient de la charge **exponentielle**.
> - Ne pas confondre le **carré-triangle**, qui donne un vrai triangle par intégrateur, et l'**astable RC**, qui donne des exponentielles sur $C$.
