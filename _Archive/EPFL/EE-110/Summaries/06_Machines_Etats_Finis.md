---
type: summary
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [ee110-ee207-2026_L06_F1L_v1.0.pdf, ee110-ee207-2026_L07_F1L_v1.0.pdf, digital_f.pdf (TN1 ch.6)]
tags: [fsm, moore, mealy, medvedev, diagramme-etats, synthese-sequentielle]
lectures: [L06, L07]
---

# 06 — Machines à états finis (FSM)

> [!info] Scope
> L06 (structure, Medvedev/Moore/Mealy sur le feu piéton), L07 (synthèse : complétude, cohérence, codage, états fantômes, reset), TN1 ch.6 (analyse, synthèse, états parasites, aléas, synchronisation, feux de circulation). **Chapitre le plus lourd à l'examen** (chapitre 4 du livre d'exercices + TP04 + projet). Prérequis : [[03_Bascules_et_Memoire]], [[01_Algebre_de_Boole_et_Karnaugh]].

## 1. Structure
- FSM (séquenceur, automate) = **registre d'état** (n DFF, horloge commune) + **logique de transition f** (combinatoire) + éventuellement **logique de sortie g**.
- Notation : entrées $i[k]$, état courant $s[k]$ (= Q des DFF, noté C ou Q), état suivant $s[k+1]$ (= entrées D), sorties $o[k]$.
- L'état ne change **qu'au front montant** de l'horloge : à ce front, « next state » (sur D) devient « current state » (sur Q). C'est pour ça qu'on utilise des **DFF** (déclenchés par front).
- **L'horloge n'est jamais une condition de transition.**

| Type | Sortie | Équations | Remarque |
|---|---|---|---|
| **Medvedev** (Medwedjew) | **= bits d'état** | $o=s$ ; $s^+=f(i,s)$ | pas de logique de sortie, **aucun aléa en sortie** |
| **Moore** | fonction de l'**état seul** | $o=g(s)$ ; $s^+=f(i,s)$ | sorties stables pendant tout le cycle |
| **Mealy** | fonction de l'**état ET des entrées** | $o=g(i,s)$ ; $s^+=f(i,s)$ | réagit directement aux entrées, souvent moins d'états, peut avoir des glitches |

