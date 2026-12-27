---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [9]
source: ["2026_Semaine9a_indetermi-elastique_afterclass.pdf", "2026_Series9a_Solutions.pdf", "2026_Series9b_Solutions.pdf", "CdM 2022_solution Q1 et Q2 1.pdf", "2025Questions_Solutions_Karampinos.pdf", "Quiz Semaine 14 (Karampinos)"]
tags: [poutres-hyperstatiques, redondants, superposition, compatibilite, supports-elastiques, fleche, diagramme-moment]
---
# 13 — Poutres statiquement indéterminées et supports élastiques

> [!info] Scope
> Semaine 9a, slides p. 1-54 (numéros = **pages du PDF**). Partie 1 (p. 3-42) : compter les redondants, libérer la poutre, superposition, compatibilité. Partie 2 (p. 43-54) : supports élastiques (ressort, câble, poutre, ressort spirale).
> Séries 9a (9a.1-9a.4) et 9b (9b.1-9b.3). Examens : 2022 Q2b-c, 2025 Q2c-e. Quiz Semaine 14 : Q2 (p. 4-7) et Q4 (p. 10-11).
> **Priorité maximale** : le sujet est tombé aux deux examens et deux fois dans le quiz.
> Prérequis : [[01_Statique_Diagrammes_Des_Forces]] (corps libre), [[08_Forces_Internes_Poutres]] ($V$, $M$), [[09_Flexion_Pure_Moment_Quadratique]] ($\sigma$), [[10_Charges_Axiales_Poutres_Composites]] ($\langle EI\rangle$), [[11_Fleche_Des_Poutres]] (tables de flèches, $w''=M/EI$), [[12_Lames_Flexibles_Raideurs]] (raideur $k$ d'une poutre).
> Exclu : rien dans cette semaine. (La partie énergie / Castigliano est dans [[14_Energie_De_Deformation_Impact]], pas à l'examen.)
> Conventions : $x$ le long de la poutre, $y$ vers le haut, $q>0$ **vers le bas**, $w>0$ vers le haut, $V'=-q$, $M'=V$, $w''=M/EI$, $M>0$ si concave vers le haut (fibres du bas tendues). Les diagrammes de $M$ ci-dessous sont tracés **$M>0$ vers le haut**, comme sur les slides.

## Intuition

> [!tip] Un support en trop = une inconnue en trop (p. 4-9)
> La statique donne 3 équations en 2D. Si la poutre a plus de 3 réactions, la statique seule ne suffit plus : il reste des **redondants** (*redundants*). Ce sont des supports « de luxe » : on pourrait les enlever et la poutre tiendrait encore debout. Il faut une équation de plus par redondant, et elle vient de la **géométrie de la déformation**.

> [!tip] Enlever, puis remettre sous forme de force (p. 7, 18)
> On enlève le support redondant : la poutre devient isostatique, on sait calculer sa flèche. Ensuite on **remplace** le support par la force (ou le moment) qu'il exerçait, inconnue $R$. Cette force doit être juste assez grande pour ramener la poutre là où le support la retenait. C'est cette condition (« la poutre ne bouge pas en B ») qui fixe $R$.

> [!tip] Force → flèche, moment → pente (p. 22-23, 27)
> Un support qui bloque le **déplacement** exerce une force : on écrit $w=0$. Un encastrement qui bloque la **rotation** exerce un moment : on écrit $w'=0$. Un redondant = une équation, du même type que ce qu'il bloquait.

> [!tip] Un ressort vaut entre « pas de support » et « support rigide » (p. 44-54)
> Un support élastique est un support qui cède un peu. Si $k\to0$ il ne retient rien (réaction nulle). Si $k\to\infty$ c'est un appui rigide (réaction de la poutre hyperstatique). Entre les deux, la réaction est la fraction $k/(k+k_p)$ de la réaction rigide, avec $k_p$ la raideur de la poutre au point d'appui : ce sont **deux ressorts en série**.

> [!tip] La charge va vers ce qui est rigide (9b.1)
> Quand deux éléments portent ensemble, celui qui est plus raide prend plus de charge. Deux poutres croisées qui se touchent à mi-portée partagent $P$ selon $L^3/I$ : pour que chacune prenne $P/2$ il faut des raideurs égales.

## Définitions & formules

### Pourquoi la statique ne suffit pas (S9a, p. 3-6)
- Objectifs (p. 3) : identifier si un système est **statiquement indéterminé**, identifier les redondants, « libérer » la poutre, utiliser la superposition pour trouver la flèche.
- Encastrée-appui simple avec charge oblique $P$ : réactions $H_A, M_A, R_A, R_B$ = 4 inconnues, 3 équations (p. 4-5).
- Bi-encastrée avec charge oblique : $H_A,M_A,R_A,H_B,M_B,R_B$ = 6 inconnues, 3 équations (p. 5-6).
- La déformation (le comportement du matériau) apporte les équations manquantes : la statique des corps rigides est insuffisante.

### Compter les redondants (S9a, p. 8-9, 14, 24)
$$\boxed{N_{red}=(\text{nombre d'inconnues de réaction})-(\text{nombre d'équations de la statique})}$$
- 2D : 3 équations ($\sum F_x=0$, $\sum F_y=0$, $\sum M_z=0$).
- **Quand la réaction horizontale compte** : si la poutre porte une **charge avec composante en $x$** (charge oblique, force axiale), on garde $H$ dans les inconnues et on utilise 3 équations. Si toutes les charges sont verticales, $\sum F_x=0$ ne donne que $H=0$ : on retire à la fois l'inconnue $H$ et l'équation, donc 2 équations (p. 9, p. 12 « pareil si on a un $R_x$ en A », p. 14, p. 24).
- Conséquence : bi-encastrée sous charge **verticale** = $4-2=2$ redondants. Bi-encastrée sous charge **oblique** = $6-3=3$ (le 3e est axial, il ne change rien à la flexion).
- **La symétrie ne baisse pas le nombre de redondants** (p. 14 : « ou symétrie, et 0 redondants » est barré). Elle simplifie seulement les calculs (voir plus bas).
- C'est **vous** qui choisissez les redondants parmi les réactions inconnues. Il vaut mieux prendre ceux qui permettent d'« enlever » facilement des supports (par ex. $R_B$ ou $M_A$).

**Tableau des questions du clicker (p. 10-17)**

| p. | Poutre | Inconnues | Équations | Redondants | Réponse |
|---|---|---|---|---|---|
| 4-5, 8 | encastrée en A, appui simple en B, $P$ oblique | $H_A,M_A,R_A,R_B$ = 4 | 3 | **1** | (exemple) |
| 5-6 | bi-encastrée, $P$ oblique | 6 | 3 | **3** | (exemple) |
| 9 | encastrée en A, appui simple en B, $q$ vertical | $M_A,R_A,R_B$ = 3 | 2 | **1** | (exemple 2) |
| 10-12 | pivot en A, rouleau en B, $q$ | $R_A,R_B$ = 2 (ou 3 avec $R_{Ax}$) | 2 (ou 3) | **0** | **A, déterminé** (44 % ont répondu 1 redondant : piège) |
| 13-15 | bi-encastrée, $q$ vertical | $M_A,R_A,M_B,R_B$ = 4 | 2 | **2** | **C, 2 redondants** |
| 16-17 | encastrée en A, **deux rouleaux** en $a$ et $L$, $F$ oblique | $R_x,M,R_1,R_2,R_3$ = 5 | 3 | **2** | **C, 2 redondants** |

Raisonnement p. 17 pour la dernière : un seul encastrement donne 3 inconnues ($R_x$, $R_y$, $M$), chaque rouleau 1 ; en tout 5, moins 3.

**Reflexe de comptage** : encastrement = 3 inconnues (2 si on ignore $H$), pivot = 2 (1 sans $H$), appui simple/rouleau = 1, ressort = 1 (force, puis compatibilité avec $k$), encastrement glissant = 2.

### Méthode force-flexibilité = superposition (S9a, p. 7, 18-19)
Résumé (p. 18) : 1) décomposer en systèmes additionnels en enlevant les redondants, 2) calculer la flèche de chaque système, 3) utiliser les équations de compatibilité pour trouver la flèche (et les redondants). Version complète (p. 19), à connaître :
1. Nombre de redondants = inconnues $-$ équations de la statique.
2. **Choisir** les redondants.
3. Équations d'équilibre ($\sum F=0$, $\sum M=0$) pour exprimer les autres réactions en fonction des redondants.
4. **Libérer la structure** : supprimer les réactions redondantes, donc les supports qui les génèrent. On obtient un système que l'on sait résoudre.
5. Trouver la flèche **sans les redondants, mais avec les charges**.
6. **Enlever les charges** et calculer la flèche due **seulement aux redondants** (un à la fois, donc à répéter pour chaque redondant).
7. Au(x) point(s) où les redondants sont appliqués, la somme des flèches (5) + (6) doit être nulle (ou une valeur fixée par le problème, ou une pente connue) : ce sont les **équations de compatibilité**.
8. Résoudre pour les redondants, les autres forces, et la flèche.

$$w(x)=w_1(x)+w_2(x)+\dots\qquad(\text{linéarité : } w\propto\text{charges, petites déformations})$$

### Libérer la poutre : quel redondant, quelle compatibilité (S9a, p. 20-28)
Une fois le redondant choisi, on « change » les supports pour n'avoir que des cas isostatiques. Pour **un** redondant (encastrée-appui, p. 21-23) :

| Choix | Poutre libérée | Compatibilité |
|---|---|---|
| Option 1 : redondant $R_B$ | encastrée-libre, force $R_B$ vers le haut en B | $w_{total}(x=L)=0$ |
| Option 2 : redondant $M_A$ | appui simple-appui simple, moment $M_A$ en A | $w'_{total}(x=0)=0$ |

