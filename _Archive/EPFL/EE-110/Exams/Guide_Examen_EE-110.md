---
type: exam
area: EPFL
course: EE-110
status: active
date: 2026-12-10
updated: 2026-12-10
source: [EE110-2026-SMT_MWEDIR_v1.1.pdf, EE110-2026_SMT_Schedule_v1.1.pdf, ee110-ee207-2026_L00_F1L_v1.2.pdf, ee110-ee207-2026_L08c_F1L_v1.0.pdf, EE110-EE207-2026_MWEEXA_v2.8.pdf]
tags: [examen, methodes, revision]
---

# Guide d'examen EE-110 — modalités, format, méthodes, pièges

> [!info] Scope
> Tout ce qu'il faut savoir **sur** l'examen (logistique, matière, format, barème) et **comment** répondre à chaque type de question. Point d'entrée pour réviser ou pour qu'une IA m'interroge. Contenu : [[_EE-110]] ; modèle : [[Examen_Type_2016_Corrige]] ; exercices : [[Catalogue_Exercices]].

## 1. Logistique (directive MWEDIR v1.1, 14.10.2026)

| | |
|---|---|
| Date | **lundi 14.12.2026, 15:20** |
| Durée | **1 h 40** |
| Salles | CM1-1, SG0-211, SG0-213 (plan des places sur Moodle, nom écrit à la place) |
| À apporter | **carte d'étudiant (CAMIPRO)**, stylos (couleurs), règle |
| Interdit | **tout document** (livre, slides, notes, résumé) ; **tout appareil électronique** (calculatrice, téléphone…) |
| Fourni | papier brouillon ; documents éventuellement nécessaires |
| Poids | **70 %** de la note finale (projet 30 %, déjà rendu) |
| Langue | énoncés bilingues EN/FR |
| Consignes | chaque question sur une feuille séparée ; nom + signature page 1 ; **démarche visible** ; en cas de doute, écrire ses hypothèses |

## 2. Matière examinée
- **TN1** « Technique Numérique, les bases », ch.1–6, **sauf** ch.5 (Codes), §2.7.3 (Quine-McCluskey), §3.5.3 (JK), §3.7 (monostable), §3.8 (astable).
- **DE2** « Conception hiérarchique et logique programmable », ch.1–2.
- **Slides L00–L09b** (tout).
- **Exercise Book** ch.1–4.
- **TP01–TP04** + lectures préparatoires.
- Précisé dans les slides L08b : calcul en Excess-N et détection formelle d'overflow **hors programme** (mais savoir dire si un résultat sort de la plage est demandé, cf. QCM 2016).

| Thème | Note | Poids probable |
|---|---|---|
| Algèbre de Boole, De Morgan, SOP/POS, Karnaugh, don't care | [[01_Algebre_de_Boole_et_Karnaugh]] | élevé (Pb1, Pb2) |
| TTL/CMOS, niveaux, pull-up/down | [[02_Technologie_TTL_CMOS]] | QCM |
| SR latch, D-latch, DFF, horloge | [[03_Bascules_et_Memoire]] | moyen |
| MUX, décodeurs, encodeurs, additionneurs, compteurs, registres | [[04_Modules_Combinatoires_et_Sequentiels]] | moyen |
| Aléas, setup/hold, métastabilité, f_max, anti-rebond | [[05_Comportement_Non_Ideal]] | QCM / chronogramme |
| **FSM** (Medvedev/Moore/Mealy, synthèse complète) | [[06_Machines_Etats_Finis]] | **le plus lourd (Pb4, 1/3 des points)** |
| Nombres, bases, C1/C2, virgule fixe/flottante | [[07_Nombres_et_Arithmetique]] | QCM + exercice |
| Conception hiérarchique, PAL/GAL/CPLD/FPGA, LUT | [[08_Conception_Hierarchique_et_Logique_Programmable]] | QCM / question courte |
| TP01–TP04 | [[09_Travaux_Pratiques]] | transversal |

