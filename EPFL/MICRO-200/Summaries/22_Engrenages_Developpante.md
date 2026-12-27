---
type: summary
area: EPFL
course: MICRO-200
status: active
date: 2026-12-24
updated: 2026-12-24
lectures: [13]
source: ["Engrenages_partie_01_2023.pdf", "Engrenages_partie_02_2023.pdf", "SOL_ENG.pdf"]
tags: [engrenages, developpante, loi-d-engrenement, module, angle-de-pression, rapport-de-conduite, interference, cercle-de-base, cercle-primitif]
---
# 22 — Engrenages : loi d'engrènement et denture en développante

> [!info] Scope
> Semaine 13. Deux PDF : **P1** = `Engrenages_partie_01` p. 1-36 (types, profil en développante, loi des engrenages, cycloïde) et **P2** = `Engrenages_partie_02` p. 1-12 (module, dimensions, rapport de conduite, interférence, 4 conditions). Les numéros de page sont ceux du PDF (pastille rouge) ; dans P2 le numéro imprimé est décalé de 1 à partir de la p. 10.
> Série 13 (solutions `SOL_ENG`) : Ex 13.1, 13.2 (dans l'examen), 13.3 (usinage : seule la partie $z_{min}$ est à l'examen), 13.4 (résistance des dents : hors examen). Pas d'examen passé fourni sur ce chapitre.
> Prérequis : [[20_Transmissions_Rendement_Inertie_Reduite]] ($i=\omega_1/\omega_2$, rendement), [[21_Courroies_Adherence_Embrayage_Ressort]] (roulement sans glissement).
> **Hors examen** : `Engrenages_partie_02` p. 13-33 (« culture générale »), non résumées ici. Équations de la développante (P1 p. 20, « pas à l'examen ») : exclues. Seuls les engrenages **cylindriques à axes parallèles, dentures droites, extérieures** sont traités (P1 p. 4 : « traités dans ce cours »). Les autres types (hélicoïdal, conique, hypoïde, vis sans fin, couronne intérieure) : une ligne ci-dessous.
> Aucun clicker ni quiz dans ces slides.

## Intuition

> [!tip] Deux poulies, un fil croisé (P1 p. 8-9)
> Deux cylindres de rayons $r_{b1}$, $r_{b2}$ reliés par un câble tendu en « 8 » : le câble avance à la vitesse $v$, il ne glisse pas, donc $\omega_1 r_{b1}=\omega_2 r_{b2}=v$. Le rapport de vitesses est **constant** : $i=\omega_1/\omega_2=r_{b2}/r_{b1}$. Un engrenage doit imiter cette transmission **parfaitement régulière** (homocinétique), mais avec des dents qui poussent par obstacle (pas de glissement, pas de patinage). Le brin tendu du câble est la **ligne d'action** : le point de contact des dents suit cette droite, à vitesse constante.

> [!tip] Le profil en développante = ce que trace le bout du câble (P1 p. 10-14)
> Dans le repère de la poulie 1, le point du câble qui se déroule trace une **développante de cercle**. Mettre deux dents en développante en contact revient donc à remplacer le câble par la dent : le point de contact reste sur une droite, avance à vitesse constante et la force passe toujours par cette droite. Propriété clé : la **normale** à une développante est toujours **tangente au cercle de base**. Donc si deux développantes se touchent, la normale commune (= ligne d'action) est la tangente commune aux deux cercles de base.

> [!tip] Cercle de base ≠ cercle primitif (P1 p. 18-19)
> Le **cercle de base** (rayon $r_b$) est celui d'où part la développante : il fixe la **forme** de la dent. Le **cercle primitif** (rayon $r$) est un cercle virtuel : les deux cercles primitifs **roulent l'un sur l'autre sans glisser**, ils fixent le **rapport de transmission**. Ils sont liés par l'angle de pression : $r_b=r\cos\alpha$. Les cercles de base ne changent pas si on écarte les axes. Les cercles primitifs, si.

> [!tip] La loi des engrenages : deux leviers (P1 p. 21-30)
> Une dent est un levier qui pousse l'autre au point de contact $P$. Pour ne pas perdre le contact ni s'interpénétrer, les deux vitesses doivent avoir la **même composante normale**. Cette condition, écrite avec les distances des centres à la normale, donne : la normale commune doit toujours couper la ligne des centres $O_1O_2$ **au même point $C$** (le pôle). Alors $i=O_2C/O_1C$ est constant.

> [!tip] Écarter les axes : $i$ ne change pas (P1 p. 19, SOL_ENG 1)
> Avec la développante, le rapport vaut $r_{b2}/r_{b1}$ : ce sont les cercles de base qui comptent, pas l'entraxe. On peut donc monter l'engrenage avec un entraxe un peu trop grand : la transmission reste homocinétique, $i$ est inchangé. Seuls changent l'angle de pression ($\alpha'>\alpha$) et le rapport de conduite (qui baisse). Avec un profil cycloïdal, ce n'est pas vrai : la tolérance sur l'entraxe est nulle.

> [!tip] L'interférence = une dent qui creuse l'autre (P2 p. 9-12)
> La développante n'existe qu'**à l'extérieur** du cercle de base. Si la dent de l'autre roue arrive plus loin que le point de tangence $N_1$ ou $N_2$, elle entre dans la matière de la dent (ou dans le pied) : le contact n'est plus tangentiel, il y a interférence. Cela se produit avec peu de dents (cercle de base proche du pied de dent) : d'où un nombre de dents minimal.

## Définitions & formules

### Définition, types d'engrènement, applications (P1, p. 3-7)
- **Engrenage** : mécanisme élémentaire de deux organes dentés, mobiles autour d'axes de position relative invariable, dont l'un entraîne l'autre par l'action de dents successives en contact.
- Il permet : une transmission **positive** (par obstacle, donc sans glissement : cinématique synchrone) mais **pas sans frottement** (pertes énergétiques, voir [[20_Transmissions_Rendement_Inertie_Reduite]]) ; de transmettre de la puissance avec conversion de vitesse angulaire et de couple (ou force) ; il peut aussi servir au **positionnement**. Comparaison : une transmission par frottement (galets) peut glisser.
- Applications : transmission de puissance (boîte de vitesses), positionnement (articulations de robot). Un rapport de transmission **constant** (homocinétique) est critique, d'où la recherche d'un bon profil de dent.
- Types (P1 p. 4-6) :

| Axes | Types |
|---|---|
| Parallèles | **denture droite** et **pignon-crémaillère** (traités), denture hélicoïdale, pignon et couronne à denture intérieure |
| Concourants | coniques à dentures droites, coniques à dentures hélicoïdales |
| Gauches | dentures hélicoïdales croisées, hypoïde, vis sans fin et roue |

### Mécanisme imité : cylindres + câble (P1, p. 8-9, 18)
Cercles de base $r_{b1},r_{b2}$, cercles primitifs $r_1,r_2$ (rayons « primitifs »), angle de pression $\alpha$ entre la ligne d'action et la tangente commune des cercles primitifs en $C$ (perpendiculaire à $O_1O_2$).
- **Ligne d'action** : droite $AB$, tangente aux deux cercles de base ($A\in$ cercle 1, $B\in$ cercle 2 sur la slide).
- **Ligne d'engrènement** (*segment d'engrènement*) : portion de la ligne d'action réellement parcourue par le contact (limitée par les cercles de tête, voir plus bas).
- **Pôle $C$** : intersection de la ligne d'action avec $O_1O_2$. Point fixe.