Système combinatoire (NAND, NOR…) vs séquentiel : **synchrone** (horloge, élément de base DFF) ou **asynchrone** (pas d'horloge, élément de base SR latch).

## 2. Diagramme d'états
- **Cercle** = état (nom + code) ; **flèche** = transition, étiquetée par sa **condition** (expression des entrées) ; flèche sans étiquette = **inconditionnelle** ; boucle = l'état reste lui-même.
- Moore : sorties écrites **dans** le cercle (ex. `Red / 100`). Mealy : sorties sur les **flèches** (`condition / sortie`).

## 3. Procédure de synthèse (à savoir faire de bout en bout)
1. **États et transitions** : lister les états, puis les transitions et leurs conditions (= entrées).
2. **Vérifier chaque état** : **complet** et **cohérent** (voir §4) ; corriger sinon.
3. **Table de codage** : $n \ge \lceil \log_2 I \rceil$ bits pour I états (5 états → 3 bits ; one-hot possible avec I bits). Toujours écrire les bits **MSB…LSB**. Le codage peut être imposé par les sorties (Moore) ou choisi pour que les sorties soient les bits d'état (Medvedev).
4. **États fantômes** (codes non utilisés) : don't care ou retour vers un état sûr (§5).
5. **Table de transition** : **une ligne par flèche** ; entrées = (entrées externes, bits d'état courant), sorties = bits d'état suivant $D_i$ ; « – » pour les entrées sans influence.
6. **Karnaugh** pour chaque $D_i$ (et pour chaque sortie via la **table de sortie**).
7. **Schéma** : n DFF sur la même horloge, Q rebouclés vers la logique de transition, reset asynchrone.

## 4. Complétude et cohérence (consistance)
Pour **chaque état**, avec ses conditions de sortie α, β, γ… (boucle comprise) :

| Propriété | Sens | Test algébrique | Test par table |
|---|---|---|---|
| **Complet** | pour toute combinaison d'entrées, **au moins une** transition active | $\alpha+\beta+\gamma+\dots = 1$ | chaque ligne a **au moins un 1** |
| **Cohérent** | **au plus une** transition active (déterminisme) | $\alpha\beta = \alpha\gamma = \beta\gamma = \dots = 0$ | chaque ligne a **au plus un 1** |

> [!example] État Beer (L07) : α = L (boucle), β = $\bar LT$ (→ Whiskey), γ = $\bar L\bar T$ (→ Wine)
> Complet : $L + \bar LT + \bar L\bar T = L + \bar L(T+\bar T) = L + \bar L = 1$ ✓.
> Cohérent : $L\cdot\bar LT = 0$, $L\cdot\bar L\bar T=0$, $\bar LT\cdot\bar L\bar T = 0$ ✓.
> Contre-exemple « wrong beer » : α=L, β=$\bar LS$, γ=$\bar T$ → ligne S T L = 0 1 0 : aucune active ⇒ **incomplet** ; ligne 0 0 1 : α et γ actives ⇒ **incohérent**.
> Correction : ajouter une condition (ou une boucle) couvrant les lignes vides ; restreindre les conditions qui se chevauchent (ex. γ = $\bar L\bar T$).

## 5. États fantômes / parasites
- n bits → $2^n$ codes ; les codes non utilisés sont des **états fantômes** (atteignables à la mise sous tension ou après une perturbation).
- **Ignorés (don't care)** : logique plus simple, applications non critiques. **Envoyés vers un état sûr** : obligatoire pour les applications critiques (implant médical…), plus de logique.
- TN1 : associer tous les états parasites à des états réels et les **ramener dans le diagramme** ; un **reset** doit pouvoir ramener à l'état initial depuis n'importe quel état.

## 6. Reset
- **Asynchrone** (préféré) : R relié aux entrées clear/preset des DFF → état initial immédiatement ; n'apparaît **pas** dans la table de transition.
- **Synchrone** : R devient une **entrée de plus**, une condition de transition depuis chaque état (ex. α = $\bar B + \bar R$, β = $BR$) → refaire toute la synthèse avec R.

## 7. Exemple complet : feu piéton (L06)
États Green → (B) → Yellow → Red → (B) → Red-Yellow → Green ; Green et Red bouclent sur $\bar B$ ; Yellow→Red et Red-Yellow→Green inconditionnels.

**Codage** : Green 00, Yellow 01, Red 10, Red-Yellow 11 (C1 C0).

**Table de transition :**

| B | C1 | C0 | D1 | D0 |
|---|---|---|---|---|
| – | 0 | 1 | 1 | 0 |
| – | 1 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 | 1 |
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 |

⇒ $D_1 = C_1 \oplus C_0$ ; $D_0 = B\cdot\bar C_0$. (Medvedev : sorties = C1 C0.)

**Moore** — table de sortie : Rouge = $C_1$, Jaune = $C_0$, Vert = $\overline{C_1 + C_0}$ (NOR).
**Mealy** — capteur S de voiture : Bazooka = $S\cdot C_1\cdot\bar C_0$ (sortie dépend de l'état Red **et** de l'entrée S).

## 8. Exemple L07 (5 états, entrées L, T, S)
Beer (boucle L ; $\bar LT$→Whiskey ; $\bar L\bar T$→Wine), Whiskey (S→Sleep ; $\bar S$→Wine), Wine (T→Whiskey ; $\bar T$→Sleep), Sleep (boucle S ; $\bar S$→Headache), Headache → Beer.
Codage : Wine 001, Beer 010, Sleep 011, Whiskey 100, Headache 110 ; fantômes 000, 101, 111 (don't care, ou → Sleep 011 en version sûre).

| L T S | Q | D |
|---|---|---|
| 1 – – | 010 | 010 |
| 0 0 – | 010 | 001 |
| 0 1 – | 010 | 100 |
| – – 0 | 100 | 001 |
| – – 1 | 100 | 011 |
| – 0 – | 001 | 011 |
| – 1 – | 001 | 100 |
| – – – | 110 | 010 |
| – – 0 | 011 | 110 |
| – – 1 | 011 | 011 |
| – – – | 000/101/111 | ––– (ou 011) |

## 9. Analyse d'une FSM donnée (sens inverse, TN1 §6.3)
1. Lire les équations des $D_i$ sur le schéma.
2. Remplir la table de transition pour **toutes** les combinaisons (entrées × états).
3. Dessiner le diagramme d'états ; en déduire la fonction.
> [!example] TN1 fig 6.5 : 3 DFF, entrée e
> $D_2=\overline{Q_1\oplus e}\,\bar Q_0 + Q_0Q_2$, $D_1=(Q_2\oplus e)Q_0 + \bar Q_0Q_1$, $D_0=Q_1\oplus Q_2\oplus e$ ⇒ e=1 : 000→001→011→010→110→111→101→100→000 = **compteur Gray** montant ; e=0 : sens inverse. Medvedev.

## 10. Exemple TN1 : feux de circulation (Moore, 8 états)
Route principale H, route secondaire L avec détecteur A. Codes Q2Q1Q0 : 000, 001, 011 (H vert, 011 boucle si $\bar A$), 010 (H orange), 110, 111, 101 (L vert ; 111 : $\bar A$→100, A→101), 100 (L orange) → 000.
$D_2 = \bar Q_0Q_1 + Q_0Q_2$ ; $D_1 = \bar Q_0Q_1 + Q_0\bar Q_2$ ; $D_0 = \bar Q_1\bar Q_2 + \bar AQ_0\bar Q_2 + \bar Q_0Q_1Q_2 + AQ_1Q_2$.
Sorties : $HR = Q_2$, $LR=\bar Q_2$, $HO = \bar Q_0Q_1\bar Q_2$, $LO=\bar Q_0\bar Q_1Q_2$, $HG = Q_0\bar Q_2 + \bar Q_1\bar Q_2$, $LG = Q_0Q_2 + Q_1Q_2$.

## 11. Robustesse (TN1 §6.4.3-6.4.4)
- Seule la logique de sortie g crée des glitches en sortie → Medvedev n'en a pas ; Moore/Mealy : ajouter un **registre de sortie** (+1 cycle de retard).
- Entrées **asynchrones** : différents délais dans f peuvent amener un état faux/fantôme → **synchroniser** chaque entrée par un DFF (+1 cycle de retard).

## Pièges fréquents
> [!warning]
> - Oublier les **boucles** (l'état qui reste) dans la table de transition → l'état devient incomplet.
> - Inverser l'ordre des bits (toujours MSB…LSB, et le même partout : table de codage, D, Q).
> - Moore vs Mealy : la question est « la sortie dépend-elle **directement** d'une entrée ? ».
> - Utiliser l'horloge comme condition, ou une sortie combinatoire comme horloge.
> - Oublier de traiter les codes inutilisés (au moins dire « don't care » ou « → état sûr »).
> - Le nombre de DFF = nombre de bits du code, pas le nombre d'états (sauf one-hot).