## 3. Format (d'après l'examen type 2016)
4 problèmes, 12 points :
1. **Fonctions logiques (3)** : énoncé en mots → table de vérité → K-map → forme minimale (minterms/maxterms) → schéma ANSI ou IEC.
2. **Algèbre de Boole (3)** : combinatoire ou séquentiel ? → autres formes (NAND-NAND, OR-NAND, NOR-OR, NOR-NOR…) + schémas → prouver/réfuter une identité.
3. **QCM vrai/faux (2)** : **+0.2 juste, −0.3 faux, 0 sans réponse** (min 0) → ne cocher que si sûr. Thèmes : interprétation de nombres, théorie FSM, technologie.
4. **FSM (4)** : diagramme → reset asynchrone → structure générique → table de transition → K-maps → schéma IEC → chronogramme.

> [!tip] Gestion du temps (100 min pour 12 pts ≈ 8 min/pt)
> Pb1 ~25 min, Pb2 ~25 min, Pb3 ~10 min, Pb4 ~35 min, 5 min de relecture. Commencer par ce qu'on maîtrise ; écrire chaque étape intermédiaire (des points partiels sont donnés par sous-question).

## 4. Méthodes pas à pas

### A. Énoncé en mots → circuit minimal
1. Définir les variables d'entrée, leur **ordre (MSB…LSB)** et la sortie ; préciser la convention (1 = gagné ? actif bas ?).
2. Table de vérité complète ($2^n$ lignes, ordre binaire) ; noter les don't care.
3. K-map en code de Gray, étiquetée.
4. Grouper les 1 (SOP/minterms) ou les 0 (POS/maxterms selon la demande) : plus grands groupes, moins de groupes, repliement, don't care.
5. Écrire l'expression ; vérifier sur 2 lignes.
6. Dessiner dans la norme demandée : **IEC** (& ≥1 =1 1, bulles) ou **ANSI** (formes).

### B. Changer de forme (NAND-NAND, NOR-NOR, OR-NAND, NOR-OR…)
1. Partir du SOP minimal. 2. $Y = \overline{\overline{Y}}$. 3. De Morgan sur la négation intérieure. 4. Vérifier chaque bloc.
- SOP → **NAND-NAND** : $\overline{\prod \overline{\text{produits}}}$. SOP → **OR-NAND** : chaque produit devient $\overline{\text{somme des compléments}}$. SOP → **NOR-OR** : $\sum \overline{\text{somme des compléments}}$. POS → **NOR-NOR**.
- Portes limitées : NOT = NAND(A,A) = NOR(A,A) = $A\oplus1$.

### C. Prouver / réfuter une identité
- Prouver : transformer un côté en l'autre (définition du XOR, distributivité, $x\bar x=0$, $x+\bar x=1$, absorption, De Morgan), ou table de vérité complète.
- Réfuter : **un contre-exemple** (une ligne) suffit, l'annoncer clairement. Attention à la priorité : · avant ⊕ avant +.

### D. « Combinatoire ou séquentiel ? »
- Séquentiel ⇔ la sortie apparaît dans sa propre expression (rétroaction) ou il y a des bascules. Justifier en une phrase.

### E. Interprétation d'un mot binaire
1. Repérer le nombre de bits entiers/fractionnaires. 2. Binaire : somme des poids. 3. Signe-grandeur : MSB = signe, le reste = magnitude. 4. C1 : si MSB=1, inverser tout → magnitude. 5. C2 : si MSB=1, inverser + 1 **LSB** (même fractionnaire) → magnitude ; ou poids $-2^{k-1}$ sur le MSB. 6. Excess-N : binaire − N. 7. Plages : voir [[07_Nombres_et_Arithmetique]].

### F. Conversion / division en base B
- Divisions successives (restes de bas en haut), multiplications successives pour la fraction ; division posée avec les tables de la base B ; vérifier en revenant en décimal.

### G. FSM complète
1. Diagramme : états, transitions, conditions ; reset asynchrone = flèche sans origine vers l'état initial.
2. Vérifier **complet** (OR = 1) et **cohérent** (AND deux à deux = 0) pour chaque état ; corriger (priorité au reset).
3. Codage $n = \lceil\log_2 I\rceil$, états fantômes ($2^n - I$) → don't care ou état sûr.
4. Table de transition (une ligne par flèche, « – » si indifférent) ; table de sortie (Moore : f(état), Mealy : f(état, entrées), Medvedev : aucune).
5. Une K-map par $D_i$ et par sortie. 6. Schéma : n DFF même horloge, CLR/SET au reset, Q rebouclé. 7. Chronogramme : changement **uniquement au front montant**, D échantillonné juste avant le front.
- Structure générique à savoir dessiner : entrées → **logique de transition** → N → **registre DFF** (clk, reset async) → Q → (logique de sortie) → sorties ; Q rebouclé.