(« Réfléchir : qu'est-ce qui cause $R_B$ ? » : un support qui bloque la flèche. « Qu'est-ce qui cause $M_A$ ? » : un encastrement qui bloque la pente.) **Mais $R_B$ ou $M_A$, on ne les connaît pas** : le sous-système contient une inconnue.

Pour **deux** redondants (bi-encastrée, p. 24, 27) :
- Option 1 : $R_B$ et $M_B$. On enlève l'encastrement en B (poutre encastrée-libre). Compatibilité : $w_B=0$ **et** $w'_B=0$ (deux équations au **même point**).
- Option 2 : $M_A$ et $M_B$. On remplace les deux encastrements par des pivots. Compatibilité : $w'_A=0$ et $w'_B=0$ (« voir le quiz : il y a au moins 3 autres possibilités »).

**Règle** : redondant **force** $\Rightarrow$ condition sur $w$ au point ; redondant **moment** $\Rightarrow$ condition sur $w'$ au point. Dans la poutre de départ cette valeur est 0 (support rigide), ou $\delta$ (tassement), ou $-R/k$ (ressort), ou $-M/k_R$ (ressort spirale).

> [!question] Quiz p. 25-26 : quels dessins libèrent correctement la poutre bi-encastrée ($q$) en enlevant 2 redondants ?
> Choix : A. 1 ; B. 2 ; C. 3 ; D. 4 ; E. Tous ; F. aucun. Les quatre dessins : (1) encastrée en A, B libre avec $R_B$ et $M_B$ ; (2) pivot en A et rouleau en B avec $M_A$ et $M_B$ ; (3) deux **guidages verticaux** (encastrements glissants) avec $R_A$ et $R_B$ ; (4) guidage en A, rouleau en B avec $R_A$ et $M_B$.
> **Réponse officielle : E (tous).** Après libération, chaque système doit être isostatique **et stable** pour n'importe quelle charge.
> (Complément) Vérification par le rang de la matrice d'équilibre des réactions restantes (calcul sympy) : les paires ($R_A,R_B$) restantes $\to$ $M_A,M_B$ de rang 1 : **mécanisme** pour les forces verticales (rien ne retient la translation en $y$). Au sens strict, le dessin 3 n'est donc pas un bon choix. Toutes les autres paires de redondants ($M_A$ ou $M_B$ avec $R_A$ ou $R_B$, ou $M_A$ et $M_B$) restent stables. À l'examen, choisir 1 ou 2 : ce sont ceux qui servent avec les tables.

**Mauvaises libérations** (à repérer) :
- On enlève un support dont la poutre a **besoin** pour rester en équilibre (par ex. le seul support horizontal, ou les deux appuis verticaux) : la poutre devient un mécanisme. Test : après libération, les réactions restantes peuvent-elles équilibrer n'importe quelle charge ? Sinon refus.
- On enlève trop ou trop peu de supports (nombre $\ne N_{red}$).
- Compatibilité du mauvais type : $w=0$ pour un moment, ou $w'=0$ pour une force.
- On **oublie** de garder les charges dans le sous-système 1, ou on les garde dans le sous-système du redondant (le sous-système 2 n'a que $R$).
- Signe : le redondant se place **dans le sens où le support le pousse** (vers le haut pour un appui sous la poutre chargée vers le bas). Les tables de formules donnent $P$ ou $M_0$ dans le sens opposé de $R_B$ ou $M_A$ : il faut changer le signe (9b.3 p. 10).

### Les briques : flèches à connaître (S9a p. 30, 41; formulaire Gere-Goodno annexes G/H) 
Les calculs sur les slides utilisent les tables de poutres. Briques vérifiées ($\xi=x/L$, $w>0$ vers le haut, charges vers le bas) :

| Poutre | $w(x)$ | Valeurs clés |
|---|---|---|
| Encastrée-libre, $q$ | $w=-\dfrac{qL^4}{24EI}\left(6\xi^2-4\xi^3+\xi^4\right)$ | $w(L)=-\dfrac{qL^4}{8EI}$, $w'(L)=-\dfrac{qL^3}{6EI}$ |
| Encastrée-libre, force $F$ vers le bas en $L$ | $w=-\dfrac{Fx^2}{6EI}(3L-x)$ | $w(L)=-\dfrac{FL^3}{3EI}$, $w'(L)=-\dfrac{FL^2}{2EI}$ |
| Encastrée-libre, force $F$ en $a$ | $x\le a:\ -\dfrac{Fx^2}{6EI}(3a-x)$ ; $x\ge a:\ -\dfrac{Fa^2}{6EI}(3x-a)$ | $w(L)=-\dfrac{Fa^2(3L-a)}{6EI}$ |
| Encastrée-libre, moment $M_0$ antihoraire en $L$ | $w=\dfrac{M_0x^2}{2EI}$ | $w(L)=\dfrac{M_0L^2}{2EI}$, $w'(L)=\dfrac{M_0L}{EI}$ |
| Appui-appui, $q$ | $w=-\dfrac{qx}{24EI}(L^3-2Lx^2+x^3)$ | $w(L/2)=-\dfrac{5qL^4}{384EI}$, $w'(0)=-\dfrac{qL^3}{24EI}$ |
| Appui-appui, $F$ au milieu | $x\le L/2:\ -\dfrac{Fx}{48EI}(3L^2-4x^2)$ | $w(L/2)=-\dfrac{FL^3}{48EI}$, $w'(0)=-\dfrac{FL^2}{16EI}$ |
| Appui-appui, 2 forces $F$ en $a$ et $L-a$ | | $w(L/2)=-\dfrac{Fa(3L^2-4a^2)}{24EI}$ |
| Appui-appui, moment $M_0$ à chaque bout (fait $M=M_0$ constant, $M_0>0$ concave haut) | $w=-\dfrac{M_0x(L-x)}{2EI}$ | $w(L/2)=-\dfrac{M_0L^2}{8EI}$ |

Raideur de la poutre en un point $=$ force par flèche : $k_p=F/w$. À retenir : cantilever en bout $3EI/L^3$, cantilever force à $L/2$ : $24EI/L^3$, appui-appui au milieu $48EI/L^3$ (donc $6EI/L^3$ pour une poutre de longueur $2L$).

### Exemple S1 : poutre encastrée-appui, charge $q$ (S9a, p. 29-31)
Redondant $R_B$. Sous-systèmes : (1) encastrée-libre avec $q$, (2) encastrée-libre avec $R_B$ vers le haut. Compatibilité $w_1(B)+w_2(B)=0$.
$$w_1(x)=-\frac{qL^4}{24EI}\left(6\xi^2-4\xi^3+\xi^4\right),\qquad w_2(x)=\frac{R_BL^3}{6EI}\left(3\xi^2-\xi^3\right)$$
$$-\frac{qL^4}{8EI}+\frac{R_BL^3}{3EI}=0\ \Rightarrow\ \boxed{R_B=\frac{3}{8}qL}$$
Autres réactions par la statique : $R_A=qL-R_B=\dfrac58qL$, $M_A=\dfrac{qL^2}{2}-R_BL=\dfrac{qL^2}{8}$ (antihoraire).
$$w(x)=\frac{qL^4}{8EI}\left(-\frac12\xi^2+\frac56\xi^3-\frac13\xi^4\right)$$
Contrôle : $w(0)=w'(0)=0$ ; $w(L)=0$. Moment : $M(x)=EIw''=\dfrac{q}{8}(L-x)(4x-L)$, donc $M(0)=-\dfrac{qL^2}{8}$ (fibres du haut tendues à l'encastrement), $M(L)=0$, zéro en $x=L/4$, maximum positif $\dfrac{9qL^2}{128}$ en $x=\dfrac{5L}{8}$ (là où $V=0$).