Vitesse du câble : $v=\omega_1 r_{b1}=\omega_2 r_{b2}$. Avec $r_{b}=r\cos\alpha$ :
$$\boxed{i=\frac{\omega_1}{\omega_2}=\frac{r_{b2}}{r_{b1}}=\frac{r_2\cos\alpha}{r_1\cos\alpha}=\frac{r_2}{r_1}}$$
Triangle $O_1N_1C$ rectangle en $N_1$ : $O_1N_1=r_{b1}=O_1C\cos\alpha$. Même chose côté 2. Les trois cercles équivalents (P1 p. 18) : « 2 cylindres + câble » = « 2 profils en développante » = « 2 cylindres primitifs qui roulent ».

### Propriétés de la développante (P1, p. 12-14)
Développante de cercle : trajectoire d'un point $A$ d'une droite génératrice $d$ qui roule sans glisser sur le cercle de base $C_b$ (ou : extrémité d'un fil qu'on déroule). Pour un point $A_4$ de la développante, avec $N_4$ le point de tangence de la génératrice :
- $\overline{A_4N_4}=\widehat{AN_4}$ (le segment déroulé = l'arc enroulé) ;
- $N_4$ est le **centre instantané de rotation** du segment $A_4N_4$ ;
- $A_4N_4$ est le **rayon de courbure** de la développante en $A_4$ ;
- la tangente au profil est perpendiculaire à $A_4N_4$ ; la tangente au profil ne coupe jamais la développante ;
- **la normale au profil est toujours tangente au cercle de base** ;
- donc : s'il y a contact entre deux développantes, la **ligne d'action est tangente au cercle de base**.

Équations de la développante (cartésiennes, polaires, $\epsilon=\tan\alpha-\alpha$) : P1 p. 20, **pas à l'examen**.

### Deux solides en contact (P1, p. 15, 22)
Un seul point de contact $P$ ; les deux surfaces y ont le même plan tangent ; la force de contact est **perpendiculaire** à ce plan (sans frottement) et définit la **ligne d'action** (la normale commune en $P$). Les forces sur 1 et sur 2 sont $T$ et $-T$.

### Loi des engrenages (P1, p. 21-32)
Deux dents de forme quelconque = deux leviers 1 et 2 qui tournent autour de $O_1$, $O_2$ et se touchent en $P$.
1. Vitesse du point de contact de chaque pièce : $v_1=\omega_1 r_1$, $v_2=\omega_2 r_2$ ($r_k=O_kP$), directions perpendiculaires à $O_kP$.
2. On décompose selon la **normale** $n$ et la **tangente** $t$ au contact (P1 p. 23, 26). Pour maintenir le contact :
$$\boxed{v_{n1}=v_{n2}}$$
   - $v_{n1}<v_{n2}$ : perte de contact ;
   - $v_{n1}>v_{n2}$ : les pièces s'interpénètrent (pas physique).
   Les composantes tangentielles peuvent différer : il y a **glissement** entre dents (sauf si $P=C$).
3. Soit $N_k$ le pied de la perpendiculaire de $O_k$ sur la normale commune ($\rho_k=O_kN_k$, distance du centre à la normale). La composante normale de $v_k$ est $v_{nk}=\rho_k\omega_k$ (P1 p. 27) :
$$\rho_1\omega_1=\rho_2\omega_2\ \Rightarrow\ i=\frac{\omega_1}{\omega_2}=\frac{\rho_2}{\rho_1}$$
4. La normale commune coupe $O_1O_2$ en $C$. Les triangles $O_1N_1C$ et $O_2N_2C$ sont **semblables** (angle droit en $N_k$, angle égal en $C$) : $\rho_2/\rho_1=O_2C/O_1C$.
$$\boxed{i=\frac{\omega_1}{\omega_2}=\frac{O_2C}{O_1C}}$$
5. **Homocinétique** ($i=$ const) $\iff$ $C$ est fixe :
> [!abstract] Loi des engrenages (P1 p. 30)
> La **normale commune** en tout point de contact entre les deux profils doit couper la ligne des centres en **un point fixe $C$**, le **pôle**. Deux profils qui se comportent ainsi sont des **profils conjugués**.

- **Cercles primitifs** (P1 p. 31) : cercles centrés sur $O_1,O_2$ et passant par $C$, de rayons $r_1=O_1C$, $r_2=O_2C$, diamètres $d_1,d_2$. Deux engrenages se comportent comme deux cylindres qui **roulent sans glisser** de diamètres $d_1,d_2$ ; ce sont les diamètres primitifs qui déterminent $i$ :
$$\boxed{i=\frac{\omega_1}{\omega_2}=\frac{r_2}{r_1}=\frac{d_2}{d_1}=\frac{z_2}{z_1}}$$
(le dernier égal vient de $d=mz$, plus bas, même module pour les deux roues.)
- **Lien avec la développante** (P1 p. 32) : $\rho_1,\rho_2$ sont les **rayons de base** de la développante et $O_1C,O_2C$ les rayons primitifs. Les développantes de cercle vérifient automatiquement la loi : elles sont conjuguées entre elles quel que soit le rayon de base.
- **Entraxe** de référence : $a=r_1+r_2=\dfrac{d_1+d_2}{2}$, avec $\cos\alpha=\dfrac{r_{b1}+r_{b2}}{a}$ (car $a\cos\alpha=r_1\cos\alpha+r_2\cos\alpha$).

### Effet d'un entraxe plus grand (P1 p. 19 ; SOL_ENG 1 A)
Mêmes cercles de base (mêmes roues), entraxe $a'>a$. On cherche le nouvel angle $\alpha'$ et les nouveaux cercles primitifs « de fonctionnement » (indice $'$).
$$\cos\alpha'=\frac{r_{b1}+r_{b2}}{a'}\ \Rightarrow\ \alpha'>\alpha,\qquad r_k'=\frac{r_{bk}}{\cos\alpha'},\qquad i=\frac{r_{b2}}{r_{b1}}=\frac{r_2'}{r_1'}\ \text{inchangé}$$

| Grandeur | Quand $a\to a'>a$ |
|---|---|
| Rapport de transmission $i$ | **inchangé** (profil homocinétique conservé) |
| Cercles de base, pas de base $p_b$, forme des dents | inchangés |
| Angle de pression | augmente : $\alpha'>\alpha$ |
| Cercles primitifs de fonctionnement | augmentent (ils s'écartent aussi) |
| Longueur de la ligne d'action (longueur de prise) | diminue |
| Rapport de conduite $\varepsilon_\alpha$ | **diminue** (voir plus bas) |
| Point de contact | plus haut sur la dent (angle de pression plus grand) |

Pourquoi $\varepsilon_\alpha$ diminue : la ligne d'engrènement garde les mêmes extrémités (cercles de tête, inchangés), mais la ligne d'action est plus inclinée, donc la partie utile $AD$ se raccourcit, alors que $p_b$ est le même. Voir l'exemple 3 pour des nombres.

### Profil cycloïdal : comparaison (P1, p. 33-36)
- **Cycloïde** : lieu d'un point d'un cercle qui roule sans glisser sur une **droite** ; **épicycloïde** : le cercle roule sur l'**extérieur** d'un cercle ; **hypocycloïde** : sur l'**intérieur** d'un cercle.
- Un profil **épicycloïdal** a pour conjugué un profil **hypocycloïdal**, et réciproquement : la tête d'une dent (épicycloïde) engrène avec le pied de l'autre (hypocycloïde).
- Il fonctionne, mais seulement à **l'entraxe nominal** (cercles de roulement tangents sur le cercle primitif). Si on modifie l'entraxe, la transmission n'est plus homocinétique : le rapport instantané oscille autour de la valeur moyenne $z_2/z_1$ (SOL_ENG 1 B).
- Comparaison (P1 p. 36) : la développante tolère les erreurs d'entraxe, la cycloïde non. C'est pourquoi la développante est le standard.

### Module, pas, diamètres (P2, p. 3-6)
Sur un diamètre primitif $d$ on place $z$ dents (nombre entier). La longueur d'arc entre deux dents, mesurée sur le cercle primitif, est le **pas primitif** $p$ :
$$\pi d=p\,z\iff d=\frac{p}{\pi}\,z$$
**Module** $m=p/\pi$ (en mm), d'où $d=mz$. Le **pas de base** $p_b$ est le même arc mesuré sur le cercle de base : $\pi d_b=p_b z$, donc
$$p_b=\frac{\pi d_b}{z}=\frac{\pi d\cos\alpha}{z}=p\cos\alpha$$
**Modules recommandés VSM** (mm) : 0.1, 0.12, 0.16, 0.2, 0.25, 0.3, 0.4, 0.5, 0.6, 0.75, 1, 1.25, 1.5, 2, 2.5, 3, 4, 5, 6, 8.

> [!warning] Erreur de la source (SOL_ENG, solution 2, p. 2)
> La ligne « pas de base » du tableau écrit « $\pi d=p_bz\Rightarrow p_b=14.76$ mm ». C'est **faux** tel quel : $\pi d=p_bz$ donnerait $p_b=p=15.70$ mm. La bonne relation est $\pi d_b=p_bz$ (pas de base sur le cercle de **base**), soit $p_b=\pi\cdot140.95/30=14.76$ mm. Le nombre 14.76 est correct, seule la formule est mal écrite (vérifié : $p\cos20^\circ=15.708\times0.9397=14.76$).

### Dimensions normalisées d'une denture (P2, p. 6)
Normalisation VSM 15524 : les dimensions de dent sont proportionnelles au module. $\alpha=20^\circ$ (angle de pression standard).

| Grandeur | Symbole | Formule |
|---|---|---|
| Diamètre primitif | $d$ | $mz$ |
| Pas primitif | $p$ | $\pi d/z=\pi m$ |
| Pas de base | $p_b$ | $p\cos\alpha=\pi m\cos\alpha$ |
| Épaisseur de dent (arc sur cercle primitif) | $s$ | $p/2$ (sans jeu) |
| Saillie (hauteur de tête) | $h_a$ | $1\cdot m$ |
| Creux (hauteur de pied) | $h_f$ | $1.25\,m$ |
| Hauteur de dent | $h$ | $h_a+h_f=2.25\,m$ |
| Diamètre de tête | $d_a$ | $d+2h_a=m(z+2)$ |
| Diamètre de pied | $d_f$ | $d-2h_f=m(z-2.5)$ |
| Diamètre de base | $d_b$ | $d\cos\alpha$ |
| Entraxe de référence | $a$ | $\dfrac{d_1+d_2}{2}=\dfrac{m(z_1+z_2)}{2}$ |

Remarque : $d_{ai}=d_i+2m=m(z_i+2)$ et $d_{bi}=d_i\cos\alpha$ sont aussi rappelés en marge de P2 p. 8.

### Transmission lisse : rapport de conduite (P2, p. 7-8)
Pour qu'il n'y ait pas d'à-coup, **avant** qu'une paire de dents se sépare, la suivante doit **déjà** être en contact.
- **Longueur de prise** $g_\alpha=\overline{AD}$ : longueur de la ligne d'engrènement. $A$ est le point où le cercle de tête de la roue 2 coupe la ligne d'action (début de contact), $D$ le point où le cercle de tête de la roue 1 la coupe (fin de contact). Elle est **délimitée par les cercles de tête**.
- **Rapport de conduite** (*contact ratio*) $\varepsilon_\alpha=g_\alpha/p_b$ : nombre **moyen** de paires de dents en contact.
$$\boxed{\varepsilon_\alpha=\frac{\overline{AD}}{p_b}\ge1}\quad\text{(en pratique }\varepsilon_\alpha>1.1\text{)}$$
Géométrie : $N_1$, $N_2$ sont les points de tangence de la ligne d'action avec les cercles de base. Dans l'ordre $N_1,A,C,D,N_2$ sur la droite, avec $\overline{N_1N_2}=a\sin\alpha$ :
$$\overline{AD}=\overline{N_1D}+\overline{AN_2}-\overline{N_1N_2}$$
car $N_1D=N_1A+AD$ et $AN_2=AD+DN_2$, donc $N_1D+AN_2=N_1A+2AD+DN_2=N_1N_2+AD$. (Ne pas confondre $A,D$ de P2 avec $A,B$ de P1 p. 9, qui désignent les points de tangence.) Les segments $N_1D$ et $AN_2$ sont des tangentes issues de $N_1$ et $N_2$ aux cercles de tête : par Pythagore dans le triangle rectangle ($O_kN_k\perp$ ligne d'action) :
$$\overline{N_1D}=\sqrt{r_{a1}^2-r_{b1}^2},\qquad \overline{AN_2}=\sqrt{r_{a2}^2-r_{b2}^2}$$
$$\boxed{\varepsilon_\alpha=\frac{1}{p_b}\left[\sqrt{r_{a1}^2-r_{b1}^2}+\sqrt{r_{a2}^2-r_{b2}^2}-a\sin\alpha\right]}\qquad(\text{rayons !})$$
avec $r_{ai}=r_i+m=m(z_i+2)/2$, $r_{bi}=r_i\cos\alpha$, $a$ l'entraxe de **fonctionnement** et $\alpha$ l'angle de pression de **fonctionnement** (si $a\neq a_{nominal}$, utiliser $a'$ et $\alpha'$).

> [!warning] Erreur de la source (P2, p. 8)
> La slide encadre $\epsilon_\alpha=\frac{1}{p_b}\left[\sqrt{d_{a1}^2-d_{b1}^2}+\sqrt{d_{a2}^2-d_{b2}^2}-a\sin\alpha\right]$ avec des **diamètres**, alors que $N_1D$ et $AN_2$ sont des longueurs construites sur des **rayons** (et $a\sin\alpha$ est une longueur réelle, non doublée). Avec des diamètres, $\sqrt{d_a^2-d_b^2}=2\sqrt{r_a^2-r_b^2}$ : les deux premiers termes sont doublés, le troisième non, d'où un résultat absurde. Test (exemple 2, $m=2$, $z_1=20$, $z_2=30$) : formule avec rayons $\varepsilon_\alpha=1.605$ (cohérent : $\overline{AD}=9.48$ mm sur le dessin de la ligne d'engrènement, $p_b=5.90$ mm) ; formule de la slide lue avec des diamètres : $6.11$ (six paires de dents en contact en même temps : impossible). La solution `SOL_ENG` 1.4 (éq. 1) écrit bien $r_{a1},r_{b1}$ (mais dit « diamètres » dans la phrase suivante, c'est aussi une coquille : ce sont des rayons).

Propriétés : $\varepsilon_\alpha$ ne dépend que de $z_1,z_2,\alpha$ (et $h_a/m$) : multiplier $m$ par 2 ne le change pas (tout est proportionnel à $m$). Il augmente avec $z$ (tend vers une valeur limite pour la crémaillère) et diminue quand l'entraxe de fonctionnement augmente.

### Absence d'interférence (P2, p. 9-12)
Deux exigences : le contact entre dents doit rester **tangentiel**, et les profils ne doivent pas **pénétrer** l'un dans l'autre. Pour la développante : la ligne d'engrènement doit rester **entre $N_1$ et $N_2$** (le cercle de tête d'une roue ne doit pas entrer dans le cercle de base de l'autre). Sinon la tête de la dent de la roue 1 attaque le pied de la dent de la roue 2 : c'est l'**interférence**, que l'on évite aussi à la taille (outil qui creuse le pied et affaiblit la dent, P2 p. 11).

**Dérivation** (unités $m$, $\alpha$ commun, $r_k=z_k/2$, $r_{ak}=z_k/2+1$, $a=(z_1+z_2)/2$, $N_1N_2=a\sin\alpha$) :
- Cercle de tête de 1 : $N_1D\le N_1N_2\iff r_{a1}^2-r_{b1}^2\le a^2\sin^2\alpha$. Or $r_{a1}^2-r_{b1}^2=\left(\frac{z_1}{2}+1\right)^2-\frac{z_1^2}{4}\cos^2\alpha=\frac{z_1^2}{4}\sin^2\alpha+z_1+1$. L'inégalité devient $z_1+1\le\dfrac{\sin^2\alpha}{4}\,(z_2^2+2z_1z_2)$, soit $z_2^2+2z_1z_2-\dfrac{4(1+z_1)}{\sin^2\alpha}\ge0$ :
$$\boxed{z_{2,min}=\sqrt{z_1^2+\frac{4(1+z_1)}{\sin^2\alpha}}-z_1}$$
- Cercle de tête de 2 : $AN_2\le N_1N_2$. Même calcul en échangeant 1 et 2 : $z_2+1\le\frac{\sin^2\alpha}{4}(z_1^2+2z_1z_2)$, soit $z_2\left(\frac{4}{\sin^2\alpha}-2z_1\right)\le z_1^2-\frac{4}{\sin^2\alpha}$. Si $z_1<2/\sin^2\alpha$ (coefficient positif), on divise :
$$\boxed{z_{2,max}=\frac{\left(\frac{z_1}{2}\sin\alpha\right)^2-1}{1-\frac{z_1}{2}\sin^2\alpha}}$$
(multiplier haut et bas par $\sin^2\alpha/4$ pour retrouver la forme de la slide). Si $z_1\ge2/\sin^2\alpha$ le coefficient est négatif ou nul : **aucune limite supérieure** ($z_{2,max}=\infty$).
- **Pignon-crémaillère** ($z_2\to\infty$ dans $z_{2,min}$, ou $z_1=2/\sin^2\alpha$ qui annule le dénominateur de $z_{2,max}$) :
$$\boxed{z_{min}=\frac{2}{\sin^2\alpha}}$$
  Vérification : pour $z_1\to\infty$ (crémaillère), $\sqrt{z_1^2+4(1+z_1)/\sin^2\alpha}\approx z_1+2/\sin^2\alpha$. $\alpha=20^\circ$ : $17.10$ ; $\alpha=15^\circ$ : $29.86$ (la slide arrondit à $30$). Un entier doit être $\ge$ ce nombre : **18 dents** à $20^\circ$ (et pas 17) pour garantir l'absence d'interférence avec une crémaillère.

| $z_1$ ($\alpha=20^\circ$) | $z_{2,min}$ | $z_{2,max}$ |
|---|---|---|
| 13 | 12.45 | 16.45 |
| 14 | 12.63 | 26.12 |
| 17 | 13.07 | 1310 |
| 18 et plus | 13.20 et plus | $\infty$ |

Lecture : un petit pignon ne peut engrener qu'avec des roues pas trop grandes (14 dents : $z_2\le26$) ; au-delà de $z_1=17.1$ il n'y a plus de limite haute. La limite basse $z_{2,min}$ sert pour l'usinage (voir Ex 13.3).

### Résumé des quatre conditions d'engrènement (P2, p. 12)
1. **Profils conjugués** : mouvement homocinétique (loi des engrenages, développante).
2. **Même pas, donc même module** : $m_1=m_2$ (et même angle de pression, car il faut aussi $p_{b1}=p_{b2}$ : sinon les dents ne se suivent pas sur la ligne d'action).
3. **Arc d'engrènement supérieur au pas** : $\varepsilon_\alpha\ge1$ (continuité).
4. **Pas d'interférence** : $z_{2,min}\le z_2\le z_{2,max}$ (contact tangentiel, pas de pénétration).

## Méthodes

> [!abstract] 1. Toutes les dimensions d'une roue à partir de $m$, $z$, $\alpha$ (Ex 13.2)
> 1. $d=mz$, $p=\pi m$, $p_b=\pi m\cos\alpha$, $d_b=d\cos\alpha$.
> 2. $h_a=m$, $h_f=1.25m$, $h=2.25m$.
> 3. $d_a=d+2m$, $d_f=d-2.5m$.
> 4. Pour deux roues : $a=m(z_1+z_2)/2$, $i=z_2/z_1$.
> 5. Contrôle : $d_f<d_b<d<d_a$ pour $z<41$ ($\alpha=20^\circ$) ; pour $z>41.5$, $d_b<d_f$.

> [!abstract] 2. Un entraxe différent de l'entraxe nominal (Ex 13.1 A)
> 1. $i$ : inchangé ($=r_{b2}/r_{b1}=z_2/z_1$). Cercles de base et $p_b$ : inchangés.
> 2. $\cos\alpha'=(r_{b1}+r_{b2})/a'$ : $\alpha'>\alpha$.
> 3. Cercles primitifs de fonctionnement : $r_k'=r_{bk}/\cos\alpha'$ (ou $r_1'=a'z_1/(z_1+z_2)$).
> 4. $\varepsilon_\alpha$ avec $a'$ et $\alpha'$ dans la formule (tout le reste inchangé) : diminue. Rester $\ge1$.

> [!abstract] 3. Rapport de conduite
> 1. Calculer $r_a$, $r_b$ des deux roues, $a$, $\sin\alpha$, $p_b$.
> 2. $\overline{N_1D}=\sqrt{r_{a1}^2-r_{b1}^2}$, $\overline{AN_2}=\sqrt{r_{a2}^2-r_{b2}^2}$, $\overline{N_1N_2}=a\sin\alpha$.
> 3. $\varepsilon_\alpha=(N_1D+AN_2-N_1N_2)/p_b$. Ordre de grandeur (Complément) : $\varepsilon_\alpha\approx1.4$ à $1.8$ pour des roues standard.

> [!abstract] 4. Interférence / nombre de dents minimal (Ex 13.3 partie $z_{min}$)
> 1. Donné $z_1$ et $\alpha$ : $z_{2,min}$ et $z_{2,max}$ (formules encadrées). Vérifier $z_{2,min}\le z_2\le z_{2,max}$ (arrondir $z_{2,min}$ **vers le haut**, $z_{2,max}$ vers le bas).
> 2. Pour un outil de taillage (pignon-outil $z_1$ de l'outil) : le plus petit $z_2$ taillable sans interférence est l'entier $\ge z_{2,min}(z_1)$.
> 3. Pour une crémaillère (outil crémaillère, fraise-mère) : $z_{min}=2/\sin^2\alpha$, arrondi vers le haut.

> [!abstract] 5. Profil conjugué et homocinétisme, questions qualitatives (Ex 13.1)
> 1. Citer la loi : la normale commune coupe $O_1O_2$ en un point fixe $C$.
> 2. Développante : toute développante est conjuguée à toute développante, donc $i=r_{b2}/r_{b1}$ ne dépend que des cercles de base.
> 3. Cycloïde : conjugaison valable seulement à l'entraxe nominal ; sinon $i$ instantané varie autour de $z_2/z_1$.

## Exemples

> [!example] 1. Ex 13.2 : dimensions d'une roue ($m=5$, $z=30$, $\alpha=20^\circ$) (donnée reconstituée)
> Données reconstituées depuis la solution (SOL_ENG p. 2) : $d=150$ mm, $m=5$ mm, $z=30$, $\alpha=20^\circ$ (retrouvés : $d=mz$, $d_b=140.95$ mm donne $\cos\alpha=0.9397$).
> Analytiquement : $p=\pi m$, $h_a=m$, $d_a=d+2m$, $d_f=d-2.5m$, $d_b=mz\cos\alpha$, $h=2.25m$, $p_b=\pi m\cos\alpha$.
>
> | Grandeur | Formule | Valeur |
> |---|---|---|
> | $d$ | $mz$ | 150 mm |
> | $p$ | $\pi m$ | 15.71 mm (solution : 15.70) |
> | $h_a$ | $m$ | 5 mm |
> | $d_a$ | $d+2h_a$ | 160 mm |
> | $d_f$ | $d-2.5m$ | 137.5 mm |
> | $d_b$ | $d\cos\alpha$ | 140.95 mm |
> | $h$ | $2.25m$ | 11.25 mm |
> | $p_b$ | $\pi d_b/z=p\cos\alpha$ | 14.76 mm |
>
> Contrôle : $d_f<d_b<d<d_a$ : $137.5<140.95<150<160$. Piège : $p_b$ s'obtient avec $d_b$ (pas $d$), voir l'erreur de la source plus haut.

> [!example] 2. Un engrenage complet : $z_1=20$, $z_2=30$, $m=2$ mm, $\alpha=20^\circ$ (exemple de cours recalculé)
> Analytiquement : $r_k=mz_k/2$, $r_{bk}=r_k\cos\alpha$, $r_{ak}=r_k+m$, $a=r_1+r_2$, $p_b=\pi m\cos\alpha$.
> Valeurs : $r_1=20$, $r_2=30$ mm ; $r_{b1}=18.79$, $r_{b2}=28.19$ mm ; $r_{a1}=22$, $r_{a2}=32$ mm ; $a=50$ mm ; $i=z_2/z_1=1.5$ ; $p_b=5.904$ mm ; $\overline{N_1N_2}=a\sin\alpha=17.10$ mm.
> $\overline{N_1D}=\sqrt{22^2-18.79^2}=11.44$ mm ; $\overline{AN_2}=\sqrt{32^2-28.19^2}=15.14$ mm.
> $\overline{AD}=11.44+15.14-17.10=9.48$ mm, $\varepsilon_\alpha=9.48/5.904=\mathbf{1.605}$ : en moyenne 1.6 paires de dents en contact : 1 paire pendant 40 % du temps, 2 paires pendant 60 %.
> Même résultat avec une autre route : $\varepsilon_\alpha=\dfrac{1}{p_b}\left(\dfrac{\sqrt{44^2-37.59^2}}{2}+\dfrac{\sqrt{64^2-56.38^2}}{2}-a\sin\alpha\right)$.
> La slide (diamètres) donnerait $6.11$ : fausse, voir l'avertissement.

> [!example] 3. Ex 13.1 A : écarter les axes ($a'=51$ et $52$ mm, mêmes roues que l'exemple 2)
> Analytiquement : $\cos\alpha'=(r_{b1}+r_{b2})/a'=46.98/a'$ ; $r_1'=a'z_1/(z_1+z_2)$ ; $\varepsilon_\alpha$ avec $a'\sin\alpha'$.
>
> | $a'$ | $\alpha'$ | $r_1'$ | $r_2'$ | $i$ | $\varepsilon_\alpha$ |
> |---|---|---|---|---|---|
> | 50 (nominal) | $20.0^\circ$ | 20.0 | 30.0 | 1.5 | 1.605 |
> | 51 | $22.9^\circ$ | 20.4 | 30.6 | 1.5 | 1.142 |
> | 52 | $25.4^\circ$ | 20.8 | 31.2 | 1.5 | 0.728 |
>
> $\varepsilon_\alpha=1$ pour $a'\approx51.3$ mm ($\alpha'=23.8^\circ$) : au-delà, le contact devient discontinu. Contrôle : $20.4=18.79/\cos22.89^\circ$ ✓.
> Réponses type pour l'examen : $i$ inchangé, $\alpha'>\alpha$ (point de contact plus haut sur la dent, la droite de pression plus inclinée), $\varepsilon_\alpha$ diminue.

> [!example] 4. Ex 13.1 B : profil cycloïdal (questions de la série, énoncé reconstitué)
> Questions déduites de la solution : (1) la transmission reste-t-elle homocinétique si l'entraxe change ? (2) le rapport de réduction ?
> (1) **Non** : le flanc hypocycloïdal de la roue 1 engrène dans le flanc épicycloïdal de la roue 2, puis, au même instant, le flanc épicycloïdal de 1 avec l'hypocycloïdal de 2 ; l'écart d'entraxe perturbe la simultanéité de ces deux transitions. (2) Le rapport **moyen** $z_2/z_1$ est inchangé, mais le rapport instantané n'est plus constant : il oscille autour de $z_2/z_1$.
> Ex 13.1 A en bref (énoncé reconstitué) : 1. homocinétique : oui (conjugué d'une développante = développante) ; 2. rapport de réduction : le même (rapport moyen $z_2/z_1$ inchangé, instantané constant) ; 3. $\alpha'>\alpha$ (cercles primitifs augmentent, cercles de base non, $r_b=r\cos\alpha$ impose $\alpha$ plus grand) ; 4. $\varepsilon_\alpha$ diminue ($\alpha'>\alpha$).

> [!example] 5. Interférence : un pignon de 14 dents ($\alpha=20^\circ$)
> $z_1=14<17.1$ : $z_{2,min}=\sqrt{14^2+4\times15/\sin^220^\circ}-14=12.63$ et $z_{2,max}=\dfrac{(7\sin20^\circ)^2-1}{1-7\sin^220^\circ}=26.12$. Il faut $13\le z_2\le26$. Une roue de 30 dents ne convient pas : sa tête attaque le pied du pignon.
> Alors que $z_1=18\ge17.1$ : aucun $z_{2,max}$, toute roue (même une crémaillère) convient.

> [!example] 6. Ex 13.3 (partie $z_{min}$, usinage Fellows)
> Énoncé reconstitué : plus petit nombre de dents qu'on peut usiner **sans interférence** avec un outil-pignon (procédé Fellows). La solution donne $z_{2,min}=\sqrt{z_1^2+4(1+z_1)/\sin^2\alpha}-z_1=13.43$ ; je retrouve ce nombre avec $z_1=20$ (outil, donnée reconstituée), $\alpha=20^\circ$ : $\sqrt{400+84/0.11698}-20=13.438$. Arrondi vers le haut : **14 dents**. La solution écrit $13.43$ (troncature), l'arrondi correct est $13.44$ : sans conséquence, la réponse est 14.
> Le reste de l'exercice (choix de la configuration de la fraise-mère, sens de rotation) est *optionnel* (usinage, hors programme).

## Réflexes QCM

**Proportionnalités** (même $\alpha$, dents standard) :

| Si... | alors... |
|---|---|
| $m\times2$ ($z$ fixe) | $d,p,p_b,h_a,h_f,h,d_a,d_f,d_b,a$ tous $\times2$ ; $i$ et $\varepsilon_\alpha$ inchangés |
| $z\times2$ ($m$ fixe) | $d,d_a,d_f,d_b\times2$ ; $p,p_b,h$ inchangés ; $\varepsilon_\alpha$ augmente |
| $\alpha\uparrow$ ($d$ fixe) | $d_b=d\cos\alpha$ diminue ; $p_b=p\cos\alpha$ diminue |
| entraxe $a\uparrow$ (mêmes roues) | $i$ inchangé ; $\alpha\uparrow$ ; $\varepsilon_\alpha\downarrow$ ; $p_b$, cercles de base inchangés |
| $z_2\times2$ ($z_1$ fixe) | $i\times2$ ; $a$ augmente ; $\omega_2$ divisé par 2 |
| $m_1\neq m_2$ | l'engrenage ne peut pas fonctionner (condition 2) |

> [!question] Quel est le point fixe de la loi des engrenages ?
> Le pôle $C$, intersection de la normale commune et de $O_1O_2$. Il détermine $i=O_2C/O_1C$ et les cercles primitifs. Pas besoin de calculer l'angle : $C$ fixe $\iff$ $i$ constant $\iff$ homocinétique.

> [!question] On écarte légèrement les axes d'un engrenage à développante : que change-t-il ? (a) $i$ (b) $\alpha$ (c) $\varepsilon_\alpha$ (d) $d_b$
> Seuls (b) et (c) changent : $\alpha\uparrow$, $\varepsilon_\alpha\downarrow$. $i$ et $d_b$ sont inchangés (cercles de base propres aux roues).

> [!question] Un profil cycloïdal tolère-t-il l'erreur d'entraxe ?
> Non : il perd l'homocinétisme (rapport instantané qui oscille). La développante, oui.

> [!question] Peut-on engrener deux roues de modules 2 et 3 mm ? Et de même module mais angles de pression 20° et 15° ?
> Non dans les deux cas : il faut même module **et** même $p_b$ (donc même $\alpha$).

> [!question] Où est le cercle de pied par rapport au cercle de base ?
> $d_f<d_b\iff m(z-2.5)<mz\cos\alpha\iff z<2.5/(1-\cos\alpha)=41.5$ ($\alpha=20^\circ$). Donc pour $z<41.5$ une partie du pied de dent est **en dessous** du cercle de base, où la développante n'existe pas : un contact à cet endroit est une interférence. (Complément)

**Vrai/faux** :
- Le rapport $i$ dépend de l'entraxe : **faux** pour une développante ($i=r_{b2}/r_{b1}=z_2/z_1$).
- Le point de contact suit la ligne d'action à vitesse constante : **vrai**.
- $\varepsilon_\alpha=1$ : une seule paire de dents toujours en contact, transition juste limite : **vrai** (à éviter, viser $>1.1$).
- Les dents glissent l'une sur l'autre sauf au pôle $C$ : **vrai** (complément).
- $\varepsilon_\alpha$ se calcule avec les diamètres de tête et de base dans la racine : **faux** (rayons).
- La crémaillère est une roue de $z=\infty$ ($d=\infty$) : **vrai** (ligne d'action et dents rectilignes).

**Contrôles rapides** : $d_a=m(z+2)$ ; $d_f=m(z-2.5)$ ; $a=m(z_1+z_2)/2$ ; $17.1$ dents à $20^\circ$, $29.9$ à $15^\circ$.

## À mettre sur le formulaire

- $i=\omega_1/\omega_2=O_2C/O_1C=r_2/r_1=r_{b2}/r_{b1}=z_2/z_1$ ; loi : normale commune par le pôle fixe $C$.
- $v_{n1}=v_{n2}$ ; $r_b=r\cos\alpha$ ; $\cos\alpha'=(r_{b1}+r_{b2})/a'$.
- $d=mz$, $p=\pi m$, $p_b=p\cos\alpha=\pi d_b/z$, $d_b=d\cos\alpha$.
- $h_a=m$, $h_f=1.25m$, $h=2.25m$, $d_a=d+2m$, $d_f=d-2.5m$, $a=m(z_1+z_2)/2$.
- $\varepsilon_\alpha=\dfrac{1}{p_b}\left[\sqrt{r_{a1}^2-r_{b1}^2}+\sqrt{r_{a2}^2-r_{b2}^2}-a\sin\alpha\right]\ge1$ (**rayons**).
- $z_{2,min}=\sqrt{z_1^2+\dfrac{4(1+z_1)}{\sin^2\alpha}}-z_1$ ; $z_{2,max}=\dfrac{(\frac{z_1}{2}\sin\alpha)^2-1}{1-\frac{z_1}{2}\sin^2\alpha}$ ; $z_{min}=\dfrac{2}{\sin^2\alpha}$ (17.1 à $20^\circ$).
- 4 conditions : conjugués, même module, $\varepsilon_\alpha\ge1$, pas d'interférence.

> [!warning] Pièges
> - Rapport de conduite : **rayons** dans les racines, pas les diamètres (la slide P2 p. 8 est fausse).
> - $p_b=\pi d_b/z$ (pas $\pi d/z$) ; 14.76, pas 15.70 mm.
> - Ne pas confondre cercle de base ($r_b=r\cos\alpha$, forme de la dent) et cercle primitif (rapport de transmission).
> - Entraxe plus grand : $i$ **inchangé**, $\alpha$ **augmente**, $\varepsilon_\alpha$ **diminue** (pas l'inverse).
> - $d_f=d-2.5m$ (pas $2m$) : le creux est $1.25m$, plus grand que la saillie $m$ (jeu en fond de dent).
> - $z_{min}$ = **entier supérieur** : 18 dents (pas 17) pour $20^\circ$ avec crémaillère ; 14 pour l'outil de 20 dents (13.43 vers le haut).
> - $z_{2,max}$ n'existe que si $z_1<2/\sin^2\alpha$ ; au-dessus il n'y a pas de limite haute.
> - Même module ne suffit pas : il faut aussi le même angle de pression.
> - L'équation de la développante n'est pas à connaître.

## Exercices de la série

| Exercice | Sujet | Ce qu'il entraîne | Priorité |
|---|---|---|---|
| 13.1 | Profils d'engrenages : développante (entraxe modifié) et cycloïde | A : $i$ inchangé, $\alpha'>\alpha$, $\varepsilon_\alpha$ plus petit. B : cycloïde non homocinétique, rapport moyen $z_2/z_1$ | normale |
| 13.2 | Dimensions d'un engrenage en développante ($m=5$, $z=30$) | $d=150$, $p=15.71$, $h_a=5$, $d_a=160$, $d_f=137.5$, $d_b=140.95$, $h=11.25$, $p_b=14.76$ mm | ⭐ |
| 13.3 | Usinage (Fellows, fraise-mère) | $z_{2,min}=13.44$, arrondi 14 dents (partie $z_{min}$ à connaître) ; configuration de la fraise-mère : technologie hors examen | *optionnel* (la partie $z_{min}$ vaut un exercice de type examen) |
| 13.4 | Résistance de la denture (flexion de pied, pression de Hertz) | $M_{2,max}=489$ Nm (flexion), $274$ Nm (Hertz, limitant) ; formules de résistance non vues en cours | *optionnel* (hors programme : cours « culture générale ») |

## Liens
- [[20_Transmissions_Rendement_Inertie_Reduite]] : $i$, rendement, inertie réduite.
- [[21_Courroies_Adherence_Embrayage_Ressort]] : transmission par adhérence (sans glissement) vs par obstacle.
- [[16_Ressorts_Oscillateurs]] : dynamique d'un train d'engrenages (inertie réduite).
- [[_MICRO-200]]
