---
type: summary
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [ee110-ee207-2026_L08a_F1L_v1.0.pdf, ee110-ee207-2026_L08b_F1L_v1.0.pdf, digital_f.pdf (TN1 ch.4)]
tags: [nombres, bases, complement-a-deux, virgule-fixe, virgule-flottante, arithmetique-binaire]
lectures: [L08a, L08b]
---

# 07 — Nombres, représentations et arithmétique binaire

> [!info] Scope
> L08a (bits, ordre, bases, conversions, addition/soustraction, overflow), L08b (signe-grandeur, complément à 1 et à 2, Excess-N, plages, multiplication, division, virgule fixe et flottante), TN1 ch.4. **Hors examen** : TN1 ch.5 (codes BCD, Gray, Hamming…), calcul en Excess-N, détails IEEE 754 au-delà de la structure. **Sans calculatrice** : connaître les puissances de 2 jusqu'à $2^{16}$. Lien : additionneurs dans [[04_Modules_Combinatoires_et_Sequentiels]], TP03 dans [[09_Travaux_Pratiques]].

## 1. Bits et ordre
- **Bit** = 0/1 ; **nibble** = 4 bits ; **byte (octet)** = 8 bits.
- Un ensemble ordonné $I_{n-1}\dots I_0$ : $I_0$ = **LSB**, $I_{n-1}$ = **MSB**. On écrit toujours **MSB … LSB** de gauche à droite.
- Interprétations non positionnelles : **thermomètre** (00000111 = 3), **one-hot** (00000100 = 3 dans la convention du cours : valeur = position+1, 0 = tout à zéro) — peu efficaces (8 bits pour 9 valeurs).

## 2. Notation positionnelle
$$N=\sum_{p=0}^{i-1} d_p\,B^p \qquad R=\sum_{p=-j}^{i-1} d_p\,B^p \ \ (\text{virgule fixe})$$
- Chiffres $d_p\in[0..B-1]$. Binaire (B=2), octal (B=8), hexadécimal (B=16, A–F = 10–15). Notation : `_b`, `_o`, `_h` / `0x`, `_dec`.
- **Binaire ↔ octal** : groupes de **3** bits depuis la virgule ; **binaire ↔ hex** : groupes de **4** bits.
- Ex. : 101001101001_b = 5151_o = 0xA69 = 2048+512+64+32+8+1 = **2665**.

| Puissances de 2 | | | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $2^0..2^{10}$ | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 1024 |
| $2^{-1}..2^{-5}$ | 0.5 | 0.25 | 0.125 | 0.0625 | 0.03125 | | | | | | |

## 3. Conversions
- **Base B → décimal** : somme des $d_pB^p$ (ou **Horner** : multiplier par B et ajouter le chiffre suivant).
- **Décimal → base B, partie entière** : **divisions successives** par B ; les **restes** donnent les chiffres du LSB au MSB ; arrêter quand le quotient < B (dernier quotient = MSB). Lire de bas en haut.
- **Partie fractionnaire** : **multiplications successives** par B ; la partie entière obtenue = chiffre suivant après la virgule (de gauche à droite) ; continuer sur la partie fractionnaire jusqu'à 0 ou la précision voulue.

> [!example] 3645 en base 7 (L08a)
> 3645 = 520·7 + **5** ; 520 = 74·7 + **2** ; 74 = 10·7 + **4** ; 10 = 1·7 + **3** ; quotient **1** < 7 ⇒ **13425₇**. Vérif : 2401+1029+196+14+5 = 3645.

> [!example] 109.78125 (TN1)
> 109 : restes 1,0,1,1,0,1,1 ⇒ 1101101. 0.78125 : ×2 → 1.5625 (1), 1.125 (1), 0.25 (0), 0.5 (0), 1.0 (1) ⇒ .11001. **1101101.11001₂** = 155.62₈.

## 4. Addition / soustraction dans ℕ
- Addition par position : $S_p = d^1_p + d^2_p + c_p$, **$c_0 = 0$** ; si $S_p \ge B$ : chiffre $S_p - B$ et retenue $c_{p+1}=1$. Binaire : 1+1 = 10, 1+1+1 = 11.
- Soustraction : si $d^1_p < d^2_p + b_p$ : chiffre $(B + d^1_p) - d^2_p - b_p$ et emprunt $b_{p+1}=1$ ; $b_0 = 0$.
- Sur k bits, ℕ ∈ $[0, 2^k-1]$. **Overflow** : retenue sortante du MSB = 1 (ex. 3 bits : 110 + 010 = 1|000 → 000 faux). **Underflow** : résultat négatif (010 − 011 → 111 avec emprunt sortant).

## 5. Entiers signés ℤ

| Représentation | Négation | Zéros | Plage sur k bits | k=3 | k=4 |
|---|---|---|---|---|---|
| Binaire non signé (ℕ) | — | 1 | $0 … 2^k-1$ | 0…7 | 0…15 |
| **Signe-grandeur** | inverser le bit de signe (MSB) | **2** (+0, −0) | $-(2^{k-1}-1) … 2^{k-1}-1$ | −3…3 | −7…7 |
| **Complément à 1** | inverser **tous** les bits | **2** (000, 111) | $-(2^{k-1}-1) … 2^{k-1}-1$ | −3…3 | −7…7 |
| **Complément à 2** | inverser tous les bits **+1** | **1** | $-2^{k-1} … 2^{k-1}-1$ (asymétrique) | −4…3 | −8…7 |
| **Excess-N** (biaisé) | table | 1 | $-N … 2^k-(N+1)$ | Excess-3 : −3…4 | Excess-8 : −8…7 |