### Exemple S2 : bi-encastrée, moment $M_0$ au milieu (S9a, p. 32-38)
Hypothèse : pas de force axiale, donc $R_x=0$. Redondants $M_R$ et $R_y$ (réactions de l'encastrement de droite), deux équations de compatibilité au même point : $w'_{tot}(L)=0$ et $w_{tot}(L)=0$. Trois sous-systèmes (encastrée en $x=0$, libre en $L$) :
1. $M_0$ seul (sans $M_R$, $R_y$) : $M_z=M_0$ pour $x\le L/2$, 0 après. $w'_1(L)=\dfrac{M_0L}{2EI}$, $w_1(L)=\dfrac{3M_0L^2}{8EI}$ (p. 35).
2. $M_R$ seul : $M_z=-M_R$, $w_2(x)=-\dfrac{M_Rx^2}{2EI}$, $w'_2(L)=-\dfrac{M_RL}{EI}$, $w_2(L)=-\dfrac{M_RL^2}{2EI}$ (p. 36).
3. $R_y$ seul (vers le bas) : $M_z=-R_y(L-x)$, $w'_3(L)=-\dfrac{R_yL^2}{2EI}$, $w_3(L)=-\dfrac{R_yL^3}{3EI}$ (p. 37).

Compatibilité (p. 38) :
$$\begin{cases}M_0-2M_R-R_yL=0\\[2pt]3M_0-4M_R-\dfrac{8L}{3}R_y=0\end{cases}\ \Rightarrow\ \boxed{M_R=-\frac{M_0}{4}},\quad\boxed{R_y=\frac{3M_0}{2L}}$$
$$w(x)=\begin{cases}\dfrac{M_0L^2}{8EI}\left(2\xi^3-\xi^2\right),&0\le x\le L/2\\[6pt]\dfrac{M_0L^2}{8EI}\left(-1+4\xi-5\xi^2+2\xi^3\right),&L/2\le x\le L\end{cases}$$
Les deux murs exercent chacun un **couple antihoraire $M_0/4$** et des forces verticales $3M_0/(2L)$ : vers le haut à gauche, vers le bas à droite. Moment : $M(x)=-\dfrac{M_0}{4}+\dfrac{3M_0x}{2L}$ à gauche, $-\dfrac{5M_0}{4}+\dfrac{3M_0x}{2L}$ à droite.
```
M(x) (>0 vers le haut)
 M0/2 |        .*
 M0/4 |      .*  |                         *
      |   .*     |                     . *
   0  |--*-------+--------------------*----> x
-M0/4  *         |             .*
-M0/2            *.*
      0     L/3 L/2          2L/3      L
```
Valeurs : $M(0)=-M_0/4$, $M(L/2^-)=+M_0/2$, $M(L/2^+)=-M_0/2$ (saut $-M_0$ : un couple antihoraire fait **chuter** $M$ de $M_0$), $M(L)=+M_0/4$. Pente de $w$ nulle en $x=L/3$ (flèche $-M_0L^2/(216EI)$) et $x=2L/3$ ($+M_0L^2/(216EI)$) : poutre antisymétrique, $w(L/2)=0$.

### Exemple S3 : encastrée + 2 appuis, force $F$ (S9a, p. 39-42)
2 redondants $R_2$ (en $x=a$) et $R_3$ (en $L=a+b$) ; $F$ au milieu du dernier tronçon (en $a+b/2$). Sous-systèmes encastrés-libres : $w_1$ ($F$), $w_2$ ($R_2$ en $a$), $w_3$ ($R_3$ en $L$) ; $w_{tot}=w_1+w_2+w_3$. **Conditions de compatibilité** : $w_{tot}(a)=0$ et $w_{tot}(L)=0$. Pas de condition sur $w'$ (les appuis ne bloquent pas la rotation).
$$\boxed{R_3=\frac{6a+5b}{4(3a+4b)}F},\qquad\boxed{R_2=\frac{12a^2+22ab+9b^2}{8a(3a+4b)}F}$$
$$R_1=F-R_2-R_3=-\frac{9b^2}{8a(3a+4b)}F\ (\text{vers le bas}),\qquad M_1=\frac{3b^2F}{8(3a+4b)}\ (\text{horaire, soit }M(0)>0)$$
Moment : $M(x)=\dfrac{3Fb^2\,(a-3x)}{8a(3a+4b)}$ pour $0\le x\le a$ ; en $x=a$ : $-\dfrac{3Fb^2}{4(3a+4b)}$ ; sous la charge : $\dfrac{Fb(6a+5b)}{8(3a+4b)}$ ; puis $M(x)=\dfrac{F(6a+5b)(a+b-x)}{4(3a+4b)}$ jusqu'à l'appui 3.
Contrôles : $a\to0$ redonne l'encastrée-appui avec $F$ au milieu ($R_3=5F/16$). Avec $a=b=L/2$ : $R_1=-\dfrac{9F}{56}$, $R_2=\dfrac{43F}{56}$, $R_3=\dfrac{11F}{28}$.

### Supports élastiques (S9a, p. 43-49)
Un support n'est pas parfaitement rigide : câbles de suspension élastiques, poutre posée sur une structure déformable, ponts (p. 45), mesure de propriétés mécaniques (nano-indenteur, p. 46), planche à ressorts (p. 44). On regarde la **relation force de réaction / déplacement**. Ce sont tous des cas indéterminés : **la force du support élastique est traitée comme un redondant** (p. 49).

**4 types (p. 48)** :

| Support | Raideur | Relation de compatibilité (signes du cours) |
|---|---|---|
| Ressort $k_s$ | $k_s=R/w_A$ (en valeur absolue) | $R=-k_s\,w(A)$ |
| Câble $(E_2,A_2,L_2)$ | $k_{cable}=\dfrac{E_2A_2}{L_2}$ | $R=-k_{cable}\,w(A)$ |
| Autre poutre en console $(E_1,I_1,L_1)$ | $k_{cant}=\dfrac{3E_1I_1}{L_1^3}$ | $R=-k_{cant}\,w(A)$ |
| Ressort spirale $k_R$ | $k_R=M_s/w'(L)$ (en valeur absolue) | $M_s=-k_R\,w'(L)$ |

Méthode (p. 49) : a) flèche **sans** la force du support ; b) flèche **sans la charge**, avec la force du support ; c) flèche au support en fonction de la force ; d) **compatibilité** : les flèches ne sont plus nulles, on utilise $F=\pm kx$ pour relier réaction et déplacement :
$$w_{charge}(A)+w_{support}(A)=-\frac{R}{k}\qquad\text{avec }R\text{ la force du support sur la poutre, vers le haut}$$
Le signe : si la poutre descend ($w<0$), le ressort (comprimé) ou le câble (tendu) **pousse/tire vers le haut** : $R>0$. D'où $R=-kw$. Pour le ressort spirale : $w'<0$ (bout qui s'incline vers le bas), le ressort exerce un moment antihoraire $M_s>0$ : $M_s=-k_Rw'$.

> [!warning] Signe à la slide p. 49
> La slide écrit $w(L)=w_{charge}(L)+w_{support}(L)=R_{support}/k_{support}$ (sans signe moins). Avec $w$ positif vers le haut et $R$ vers le haut, c'est $-R/k$, comme le montre la slide p. 51 ($F_{ressort}=-k_sw_{total}(L)$). On suit p. 51.

**Limites à toujours vérifier** : $k\to0$ : la réaction tend vers 0 et on retrouve la poutre **sans** ce support. $k\to\infty$ : on retrouve le support **rigide** ($w=0$ au point).

**Formule générale (Complément)** : soit $R_{rig}$ la réaction si le support était rigide, $w_0$ la flèche au point **sans** support, et $k_p=R/w$ la raideur de la poutre libérée en ce point (donc $R_{rig}=-k_pw_0$). Alors
$$\boxed{R=R_{rig}\,\frac{k}{k+k_p}},\qquad w_{pt}=w_0\,\frac{k_p}{k+k_p}$$
Vérifié sur E1 ($k_p=3EI/L^3$), 9a.2 ($k_p=24EI/L^3$), 9a.4 ($k_p=6EI/L^3$). Utile pour **contrôler** un résultat en 10 secondes.

### Exemple E1 : encastrée + ressort $k_s$ en B, charge $q_0$ (S9a, p. 50-51)
1. Sans le ressort : $w_{q_0}(x)=-\dfrac{q_0L^4}{24EI}\left(6\xi^2-4\xi^3+\xi^4\right)$.
2. Force du ressort seule : $w_{res}(x)=\dfrac{F_{res}L^3}{6EI}\left(3\xi^2-\xi^3\right)$ (encore inconnue).
3. Somme : $w_{tot}(L)=-\dfrac{q_0L^4}{8EI}+\dfrac{F_{res}L^3}{3EI}$.
4. Compatibilité $F_{res}=-k_sw_{tot}(L)$ :
$$\boxed{F_{res}=\frac{q_0L^4k_s}{8EI\left(1+\dfrac{k_sL^3}{3EI}\right)}=\frac{3q_0L}{8}\cdot\frac{k_s}{k_s+3EI/L^3}}$$
5. Réactions en A (statique) : $R_A=q_0L-F_{res}$, $M_A=\dfrac{q_0L^2}{2}-F_{res}L$. Flèche au bout : $w(L)=-\dfrac{3q_0L^4}{8\,(3EI+L^3k_s)}$.
Limites : $k_s\to0$ : $F_{res}=0$, $w(L)=-q_0L^4/8EI$ (console libre). $k_s\to\infty$ : $F_{res}=3q_0L/8$, $w(L)=0$ (encastrée-appui, S1). Pour $k_s=3EI/L^3$ : $F_{res}=3q_0L/16$ (moitié de la rigide), $w(L)=-q_0L^4/(16EI)$.

### Exemple E2 : encastrée + ressort spirale $k_R$ en B, charge $q$ (S9a, p. 52-54)
Le ressort spirale génère un moment $M_s=-k_R\theta_B=-k_Rw'(L)$, sur le bout B qui peut **descendre** (seule la rotation est retenue, élastiquement).
1. $w_q(x)=-\dfrac{qL^4}{24EI}\left(6\xi^2-4\xi^3+\xi^4\right)$, $w'_q(L)=-\dfrac{qL^3}{6EI}$.
2. $w_s(x)=\dfrac{M_sx^2}{2EI}$, $w'_s(L)=\dfrac{M_sL}{EI}$.
3. $w_{tot}=w_q+w_s$.
4. $M_s=-k_R\left(-\dfrac{qL^3}{6EI}+\dfrac{M_sL}{EI}\right)$ :
$$\boxed{M_s=\frac{k_R\,qL^3}{6EI\left(1+\dfrac{k_RL}{EI}\right)}}$$
Réactions : $R_A=qL$ (le ressort ne retient pas la flèche), $M_A=\dfrac{qL^2}{2}-M_s$ au sens antihoraire de la slide. $w(L)=-\dfrac{qL^4(3EI+k_RL)}{24EI\,(EI+k_RL)}$.
Limites : $k_R\to0$ : $M_s=0$, console libre ($w(L)=-qL^4/8EI$). $k_R\to\infty$ : $M_s=qL^2/6$, $w'(L)=0$, $w(L)=-qL^4/(24EI)$ : bout guidé (rotation bloquée, translation libre), pas appui : $R_A=qL$ encore.

### Intégration directe (S9a, p. 18-20 et séries 9a.2, 9a.4, 9b.2)
Plan : écrire $M(x)$ par la méthode des sections **en fonction du redondant**, intégrer deux fois, déterminer les constantes avec les conditions aux limites et la continuité, puis imposer la compatibilité.
1. $V(x)$ puis $M(x)=\int V\,dx$ par tronçon (chaque force ponctuelle ou support = un saut dans $V$, une cassure dans $M$ ; $M$ continu s'il n'y a pas de couple appliqué).
2. $w'=\frac1{EI}\int M\,dx+C_1$, $w=\int w'\,dx+C_2$ par tronçon : $2$ constantes par tronçon, fixées par $w$ et $w'$ continus aux jonctions et par les appuis.
3. Écrire la compatibilité, résoudre.

**Quand c'est plus rapide** : (i) pas de table pour la configuration (appuis intermédiaires multiples sans choisir de redondant qui libère un cas tabulé) ; (ii) on ne veut que $M(x)$ ou une réaction, pas $w(x)$ ; (iii) la compatibilité est imposée par des données du problème (9a.4 : $M_B$ donné). **Quand c'est plus long** : dès qu'il y a plus de 2 tronçons ou une flèche complète à donner : la superposition avec les tables (9a.2 « plus facile », « méthode ii : plus long »).

### Utiliser la symétrie (S9a, p. 14 ; série 9a.4 p. 15, 18)
- Charge et appuis symétriques $\Rightarrow$ réactions symétriques ($R_A=R_C$ pour 3 appuis, p. 15 de 9a.4), et $w'=0$ au centre : on peut ne traiter qu'une moitié (la constante $w'(0)$ de 9a.4 vient de $w'(L)=0$ par symétrie).
- Charge **antisymétrique** (S2) : $w=0$ au centre, $M$ antisymétrique.
- La symétrie réduit les équations, mais **pas** le nombre de redondants (quiz p. 14).

### Contraintes dans la poutre hyperstatique (S9a, p. 28-31 ; exams 2022 Q2c, 2025 Q2e, quiz Q4)
Une fois $M(x)$ connu :
$$\sigma_x=-\frac{M(x)}{I_{z,y_0}}(y-y_0)\qquad\text{(composite : }\sigma_x=-\frac{E(y)M(x)}{\langle EI_{z,y_0}\rangle}(y-y_0)\text{)}$$
- **Où est le max** ? Dans la section de $|M|$ max (pas forcément à l'encastrement : comparer $M$ à chaque appui et au max dans les travées), et pour une section non symétrique à la fibre la plus éloignée de $y_0$ (composite : à chaque fibre extrême **et** aux interfaces, car $\sigma=E\varepsilon$ saute de $E_1$ à $E_2$).
- $M>0$ : fibres du bas tendues, fibres du haut comprimées.
- Si $M(x_0)=0$ alors $\sigma_x(x_0,y)=0$ pour tout $y$ (quiz Q4).
- Détail de la section composite : [[10_Charges_Axiales_Poutres_Composites]].

### Poutres couplées (S9a, p. 48 ; séries 9b.1, 9b.2)
- **Poutre sur un élément élastique** : la poutre FD (barre) joue le rôle de ressort $k=E_RA_R/L_3$ (9b.2). La poutre du dessous (console) joue celui de ressort $k_{cant}=3E_1I_1/L_1^3$.
- **Poutres croisées** (9b.1) : même flèche au point de contact : $\delta_{AB}(L_{AB}/2)=\delta_{CD}(L_{CD}/2)$.

## Méthodes

> [!abstract] 1. Recette valable pour toute question de poutre hyperstatique (9a.1-9a.4, 9b.1-9b.3, exam 2022 Q2b, exam 2025 Q2c-d, quiz Q2, Q4)
> 1. **Corps libre.** Dessiner la poutre isolée avec **toutes** les réactions (y compris $H$ si une charge a une composante en $x$) et les charges.
> 2. **Compter** : $N_{red}=$ inconnues $-$ équations (3, ou 2 si charges verticales et on retire $H$). Écrire « indéterminé de degré $N_{red}$ ». Si $N_{red}=0$, la statique suffit : arrêter.
> 3. **Choisir** $N_{red}$ redondants parmi les réactions, de façon que la poutre libérée soit une poutre **tabulée** (encastrée-libre ou appui-appui) et **stable**. Réflexe : appui simple intermédiaire ou d'extrémité $\to$ $R$ ; encastrement $\to$ $M$ (+ $R$ si on le supprime tout à fait).
> 4. **Libérer** : supprimer les supports correspondants ; chaque redondant devient une charge **inconnue**, appliquée dans le sens où le support pousse.
> 5. **Tableau des flèches** : un sous-système par charge ou par redondant, flèche donnée par les tables (ne pas oublier : $w(x)$ par morceaux si la charge est ponctuelle).
> 6. **Compatibilité** : force $\to$ $w_{tot}=0$ au point, moment $\to$ $w'_{tot}=0$ ; support rigide $=0$, tassement $=\delta$, ressort $w_{tot}=-R/k$, spirale $w'_{tot}=-M_s/k_R$.
> 7. **Résoudre** pour les redondants, **analytiquement d'abord** (aucun point pour un résultat purement numérique).
> 8. **Autres réactions** par $\sum F_y=0$ et $\sum M=0$ en fonction des redondants connus.
> 9. $w(x)=\sum w_i(x)$ par intervalle. **Contrôles** : $w=0$ aux appuis rigides, $w(0)=w'(0)=0$ à l'encastrement, continuité de $w$ et $w'$.
> 10. $M(x)=EI\,w''(x)$ (ou par la méthode des sections avec les réactions finales), $V=M'$ ; zéros de $V$ $\to$ extrema de $M$ ; diagramme.
> 11. $\sigma_x$ à la section critique (voir ci-dessus, [[10_Charges_Axiales_Poutres_Composites]] pour le composite).

> [!abstract] 2. Compter les redondants (QCM)
> 1. Compter les réactions inconnues de **chaque** support.
> 2. Y a-t-il une charge avec composante en $x$ (oblique, axiale) ? Oui : $H$ compte, 3 équations. Non : 2 équations, sans $H$.
> 3. $N_{red}$ = inconnues $-$ équations. 0 $\Rightarrow$ déterminé.
> 4. La symétrie **ne** change **pas** $N_{red}$.

> [!abstract] 3. Support élastique (E1, E2, 9a.1-9a.4, 9b.2)
> 1. Traiter la force du ressort $R$ (ou le moment $M_s$ de la spirale) comme un redondant.
> 2. Calculer $w_{charge}$ et $w_{R}$ au point d'attache.
> 3. Compatibilité : $R=-k\,w_{tot}$ (spirale : $M_s=-k_Rw'_{tot}$).
> 4. Résoudre ; **limites** $k\to0$ (pas de support) et $k\to\infty$ (support rigide).
> 5. Contrôle rapide : $R=R_{rig}\,k/(k+k_p)$.

> [!abstract] 4. Trouver $k$ pour obtenir une réaction ou un moment imposé (9a.4)
> Exprimer l'inconnue visée (par ex. $M_B$) **en fonction de $R$** par la statique ou le diagramme de $M$ ; en déduire $R$ ; calculer $w$ au point ; $k=-R/w$. L'inversion de $R=-kw$ donne un $k$ positif (ressort qui pousse vers le haut quand $w<0$).

> [!abstract] 5. Poutre à plusieurs travées et plusieurs redondants (S3, 9b.3)
> 1. Pour **un redondant par appui intermédiaire** : utiliser les tables d'une console (encastrée-libre) avec $w(x_i)=0$ à chaque appui.
> 2. Pour les redondants $R$ et $M$ à la fois : choisir ceux qui laissent une poutre tabulée (table G-1 console ; G-2 pivot-appui).
> 3. Résoudre le système linéaire ; revérifier avec $\sum F_y$ et $\sum M$ **non utilisées**.

## Exemples

> [!example] Série 9a.1 — Poutre avec deux ressorts, charge répartie et force horizontale (p. 1-2)
> Poutre encastrée à gauche, ressorts $k_1$ en A (au milieu de la charge $q$) et $k_2$ en B (extrémité), un bloc rigide en B reçoit une force horizontale $F$ à gauche. **Sans calcul**.
> i) Corps libre : $M$, $F_x$, $F_y$ à l'encastrement, $F_{R1}$ en A, $F_{R2}$ en B : 5 inconnues.
> ii) 3 équations, donc $N_{red}=5-3=2$.
> iii) Redondants : $F_{R1}$ et $F_{R2}$ (les deux ressorts).
> iv) Systèmes isostatiques : (1) encastrée avec $q$ et $F$ $\to w_1$ ; (2) encastrée avec $F_{R1}$ en A $\to w_2$ ; (3) encastrée avec $F_{R2}$ en B $\to w_3$ ; $w=w_1+w_2+w_3$.
> v) Compatibilités : $F_{R1}=-k_1w(A)$, $F_{R2}=-k_2w(B)$.
> Remarque : $F$ est horizontale, appliquée au sommet du bloc : elle crée de la traction axiale et un moment de flexion $F\cdot h$ en B ; elle ne change pas le nombre de redondants.