### H. Chronogrammes
- Latch : transparent pendant le niveau actif. DFF : uniquement aux fronts. Avec délais : décaler chaque porte de $t_d$ et repérer les glitches. Hachurer l'inconnu avant le premier reset/front.

### I. Logique programmable
- Remplir une LUT = écrire la colonne de sortie de la table de vérité (16 bits). Plus de 4 variables → décomposer (sous-fonction en LUT1 → entrée de LUT2, ou Shannon + MUX). PAL : dessiner les connexions AND pour chaque produit du SOP.

## 5. Pièges récurrents (corrigés et slides)
> [!warning]
> - « Représenté par les maxterms » ⇒ la condition vraie correspond à Y = 0.
> - Gray code dans les K-maps ; groupes rectangulaires de $2^n$ ; bords adjacents.
> - $A\oplus(BC) \neq (A\oplus B)(A\oplus C)$ ; $AB\oplus C = (AB)\oplus C$.
> - Mealy **a** une logique de sortie ; Medvedev n'en a pas.
> - Complet ≠ « table à $2^{n+m}$ lignes ».
> - « 110001.110 » : point = virgule **fixe** ; sans format donné, la valeur décimale est indécidable.
> - Overflow (trop grand) vs underflow (dans le cours : résultat trop petit / négatif en non signé ; en virgule fixe : précision insuffisante).
> - SR latch : S=R=1 interdit ; latch ≠ flip-flop.
> - Setup avant / hold après le front ; jamais de logique combinatoire sur l'horloge, le set ou le reset.
> - Reset synchrone ajouté ⇒ vérifier la cohérence (Z·R ≠ 0) et rendre R prioritaire.
> - Le triangle de polarité (actif bas) n'est pas une inversion logique.
> - Bits toujours écrits MSB…LSB, mêmes conventions dans toutes les tables.

## 6. Checklist « je sais faire » (cocher avant l'examen)
- [ ] Table de vérité + K-map 3, 4 (et 5) variables avec don't care, minterms et maxterms
- [ ] Passer un SOP en NAND-NAND, OR-NAND, NOR-OR, NOR-NOR ; portes imposées (NOR seul, NAND seul, OR+XOR)
- [ ] Prouver/réfuter une identité XOR
- [ ] SR latch (NAND/NOR, priorité), D-latch, DFF maître-esclave, chronogrammes
- [ ] MUX, décodeur, encodeur à priorité, FA/HA, compteurs (ripple/synchrone, anneau, Johnson), registre à décalage
- [ ] Aléa statique : détection + terme de consensus ; $f_{max}$
- [ ] Bases, C1/C2/SG/Excess-N avec virgule fixe, plages, addition C2, multiplication/division binaire, IEEE 754 (structure)
- [ ] FSM de bout en bout (complet/cohérent, codage, fantômes, table, K-maps, schéma, reset, chronogramme)
- [ ] Moore vs Mealy vs Medvedev
- [ ] PAL/GAL/PLD/CPLD/FPGA, LUT, P&R, volatile vs non volatile
- [ ] TTL vs CMOS, niveaux et interfaçage
- [ ] Décodeur 7 segments, comparateur, additionneur/soustracteur, compteur base 3 (TP)

## 7. Pour une IA qui m'aide à réviser
> [!tip] Instructions
> - Les notes de `EPFL/EE-110/Summaries/` couvrent **toute** la matière examinée ; les PDF originaux sont dans `_Attachments/EE-110/`.
> - M'interroger **sans calculatrice ni documents**, en FR (termes EN entre parenthèses), au format de [[Examen_Type_2016_Corrige]] : problèmes en plusieurs sous-questions, plus des QCM vrai/faux notés +0.2/−0.3.
> - Exiger la démarche (table, K-map, groupes) et corriger selon les méthodes de la §4 et les conventions du cours (Gray, MSB…LSB, IEC/ANSI, « – » = don't care, α/β/γ pour les conditions FSM).
> - Insister sur les FSM et Karnaugh (≈ 2/3 des points).