Table 4 bits (TN1) :

| Déc. | Signe-grand. | C1 | C2 | Excess-8 |
|---|---|---|---|---|
| +7 | 0111 | 0111 | 0111 | 1111 |
| +1 | 0001 | 0001 | 0001 | 1001 |
| +0 | 0000 | 0000 | 0000 | 1000 |
| −0 | 1000 | 1111 | — | — |
| −1 | 1001 | 1110 | 1111 | 0111 |
| −7 | 1111 | 1000 | 1001 | 0001 |
| −8 | — | — | 1000 | 0000 |

- **Valeur d'un mot en C2** : $-b_{k-1}2^{k-1} + \sum_{p<k-1} b_p2^p$ (le MSB a un poids **négatif**). Ex. 1011 = −8+2+1 = −5.
- Astuce C2 : depuis la droite, recopier jusqu'au premier 1 inclus, puis inverser le reste.
- **Extension de signe** : recopier le MSB vers la gauche (1011 → 11111011).
- Excess-N : valeur = motif − N ; utilisé dans les ADC et l'exposant IEEE 754. Excess-N ≈ C2 avec MSB inversé quand N = $2^{k-1}$.
- Le C2 s'applique aussi en **virgule fixe** : 110001.110 en C2 = −32+16+1 + 0.5+0.25 = **−14.25** (le MSB, de poids $2^5$, devient négatif) (exemple de l'examen type).

## 6. Addition en complément
- **Signe-grandeur** : 6 cas selon signes et magnitudes → il faut additionneur **et** soustracteur + comparateur (complexe).
- **Complément à 1** : A − B = A + C1(B) ; addition binaire normale puis **retenue circulaire (end-around carry)** : la retenue sortante est **rajoutée au LSB**. Ex. (−1)+(−2) : 110 + 101 = 1|011 → 011 + 1 = 100 = −3. Lent.
- **Complément à 2** : A − B = A + $\bar B$ + 1 ; la **retenue sortante est ignorée**. Le plus utilisé.
- **Circuit additionneur/soustracteur en C2** : chaque $B_i$ passe par un **XOR avec le signal +/−** (0 = addition, 1 = soustraction → inverse B) et **+/− est relié au $C_{in}$ du LSB** (le « +1 »). En C1 au contraire, $C_{out}$ du MSB est rebouclé sur $C_{in}$ du LSB.
- **Débordement en C2** (standard) : seulement si les deux opérandes ont le **même signe** et le résultat le signe opposé ⇔ $c_{in,MSB} \neq c_{out,MSB}$. Ex. 0111+0001 = 1000 (+7+1 → −8 : overflow). (Les slides disent la détection d'overflow hors programme, mais savoir reconnaître qu'un résultat sort de la plage est demandé.)

> [!example] Soustraction par complément (TN1)
> 123 − 11 sur 7 bits : K = $2^7$ − 11 = 117 = 1110101 ; 1111011 + 1110101 = **1**1110000 → retenue en position 8 ⇒ résultat positif, on la supprime : 1110000 = **112**.
> 52 − 417 sur 9 bits : M+K = 52 + 95 = 147, pas de retenue ⇒ résultat **négatif** = −(512 − 147) = **−365**.

## 7. Multiplication et division binaires
- **Multiplication** : produit partiel = multiplicande **AND** bit du multiplicateur, décalé de la position du bit ; somme des partiels. n × n bits → 2n bits. Ex. 0100 × 0011 = 0100 + 01000 = **1100** (4·3 = 12).
- **Division** : comme la division posée décimale, mais **une seule soustraction par chiffre** du quotient : si le reste partiel ≥ diviseur → bit 1 et on soustrait ; sinon bit 0 ; on abaisse le bit suivant. Ex. 1110 ÷ 111 = **10** (14/7 = 2), reste 0.

## 8. Virgule fixe et flottante
- **Virgule fixe** : position fixe de la virgule, poids négatifs $2^{-1}, 2^{-2},\dots$ Ex. 111000.011₂ = 56.375.
- **Virgule flottante** : $R = \text{mantisse}\times B^{\text{exposant}}$ (grande plage). Mantisse normalisée : décimal TN1 $0.d_1d_2\dots$ avec $d_1\neq0$ (43.5 = 0.435E2).
- **IEEE 754 simple précision (32 bits)** : 1 bit de **signe** | 8 bits d'**exposant en Excess-127** | 23 bits de **mantisse** avec **1 implicite** (1.xxx, 1 ≤ m < 2). Valeur = $(-1)^s \times 1.f \times 2^{e-127}$. Ex. 0 10000000 1001001000011111101101 1 → e = 128−127 = 1, m ≈ 1.5708 ⇒ ≈ π. (Double : 1/11/52, biais 1023.)

## Pièges fréquents
> [!warning]
> - Lire les restes **du bas vers le haut** (division) mais les parties entières **de haut en bas** (multiplication).
> - Signe-grandeur et C1 ont **deux zéros** ; C2 et Excess-N n'en ont qu'un et sont **asymétriques**.
> - En C2 on ignore la retenue sortante ; en C1 on la rajoute.
> - Préciser toujours sur combien de bits on travaille ; « 110001.110 » n'a de valeur qu'avec une interprétation (non signé = 49.75 ; C2 = −14.25).
> - Groupes de 3/4 bits pour octal/hex : partir de la **virgule** (vers la gauche pour la partie entière, vers la droite pour la fraction, compléter par des 0).