> [!example] Série 9a.2 — Console + ressort au milieu, $F_0$ en bout (p. 3-12)
> Poutre carrée de côté $t=0.1L$, encastrée en A, charge $F_0$ vers le bas en C ($x=L$), ressort $k=2Et^2/L$ en B ($x=L/2$). Chercher réactions, $V(x)$, $M(x)$, $w'(x)$, $w(x)$. Indice $(L/t)^2\gg1$.
> **Étape 1.** $N_{red}=1$ ; choisir $F_R$ (la compatibilité $F_R=-kw(L/2)$ le demande : le choix $M_A$ ne s'écrit pas avec $w(L/2)$).
> **Étape 2.** $w_1(x)=-\dfrac{F_0x^2}{6EI}(3L-x)$ ; $w_2(x)=\dfrac{F_Rx^2}{6EI}\left(\dfrac{3L}2-x\right)$ ($x\le L/2$), $\dfrac{F_RL^2}{24EI}\left(3x-\dfrac L2\right)$ ($x\ge L/2$).
> **Étape 3.** $w(L/2)=\dfrac{L^3}{24EI}\left(F_R-\dfrac52F_0\right)=-\dfrac{F_R}{k}$ donne
> $$\boxed{F_R=\frac52F_0\cdot\frac1{1+\dfrac{24EI}{kL^3}}}\ \xrightarrow{EI=Et^4/12,\ k=2Et^2/L}\ \frac52F_0\,\frac1{1+(t/L)^2}\approx\frac52F_0$$
> Exact $F_R=\dfrac{250}{101}F_0=2.475F_0$ ($t=0.1L$), écart 1 %. Limites : $k\to\infty$ $\Rightarrow\dfrac52F_0$ ; $k\to0$ $\Rightarrow0$.
> **Étape 4 (statique).** $R_A+F_R=F_0$ $\Rightarrow R_A\approx-\dfrac32F_0$ (vers le bas) ; moment en A : $M(0)\approx+\dfrac{F_0L}{4}$ (fibres du bas tendues, la console descend sous $F_0$ mais le ressort pousse).
> **Étape 5.** $V=-\dfrac32F_0$ sur AB, $V=+F_0$ sur BC (saut $+\dfrac52F_0$ en B, la réaction du ressort).
> $$M(x)=\frac{F_0L}{4}-\frac32F_0x\ (0\le x\le L/2),\qquad M(x)=F_0(x-L)\ (L/2\le x\le L)$$
> ```
> M(x) (>0 vers le haut)
>  F0L/4 |*
>        |  *
>     0  |----+*--------------+--*--> x
>        |  L/6  *          .      L
>  -F0L/2|        *.   (en L/2)
> ```
> Valeurs : $M(0)=F_0L/4$, nul en $x=L/6$, minimum $-F_0L/2$ en B, nul en C.
> $$w(x)\approx\begin{cases}\dfrac{F_0}{4EI}x^2\left(\dfrac L2-x\right)&x<L/2\\[4pt]\dfrac{F_0}{2EI}\left(-\dfrac{5L^3}{48}+\dfrac58L^2x-Lx^2+\dfrac{x^3}3\right)&x>L/2\end{cases}$$
> $w'(x)\approx\dfrac{F_0}{4EI}(-3x^2+xL)$ pour $x<L/2$. $w(L)=-\dfrac{7F_0L^3}{96EI}$ (flèche en C, résultat de la poutre libre : $-F_0L^3/3EI$, divisée par 4.6 grâce au ressort).
> **Deuxième méthode (sections, plus longue, p. 7-12)** : $R_A+R_s=F_0$, $M_A+R_sL/2-F_0L=0$ ; intégrer $M_z=-M_A+R_Ax$, puis $w'$, $w$ ; $R_s=-kw(L/2)$ redonne le même $\dfrac52F_0$.

> [!warning] Erreur dans la correction 9a.2
> - p. 6 (manuscrit, encadré de $w(x)$ pour $x\ge L/2$) : « $\dfrac{F_0}{2EI}\left(\dfrac{x^3}3-Lx^2+\dfrac{5Lx}8-\dfrac{5L^3}{48}\right)$ ». Le terme $5Lx/8$ n'a pas la dimension d'une longueur$^3$ : c'est $5L^2x/8$ (version imprimée p. 12 et calcul sympy).

> [!example] Série 9a.3 — Question conceptuelle (p. 13)
> « Que changeriez-vous si le ressort était remplacé par une poutre déformable (ou une barre verticale) ? » Presque rien : le système reste indéterminé et on résout la force de réaction. Poutre/barre de support : $R_{bar}=k\,w(L/2)=\dfrac{AE}{l}w(L/2)$ (barre d'aire $A$, module $E$, longueur $l$). **Mais** une poutre verticale (droite de la figure 9a.3) fléchit aussi et ajoute un **moment** sur la poutre horizontale : on a alors une force de rappel $R_{bar}$ **et** un moment de rappel $M_{bar}$, soit deux indéterminés.

> [!example] Série 9a.4 — Poutre sur 3 appuis dont un ressort, $q$ (p. 14-20)
> Poutre de longueur $2L$ ($L=1$ m), appui simple en A, rouleau en C, ressort $k$ en B (milieu), $q$ uniforme. Quel $k$ donne $M_B=-qL^2/10$ ?
> **Statique** : $R_A+R_C+R_s=2qL$ ; $\sum M_A=0$ : $R_sL+2LR_C-\dfrac{q(2L)^2}{2}=0$, soit $R_s+2R_C=2qL$. Donc $R_A=R_C$ (aussi par symétrie). Une inconnue $R_s$, un redondant.
> **Chercher $R_s$ à partir de $M_B$** (méthode des sections ou différentielle) : $M(x=L)=R_AL-\dfrac{qL^2}2=-\dfrac{qL^2}{10}\Rightarrow R_A=\dfrac25qL$, d'où
> $$R_s=2qL-2R_C=\frac65qL$$
> **Flèche en B** (A à B, tables, $2L$ de longueur totale, $q$ plus $R_s$ au milieu) :
> $$w(L)=-\frac{5qL^4}{24EI}+\frac{R_s}{48EI}\,8L^3\Big|_{R_s=6qL/5}=-\frac{qL^4}{120EI},\qquad\text{par intégration : }w'(0)=-\frac{qL^3}{30EI}$$
> **Compatibilité** $R_s=-kw(L)$ :
> $$\boxed{k=\frac{6qL/5}{qL^4/(120EI)}=144\,\frac{EI}{L^3}}$$
> Les deux méthodes donnent la même valeur (p. 19-20).
> Formule générale (Complément, vérifiée) : $R_s=\dfrac{5qL^4k}{4(6EI+kL^3)}$, $M_B=\dfrac{qL^2(24EI-kL^3)}{8(6EI+kL^3)}$. $k\to0$ : $M_B=qL^2/2$ (poutre $2L$ sur 2 appuis) ; $k\to\infty$ : $M_B=-qL^2/8$, $R_s=5qL/4$ (deux travées appui-encastré), $R_A=3qL/8$ ; $M_B=0$ pour $k=24EI/L^3$.
> **Diagramme** avec $k=144EI/L^3$ : $R_A=R_C=\dfrac25qL$, $R_s=\dfrac65qL$. $M=\dfrac25qLx-\dfrac{qx^2}2$ sur AB ; $V=0$ en $x=2L/5$ où $M_{max}=\dfrac{2}{25}qL^2=0.08qL^2$ ; $M=0$ en $x=4L/5$ ; $M(L)=-0.1qL^2$ ; symétrique sur BC.
> ```
> M(x) (>0 vers le haut), 3 appuis A, B, C
>  0.08qL^2     *                *
>            *     *          *     *
>   0 ---*---------+---*----+-----------*---> x
>       A       0.8L  | B  1.2L         C
>                     -0.1qL^2
> ```

> [!example] Série 9b.1 — Poutres croisées (p. 1-2)
> Deux poutres AB (longueur $L_{AB}$, épaisseur $t_{AB}$) et CD ($L_{CD}$, $t_{CD}$), même largeur, même matériau, appui simple à leurs bouts, se touchent en leur milieu où agit $P$. Quel rapport $t_{AB}/t_{CD}$ pour que les 4 réactions soient égales ?
> Quatre réactions égales $\Rightarrow$ chaque poutre porte $P/2$ ($R=P/4$ à chaque bout). Flèches au milieu égales (contact) : $\dfrac{(P/2)L_{AB}^3}{48EI_{AB}}=\dfrac{(P/2)L_{CD}^3}{48EI_{CD}}$ $\Rightarrow\dfrac{L_{AB}^3}{I_{AB}}=\dfrac{L_{CD}^3}{I_{CD}}$. Avec $I\propto t^3$ :
> $$\boxed{\frac{t_{AB}}{t_{CD}}=\frac{L_{AB}}{L_{CD}}}$$
> (Complément) Cas général : la poutre CD prend la force $\dfrac{I_{CD}L_{AB}^3}{I_{AB}L_{CD}^3+I_{CD}L_{AB}^3}P$ : la poutre la plus **raide** ($I/L^3$ grand) en prend plus.

> [!example] Série 9b.2 — Console CE soutenue par une barre FD (p. 3-8)
> Poutre CE ($E_P,I_P,A_P$) encastrée en C, libre en E, charge $q$ sur $L_1+L_2$ ; barre FD ($E_R,A_R$, longueur $L_3$) joue le ressort en D ($x=L_1$). Flèche en D ?
> $k=\dfrac{E_RA_R}{L_3}$ ; la barre est tendue : elle tire la poutre vers le haut avec $R$ ; $w_D=-R/k$.
> **Superposition** : (1) $q$ seule, console : $w_1(L_1)=-\dfrac{qL_1^2}{24E_PI_P}\left[6(L_1+L_2)^2-4(L_1+L_2)L_1+L_1^2\right]$ ; (2) $R$ en D : $w_2(L_1)=\dfrac{RL_1^3}{3E_PI_P}$. Somme :
> $$w_D=-\frac{qL_1^2}{24E_PI_P}\left(3L_1^2+8L_1L_2+6L_2^2\right)+\frac{RL_1^3}{3E_PI_P}$$
> Compatibilité $w_D=-R/k$ donne
> $$R=\frac{q\,L_1^2\left(3L_1^2+8L_1L_2+6L_2^2\right)}{8\,E_PI_P}\Big/\left(\frac{L_3}{E_RA_R}+\frac{L_1^3}{3E_PI_P}\right)$$
> $$\boxed{w_D=-\frac{q\,L_3\,L_1^2\left(3L_1^2+8L_1L_2+6L_2^2\right)}{8\left(3L_3E_PI_P+E_RA_RL_1^3\right)}}$$
> Limites : barre rigide $A_RE_R\to\infty$ : $w_D\to0$ ; barre molle $A_RE_R\to0$ : $w_D\to-\dfrac{qL_1^2(3L_1^2+8L_1L_2+6L_2^2)}{24E_PI_P}$ (console libre). Cas $L_2=0$ : $R=\dfrac{3qL_1^4k}{8(3E_PI_P+kL_1^3)}$ (E1).
> **Par intégration (p. 6-8)** : $R_C=q(L_1+L_2)-R$, $M_C=\dfrac{q(L_1+L_2)^2}{2}-RL_1$. $M_1(x)=R_Cx-\dfrac{qx^2}2-M_C$ pour $x\le L_1$ ; $M_2(x)=(R_C+R)x-RL_1-\dfrac{qx^2}{2}-M_C$ pour $x\ge L_1$. Intégrer $M_1$ avec $w(0)=w'(0)=0$ jusqu'à $L_1$ : même $w_D$.

> [!example] Série 9b.3 — Encastrée + appuis en $L/2$ et $L$, charge $q$ (p. 9-12)
> 4 inconnues ($M_A,R_A,R_B,R_C$), 2 équations $\Rightarrow$ 2 redondants. **Le choix est la clé** : on veut des cas tabulés. Possibilités : ($M_A,R_A$), ($M_A,R_C$), ($R_A,R_B$), ($R_A,R_C$) : il faudrait intégrer ; **($M_A,R_B$)** : pivot à gauche et appui à droite (table G-2) ; **($R_B,R_C$)** : console, table G-1.
> **Cas 1 : redondants $M_A,R_B$.** Sous-systèmes appui-appui de longueur $L$ : (a) $q$, (b) $M_A$, (c) $R_B$ au milieu. Attention aux signes (dans les tables, $M_0$ et $P$ sont dans le sens opposé à $M_A$, $R_B$). Compatibilité : $w'(0)=0$, $w(L/2)=0$.
> $$\begin{cases}-\dfrac{qL^3}{24EI}+\dfrac{M_AL}{3EI}+\dfrac{R_BL^2}{16EI}=0\\[4pt]-\dfrac{5qL^4}{384EI}+\dfrac{M_AL^2}{16EI}+\dfrac{R_BL^3}{48EI}=0\end{cases}$$
> $$\Rightarrow\ M_A=\frac{qL^2}{56},\quad R_B=\frac{4qL}7$$
> Statique : $R_C=\dfrac{11qL}{56}$, $R_A=qL-R_B-R_C=\dfrac{13qL}{56}$.
> **Cas 2 : redondants $R_B,R_C$.** Console (encastrée en A) avec $q$, $R_B$ en $L/2$, $R_C$ en $L$ ; $w(L/2)=0$, $w(L)=0$ :
> $$-\frac{17qL}{4}\cdot\frac14+R_B+\frac52R_C=0,\qquad-\frac{3qL}4+\frac58R_B+2R_C=0$$
> $\Rightarrow R_C=\dfrac{11qL}{56}$, $R_B=\dfrac{4qL}7$, puis $M_A=\dfrac{qL^2}{56}$, $R_A=\dfrac{13qL}{56}$. Même résultat.
> **Moments** (calculés) : $M_1=-\dfrac{qL^2}{56}+\dfrac{13qLx}{56}-\dfrac{qx^2}2$ sur AB ; $M_2=-\dfrac{17qL^2}{56}+\dfrac{45qLx}{56}-\dfrac{qx^2}2$ sur BC. Valeurs : $M(0)=-\dfrac{qL^2}{56}$ (hogging), maximum positif en $x=\dfrac{13L}{56}$ ($\dfrac{57}{6272}qL^2\approx0.0091qL^2$), $M(L/2)=-\dfrac{3qL^2}{112}$ (le minimum local), maximum positif en $x=\dfrac{45L}{56}$ ($\dfrac{121}{6272}qL^2\approx0.0193qL^2$), $M(L)=0$.
> ```
> M(x) (>0 vers le haut)
>   0.019qL^2             *  *
>   0.009   *  *                  *
>    0 --*-------*-----+-----*----------*--> x
>   -L^2q/56         L/2      
>                  -3qL^2/112 (en L/2)
> ```

> [!example] Examen 2022 Q2b-c — Console + appui en $4L/5$, force $f$ vers le haut (p. 3-6)
> Poutre composite (deux matériaux $E_1$, $E_2=2E_1$, section en losange, $y_0=\dfrac{8a}9$ depuis le bas) encastrée en A, appui en B ($x=4L/5$) bloquant $w$ ; charge répartie **$f$ vers le haut** sur $L$. Rigidité $\langle EI_{z,y_0}\rangle$ donnée.
> **Q2b (14 pts).** Inconnues : $A_x,A_y,M_A,B_y$ = 4 ; équations : 3 ; **indéterminé de degré 1**. Redondant : $B_y$ (appui B, flèche nulle). Sous-systèmes : (1) console avec $f$ ; (2) console avec $B_y$ à $a=4L/5$ (en tables : $B_y$ vers le **bas**, car $f$ pousse la poutre vers le haut et l'appui retient).
> $$w_1(x)=\frac{fx^2}{24\langle EI\rangle}\left(6L^2-4Lx+x^2\right),\quad w_2(x)=\begin{cases}-\dfrac{B_yx^2}{6\langle EI\rangle}\left(\dfrac{12L}5-x\right),&0\le x\le\dfrac{4L}5\\[4pt]-\dfrac{8B_yL^2}{75\langle EI\rangle}\left(3x-\dfrac{4L}5\right),&\dfrac{4L}5<x\le L\end{cases}$$
> Compatibilité $w(4L/5)=0$ :
> $$\frac{172\,fL^4}{1875\langle EI\rangle}-\frac{64\,B_yL^3}{375\langle EI\rangle}=0\ \Rightarrow\ \boxed{B_y=\frac{43}{80}fL}$$
> $$w(x)=\begin{cases}\dfrac{fx^2\left(84L^2-185Lx+100x^2\right)}{2400\langle EI\rangle},&0\le x\le\dfrac{4L}5\\[8pt]\dfrac{fx^2}{24\langle EI\rangle}\left(6L^2-4Lx+x^2\right)\ \boldsymbol{-}\ \dfrac{43fL^3}{3750\langle EI\rangle}(15x-4L),&\dfrac{4L}5<x\le L\end{cases}$$
> Contrôles : $w(4L/5)=0$ des deux côtés ; $w(L)=-\dfrac{17fL^4}{15000\langle EI\rangle}$ (le bout redescend un peu).
> **Q2c (9 pts).** Réactions (statique) : $A_x=0$, $A_y=B_y-fL=-\dfrac{37fL}{80}$, $M_A=\dfrac{fL^2}2-\dfrac{4L}5B_y=\dfrac{7fL^2}{100}$ (en $A$, $M(0)=+M_A$ : fibres du bas tendues).
> $M(x)=\dfrac{7fL^2}{100}-\dfrac{37fLx}{80}+\dfrac{fx^2}2$ pour $x\le\dfrac{4L}5$ ; $M(x)=\dfrac f2(L-x)^2$ ensuite. Valeurs : $M(0)=0.07fL^2$, minimum $-\dfrac{473}{12800}fL^2\approx-0.037fL^2$ en $x=\dfrac{37L}{80}$, zéros en $0.191L$ et $0.734L$, $M(4L/5)=\dfrac{fL^2}{50}$.
> ```
> M(x) (>0 vers le haut)
>  0.07fL^2 *                                  
>            *  .                              
>    0 ------+---*-------*------+--*----> x
>         0.19L   0.46L   0.73L  4L/5  L
>             -0.037fL^2 (x=0.46L)
> ```
> Contrainte à l'encastrement ($M=M_A$, section pure flexion) :
> $$\sigma_x(y)=-\frac{E(y)\,M_A}{\langle EI_{z,y_0}\rangle}\,(y-y_0)=\begin{cases}-\dfrac{7E_1fL^2}{50\langle EI\rangle}\left(y-\dfrac{8a}9\right)&0\le y<a\ (E_2)\\[4pt]-\dfrac{7E_1fL^2}{100\langle EI\rangle}\left(y-\dfrac{8a}9\right)&a<y\le2a\ (E_1)\end{cases}$$
> En $y=0$ : $\sigma=+\dfrac{28\,E_1fL^2a}{225\langle EI\rangle}$ ; en $y=2a$ : $\sigma=-\dfrac{7\,E_1fL^2a}{90\langle EI\rangle}$. Le maximum en valeur absolue est
> $$\boxed{\lvert\sigma_x\rvert_{max}=\frac{28\,E_1\,a\,f\,L^2}{225\,\langle EI_{z,y_0}\rangle}\ \text{en }y=0}$$
> **en traction** : $M_A>0$ tend les fibres du bas ($y<y_0$), et $\sigma>0$ en $y<y_0$.

> [!warning] Erreur dans la correction 2022 (p. 6)
> La deuxième ligne de $w(x)$ (intervalle $4L/5<x\le L$) s'écrit « $\dfrac{fx^2}{24\langle EI\rangle}(6L^2-4Lx+x^2)+\dfrac{43fL^3}{3750\langle EI\rangle}(15x-4L)$ ». Le terme en $43fL^3$ doit avoir un **signe moins**, comme sur p. 5 ($-\dfrac{43fL^3}{750\langle EI\rangle}(3x-\tfrac{4L}5)$, et $750\cdot5=3750$, $3x-\tfrac{4L}5=\tfrac{15x-4L}{5}$). Vérifié sympy : avec « $-$ » $w(4L/5)=0$ ; avec « $+$ » il vaut $\dfrac{344fL^4}{1875\langle EI\rangle}\neq0$.

> [!example] Examen 2025 Q2c-e — 3 appuis, moments $M_0$ aux deux bouts (p. 2-4 solution)
> Poutre ABC, longueur $L$, appui simple en A, B (milieu) et C, **couple $M_0$ appliqué à chaque extrémité** (A et C), rigidité $\langle EI\rangle$ ($\langle EI_{z,y_0}\rangle=\dfrac{Ea^4}{6}$ d'après la solution, (donnée reconstituée)).
> **Q2c.** Pas de force en $x$. 3 réactions $R_A,R_B,R_C$, **2 équations** ($\sum F_y$, $\sum M$) : **indéterminé du premier degré**.
> **Q2d.** Redondant $R_B$. (1) appui-appui avec $M_0$ à chaque bout (sans B) : $w_1(x)=-\dfrac{M_0x(L-x)}{2\langle EI\rangle}$, $w_1(L/2)=-\dfrac{M_0L^2}{8\langle EI\rangle}$. (2) appui-appui avec $R_B$ au milieu (vers le haut) : $w_2(x)=\dfrac{R_Bx}{48\langle EI\rangle}(3L^2-4x^2)$ pour $x\le L/2$, $w_2(L/2)=\dfrac{R_BL^3}{48\langle EI\rangle}$.
> Compatibilité $w(L/2)=0$ : $-\dfrac{M_0L^2}8+\dfrac{R_BL^3}{48}=0\ \Rightarrow\ R_B=\dfrac{6M_0}{L}$. Statique : $R_A=R_C=-\dfrac{3M_0}{L}$ (vers le bas).
> $$w(x)=-\frac{M_0\,x\,(L-2x)^2}{8L\langle EI\rangle}\ (0\le x\le L/2),\qquad w(x)=\frac{M_0\,(x-L)(L-2x)^2}{8L\langle EI\rangle}\ (L/2\le x\le L)$$
> Contrôles : $w(0)=w(L/2)=w(L)=0$ ; $w'(0)=-\dfrac{M_0L}{8\langle EI\rangle}$ ; $w'(L/2)=0$ ; minimum $-\dfrac{M_0L^2}{108\langle EI\rangle}$ en $x=\dfrac L6$.
> **Q2e.** $M(x)=\langle EI\rangle w''$ :
> $$M(x)=M_0\left(1-\frac{3x}{L}\right)\ (0\le x\le L/2),\qquad M(x)=M_0\left(\frac{3x}L-2\right)\ (L/2\le x\le L)$$
> ```
> M(x) (>0 vers le haut)
>   M0 *                       *
>        *                   *
>   0 ----+---*-------*-----+---> x
>          L/3  \     /  2L/3
>                *   *
>                 -M0/2 (B)
> ```
> $M(0)=M(L)=M_0$, $M(L/2)=-M_0/2$, zéros en $L/3$ et $2L/3$. Symétrique : $w$ et $M$ symétriques par rapport à $L/2$.
> **Contrainte (Q2f, voir note 10)** : max en $x=0$ où $\lvert M\rvert=M_0$ (en $B$ seulement $M_0/2$). $\sigma_x=-\dfrac{E(y)M(x)}{\langle EI\rangle}y$, $y_0=0$ par symétrie. Max dans la couche rigide en $y=\pm a/2$ : $\lvert\sigma_{max}\rvert=\dfrac{M_0\,(a/2)\,E}{Ea^4/6}=\dfrac{3M_0}{a^3}$ ; $\sigma(y=\pm3a/2)=\mp\dfrac{9M_0}{26a^3}$ dans les couches externes plus molles ($E_2=E/26$, reconstitué). [[10_Charges_Axiales_Poutres_Composites]].

> [!warning] Erreur dans la correction 2025 (p. 3)
> La slide écrit « $\sum M_B=0\Rightarrow R_A=R_B$ » puis « $R_A=R_B=-3M_0/L$ ». C'est **$R_A=R_C=-3M_0/L$** (la solution trouve $R_B=6M_0/L$ juste avant, donc $R_B\neq R_A$). Vérifié : $-\tfrac{3M_0}{L}+\tfrac{6M_0}{L}-\tfrac{3M_0}{L}=0$.

> [!example] Quiz Q2 — Poutre ABC, deux forces $F$ en $L/4$ et $3L/4$ (p. 4-7)
> Poutre de longueur $L$, appuis simples A, B (milieu), C ; $F$ vers le bas en $x=L/4$ et $x=3L/4$. Réactions et flèche sur AB.
> 3 inconnues, 2 équations $\Rightarrow$ **1 redondant**. Choix : $R_B$. $\sum M_B$ : $R_A=R_C$.
> (1) sans B : $w_B^{(1)}=-\dfrac{Fa(3L^2-4a^2)}{24EI}$ avec $a=L/4$ : $w_B^{(1)}=-\dfrac{11FL^3}{384EI}$. (2) $R_B$ seule : $w_B^{(2)}=+\dfrac{R_BL^3}{48EI}$.
> $$w_B=0\Rightarrow\boxed{R_B=\frac{11}8F},\qquad R_A=R_C=\frac{2F-R_B}{2}=\boxed{\frac5{16}F}$$
> $$w(x)=\begin{cases}\dfrac{F\,x\,(20x^2-3L^2)}{384EI},&0\le x\le L/4\\[4pt]-\dfrac{F\,(L-2x)^2(11x-L)}{384EI},&L/4\le x\le L/2\end{cases}$$
> (p. 7 : $w(L/4)=-\dfrac{7FL^3}{6144EI}$.) Moment : $M(x)=\dfrac5{16}Fx$ pour $x\le L/4$ ; $M(x)=\dfrac{F(4L-11x)}{16}$ pour $L/4\le x\le L/2$. $M(L/4)=\dfrac{5FL}{64}$, $M(L/2)=-\dfrac{3FL}{32}$.

> [!example] Quiz Q4 — Même poutre, contrainte normale en $x=4L/11$ (p. 10-11)
> Montrer qu'en $x=4L/11$ il n'y a aucune contrainte normale due à la flexion.
> $x=4L/11\approx0.364L$ est dans la zone $L/4\le x\le L/2$ (zone 2). Méthode différentielle : $w\to w''\to M_z\to\sigma_x$.
> $$w=\frac{F}{384EI}\left(-44x^3+48Lx^2-15L^2x+L^3\right),\quad w''=\frac{F}{384EI}\left(-264x+96L\right)=\frac{F(4L-11x)}{16EI}$$
> $$M_z(x)=EI\,w''=\frac{F(4L-11x)}{16}\ \Rightarrow\ M_z\!\left(\frac{4L}{11}\right)=0\ \Rightarrow\ \sigma_x=-\frac{M_zy}{I_z}=0\ \ \forall y$$
> ```
> M(x) sur AB (>0 vers le haut)
>  5FL/64 .   *
>         *       *
>   0 ----+---------*---+-------> x
>        L/4      4L/11  L/2
>                       -3FL/32
> ```
> Le diagramme sur $[0,L/2]$ : $0\to5FL/64$ (en $L/4$) $\to0$ (en $4L/11$) $\to-3FL/32$ (en $L/2$). Zéro en $4L/11$ et $7L/11$.

> [!example] Récapitulatif — Résultats classiques (calculés, Complément)
> | Poutre | Réactions | $M$ remarquable |
> |---|---|---|
> | Encastrée-appui, $q$ (S1) | $R_B=\dfrac{3qL}8$, $R_A=\dfrac{5qL}8$, $M_A=\dfrac{qL^2}8$ | $M_{max}^+=\dfrac{9qL^2}{128}$ ; $w_{max}\approx\dfrac{qL^4}{185EI}$ à $0.578L$ |
> | Encastrée-appui, $F$ à $L/2$ | $R_B=\dfrac{5F}{16}$, $R_A=\dfrac{11F}{16}$, $M_A=\dfrac{3FL}{16}$ | $M(L/2)=\dfrac{5FL}{32}$, $w(L/2)=-\dfrac{7FL^3}{768EI}$ |
> | Encastrée-appui, $M_0$ antihoraire en B | $R_A=\dfrac{3M_0}{2L}$, $R_B=-\dfrac{3M_0}{2L}$ | $M(0)=-M_0/2$ |
> | Bi-encastrée, $q$ | $R=\dfrac{qL}2$, $M_A=M_B=\dfrac{qL^2}{12}$ | $M(L/2)=\dfrac{qL^2}{24}$, $w(L/2)=-\dfrac{qL^4}{384EI}$ |
> | Bi-encastrée, $F$ à $L/2$ | $R=\dfrac F2$, $M=\dfrac{FL}8$ | $M(L/2)=\dfrac{FL}8$, $w(L/2)=-\dfrac{FL^3}{192EI}$ |
> | 2 travées égales $L/2$, $q$ | $R_A=R_C=\dfrac{3qL}{16}$, $R_B=\dfrac{5qL}8$ | $M(L/2)=-\dfrac{qL^2}{32}$ |
> | Tassement $\delta$ vers le bas de B, bi-encastrée | $R=\dfrac{12EI\delta}{L^3}$, $M=\dfrac{6EI\delta}{L^2}$ | |
> | Tassement $\delta$ vers le bas de B, encastrée-appui | $R_B=-\dfrac{3EI\delta}{L^3}$ | |

## Réflexes QCM

**Proportionnalités** (mêmes charges, supports rigides, poutre homogène)

| Si... | Réactions | $M$ | $w$ |
|---|---|---|---|
| $EI\times2$ | **inchangées** | inchangé | $\div2$ |
| $q\times2$ (ou $F\times2$) | $\times2$ | $\times2$ | $\times2$ |
| $L\times2$, $q$ fixe | $\times2$ | $\times4$ | $\times16$ |
| tassement imposé $\delta$ | $\propto EI\delta/L^3$ | $\propto EI\delta/L^2$ | |

- Avec **support élastique** : $R=R_{rig}\,\dfrac{k}{k+k_p}$ **dépend** de $EI$ et $k$ (via $k_p\propto EI/L^3$). Pour $EI\times2$, $k$ fixe : $k_p\times2$ donc $R$ diminue.
- Ajouter un support : la flèche max **diminue**, les réactions se redistribuent, $\lvert M\rvert_{max}$ diminue en général.
- $R_B$ de S1 $=\dfrac{3qL}{8}$ (retenir : 3/8 pour le pivot, 5/8 pour l'encastrement).
- Pour $k\to0$ ou $k\to\infty$ le résultat doit se ramener à un cas **connu**. Un résultat qui ne le fait pas est faux.

**Questions clicker des slides**

> [!question] p. 10-11 : Pivot et rouleau, $q$ uniforme : déterminé ou combien de redondants ?
> Choix : A. déterminé ; B. 1 redondant ; C. 2 ; D. 3.
> **A.** 2 inconnues ($R_A,R_B$), 2 équations ($\sum F_y$, $\sum M_A$) ; avec $R_x$ : 3 inconnues, 3 équations. (53 % A, 44 % B.)

> [!question] p. 13-15 : Bi-encastrée sous $q$ : combien de redondants ?
> Choix : A. déterminé ; B. 1 ; C. 2 ; D. 3.
> **C : 2.** 4 inconnues ($M_A,R_A,M_B,R_B$), 2 équations. Pas de $H$ car charge verticale. Symétrie barrée (p. 14) ne change rien. (15 %, 25 %, 40 %, 20 %.)

> [!question] p. 16-17 : Encastrée avec deux rouleaux, force $F$ oblique
> Choix : A. déterminé ; B. 1 ; C. 2 ; D. 3.
> **C : 2.** Inconnues : $R_x$, $M$, $R_1$, $R_2$, $R_3$ = 5 ; 3 équations. (67 % C.)

> [!question] p. 25-26 : Quels dessins libèrent correctement la bi-encastrée (2 redondants enlevés) ?
> **E : tous** (réponse officielle ; voir la remarque sur le dessin 3 plus haut).

> [!question] Quiz Q2 (p. 4-7) : Poutre ABC avec 2 forces $F$ aux quarts : $R_B$ ?
> **$R_B=\dfrac{11F}{8}$**, $R_A=R_C=\dfrac{5F}{16}$. Piège : traiter AB et BC comme deux poutres indépendantes (chaque $F$ au milieu de sa travée) donne $R_B=F$, $R_A=F/2$ : faux, la poutre est continue sur B.

> [!question] Quiz Q4 (p. 10-11) : Contrainte normale due à la flexion en $x=4L/11$ ?
> **Nulle** : $M(4L/11)=0$, donc $\sigma_x=0$ pour tout $y$.

> [!question] Exam 2025 Q2c : Combien de redondants ? (3 appuis, couples aux bouts)
> **1** : 3 réactions, 2 équations. Choix naturel : $R_B$ (l'appui du milieu).

**Vrai / faux**
- Une poutre à 3 appuis simples sous charges verticales est indéterminée de degré 1 : **vrai**.
- La symétrie d'un problème réduit le nombre de redondants : **faux** (elle réduit le travail).
- Un redondant force $\to$ condition sur $w$ ; redondant moment $\to$ condition sur $w'$ : **vrai**.
- On peut choisir $H_A$ comme redondant d'une console avec rouleau : **faux** (mécanisme).
- Si le support est un ressort, $w$ est nulle au point d'appui : **faux** ($w=-R/k$).
- $k\to\infty$ pour un ressort redonne l'appui rigide : **vrai**.
- Dans la poutre hyperstatique, $M(x)$ se trouve par la statique seule : **faux** (il faut d'abord le redondant).
- Les réactions d'une poutre hyperstatique (supports rigides) dépendent de $EI$ : **faux** (uniquement du rapport des rigidités si plusieurs matériaux ou supports élastiques).
- La condition $w'(L)=0$ vient d'un encastrement ou d'une symétrie : **vrai**.
- Le moment $M(x)$ peut sauter : **vrai** si un couple est appliqué (saut de $\mp M_0$) ; sinon $M$ est continu.

**Contrôles rapides** (à faire avant de rendre)
1. $w=0$ aux appuis rigides ; $w=w'=0$ à l'encastrement ; $w'=0$ au centre si symétrique.
2. $\sum F_y=0$ et $\sum M=0$ avec les réactions finales.
3. $V$ saute de $+R$ à chaque appui ; $V=0$ là où $M$ est extrémal.
4. $M=0$ aux appuis simples d'extrémité et aux bouts libres.
5. Limites $k\to0$, $k\to\infty$, $L_2\to0$ (cas connu).

## À mettre sur le formulaire

- $N_{red}=$ inconnues $-$ équations (3, ou 2 sans $H$).
- Force $\to w_{tot}=0$ ; moment $\to w'_{tot}=0$ ; ressort : $R=-k\,w_{tot}$ ; spirale : $M_s=-k_Rw'_{tot}$.
- $k_{cable}=E_2A_2/L_2$ ; $k_{cant}=3EI/L^3$ ; barre $k=EA/L$.
- Console $q$ : $w(L)=-\dfrac{qL^4}{8EI}$, $w'(L)=-\dfrac{qL^3}{6EI}$ ; force : $-\dfrac{FL^3}{3EI}$, $-\dfrac{FL^2}{2EI}$ ; force en $a$ : $w=-\dfrac{Fx^2}{6EI}(3a-x)$ ($x\le a$), $-\dfrac{Fa^2}{6EI}(3x-a)$ ($x\ge a$) ; moment $M_0$ (ccw) : $\dfrac{M_0x^2}{2EI}$.
- Appui-appui $q$ : $w=-\dfrac{qx}{24EI}(L^3-2Lx^2+x^3)$, $w(L/2)=-\dfrac{5qL^4}{384EI}$ ; $F$ milieu : $-\dfrac{Fx}{48EI}(3L^2-4x^2)$.
- S1 : $R_B=\dfrac38qL$, $M_A=\dfrac18qL^2$, $w=\dfrac{qL^4}{8EI}\left(-\dfrac{\xi^2}{2}+\dfrac{5\xi^3}{6}-\dfrac{\xi^4}{3}\right)$.
- E1 : $F_{res}=\dfrac{3qL}{8}\dfrac{k}{k+3EI/L^3}$ ; E2 : $M_s=\dfrac{k_RqL^3}{6(EI+k_RL)}$.
- Général : $R=R_{rig}\dfrac{k}{k+k_p}$, $w=w_0\dfrac{k_p}{k+k_p}$.
- $M(x)=EI\,w''$, $V=M'$, $\sigma_x=-\dfrac{M\,(y-y_0)}{I}$ (composite : $-\dfrac{E(y)M}{\langle EI\rangle}(y-y_0)$).
- Bi-encastrée : $q$ : $M_{A}=\dfrac{qL^2}{12}$ ; $F$ milieu : $\dfrac{FL}8$.
- Croisées : $L_{AB}^3/I_{AB}=L_{CD}^3/I_{CD}$.

> [!warning] Pièges
> - Compter $H$ quand les charges sont verticales (donne 3 au lieu de 2 pour une bi-encastrée).
> - Croire que la symétrie réduit $N_{red}$.
> - Choisir un redondant dont la libération laisse un mécanisme ($H_A$ d'une console+rouleau, ou les deux appuis verticaux).
> - Condition $w=0$ pour un moment, $w'=0$ pour une force : inversés.
> - Mauvais signe du redondant : les tables de Gere-Goodno donnent $P$ vers le bas, mais $R_B$ s'applique vers le haut (changer le signe de $w_2$).
> - Compatibilité d'un ressort : $w_{tot}=-R/k$, **pas** $0$ ; ne pas oublier le moins.
> - Utiliser $w$ de la table seulement sur le bon **intervalle** (pas la même formule avant et après la charge ponctuelle).
> - Oublier la deuxième équation quand il y a **deux** redondants au même point ($R$ et $M$).
> - Donner un résultat purement numérique : zéro point à l'examen ; donner d'abord l'expression analytique.
> - Calculer $\sigma$ à l'encastrement uniquement : comparer $\lvert M\rvert$ dans **toutes** les sections critiques.
> - Composite : utiliser $I$ au lieu de $\langle EI\rangle$, ou oublier que $\sigma$ saute à l'interface.
> - $F_R=\frac52F_0$ en 9a.2 est une approximation $(t/L)^2\ll1$ ; l'exact est $\dfrac{250}{101}F_0$.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 9a.1 | Console + 2 ressorts, $q$ et $F$ horizontale | compter (5 inconnues, 2 redondants), choix, libération, compatibilités $F_{R}=-kw$, sans calcul | normale |
| 9a.2 | Console + ressort à $L/2$, $F_0$ en bout | superposition + tables, $F_R=\frac52F_0$, $V$, $M$, $w'$, $w$ ; deux méthodes | ⭐ |
| 9a.3 | Ressort remplacé par une poutre / une barre | question conceptuelle, $R_{bar}=\frac{AE}{l}w$, ajout d'un moment | normale |
| 9a.4 | 3 appuis dont ressort au milieu, $q$ ; $M_B=-qL^2/10$ | trouver $k=144EI/L^3$, $R_s=\frac65qL$, $V$, $M$, $w$ | ⭐ |
| 9b.1 | Poutres croisées | partage de la charge, $t_{AB}/t_{CD}=L_{AB}/L_{CD}$ | normale |
| 9b.2 | Console + barre FD en D | support élastique, $w_D$ complet, superposition et intégration | normale |
| 9b.3 | Encastrée + appuis en $L/2$, $L$ | choix des redondants (2 cas), $R_A=\frac{13qL}{56}$, $R_B=\frac{4qL}7$, $R_C=\frac{11qL}{56}$, $M_A=\frac{qL^2}{56}$ | ⭐ |

Repères d'auto-contrôle : 9a.2 $R\approx\frac52F_0$, $R_A\approx-\frac32F_0$, $M_A\approx F_0L/4$ ; 9a.4 $k=144EI/L^3$, $M_B=0$ pour $k=24EI/L^3$ ; 9b.3 somme des réactions $=qL$.

## Liens
- [[08_Forces_Internes_Poutres]]
- [[09_Flexion_Pure_Moment_Quadratique]]
- [[10_Charges_Axiales_Poutres_Composites]]
- [[11_Fleche_Des_Poutres]]
- [[12_Lames_Flexibles_Raideurs]]
- [[14_Energie_De_Deformation_Impact]]
- [[15_Flambage]]
- [[_MICRO-200]]
