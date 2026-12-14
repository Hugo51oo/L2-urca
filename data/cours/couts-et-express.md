# Calcul des coûts — condensé pour l'écrit terminal

## Exercice 1 : direct costing simple · Exercice 2 : coûts spécifiques **ou** coûts complets + unités d'œuvre

---

## 1. Direct costing simple (type Chorist)

### Le principe
On classe **toutes** les charges en **variables** (suivent l'activité) et
**fixes** (de structure, indépendantes du volume à court terme). On ne répartit
**rien**.

### Le tableau — à recopier tel quel

| | Montant | % du CA |
|---|---|---|
| Chiffre d'affaires | CA | 100 % |
| − Coût variable d'achat / de production **des produits vendus** | | |
| − Charges variables de distribution | | |
| **= Marge sur coût variable (MCV)** | | **taux de MCV** |
| − Charges fixes | | |
| **= Résultat** | | |

**Pièges :**
- Les charges variables se calculent sur les **quantités vendues** (s'il y a
  des stocks, le coût variable de production des produits vendus, pas
  fabriqués).
- Une charge **semi-variable** se coupe en deux : part fixe + part variable.
- La colonne « % du CA » est **obligatoire** : c'est elle qui donne le taux.

### Les formules

| Indicateur | Formule |
|---|---|
| Taux de MCV | MCV ÷ CA |
| **Seuil de rentabilité (en €)** | **CF ÷ taux de MCV** |
| Seuil en quantités | CF ÷ MCV **unitaire** |
| **Point mort (date)** | SR ÷ CA × 12 mois (ou × 360 jours) |
| Marge de sécurité | CA − SR |
| Indice de sécurité | (CA − SR) ÷ CA |
| **Levier opérationnel** | MCV ÷ Résultat (= % de variation du résultat pour 1 % de CA) |
| CA pour un résultat visé R | (CF + R) ÷ taux de MCV |

**Vérification au seuil :** MCV = CF, résultat = 0. Toujours le contrôler.

**Point mort avec activité irrégulière** (saisonnalité) : on cumule le CA mois
par mois et on cherche le mois où le cumul atteint le SR, puis on interpole
dans le mois : jours = (SR − cumul fin du mois précédent) ÷ CA du mois × 30.

**Date de point mort avec fermeture** (ex. août fermé) : on raisonne sur 11
mois d'activité, puis on ajoute le mois fermé s'il tombe avant.

### Mini-cas corrigé
CA 600 000 € (20 000 u à 30 €). Charges variables 18 € par unité. Charges
fixes 180 000 €.
- MCV = 20 000 × 12 = **240 000 €** ; taux = 240 000 / 600 000 = **40 %**
- Résultat = 240 000 − 180 000 = **60 000 €**
- SR = 180 000 / 0,40 = **450 000 €**, soit **15 000 unités**
- Point mort = 450 000 / 600 000 × 12 = **9 mois → 30 septembre**
- Marge de sécurité = 150 000 € ; indice = **25 %**
- Levier = 240 000 / 60 000 = **4** : +10 % de CA → +40 % de résultat
- Pour R = 90 000 : CA = (180 000 + 90 000) / 0,40 = **675 000 €**

### Questions de commentaire attendues
- *Le levier élevé* = structure à fortes charges fixes : rentable en hausse,
  risqué en baisse.
- *Hausse du prix ou baisse des CV* → le taux de MCV monte → le SR baisse.
- *Hausse des CF* → le SR monte proportionnellement.
- *Limite* : le direct costing suppose CF fixes et CV proportionnelles sur
  toute la plage d'activité (pas vrai en cas de changement de structure).

---

## 2. Direct costing évolué — coûts spécifiques, 2 produits (type Cardoso / ET 2025)

### Le principe
Les charges fixes se coupent en deux :
- **fixes spécifiques (directes)** : propres à un produit — elles
  **disparaissent** si on arrête le produit (machine dédiée, salarié dédié,
  publicité du produit) ;
- **fixes communes** : servent à tous — elles **restent** même si on arrête un
  produit (siège, direction, loyer général).

### Le tableau

| | Produit A | Produit B | Total |
|---|---|---|---|
| CA | | | |
| − Charges variables | | | |
| **= MCV** | | | |
| − Charges fixes **spécifiques** | | | |
| **= Marge sur coût spécifique** | | | |
| − Charges fixes **communes** | — | — | (total seulement) |
| **= Résultat** | | | |

**Règle d'or :** les charges communes ne se répartissent **jamais** par
produit. Elles ne s'imputent qu'en colonne Total.

### La décision — c'est tout l'exercice
**On garde un produit dès que sa marge sur coût spécifique est positive**,
même s'il paraît déficitaire en coûts complets : il **contribue à couvrir les
charges communes**. Le supprimer fait perdre sa marge sur coût spécifique, et
les charges communes restent à couvrir par l'autre produit → le résultat
global **baisse**.

### Mini-cas corrigé

| | A | B | Total |
|---|---|---|---|
| CA | 400 000 | 200 000 | 600 000 |
| Charges variables | 240 000 | 140 000 | 380 000 |
| **MCV** | **160 000** (40 %) | **60 000** (30 %) | 220 000 |
| Fixes spécifiques | 70 000 | 45 000 | 115 000 |
| **Marge / coût spécifique** | **90 000** | **15 000** | 105 000 |
| Fixes communes | | | 75 000 |
| **Résultat** | | | **30 000** |

**Le piège typique de l'énoncé :** en coûts complets, on répartit les 75 000
de communes au prorata du CA (2/3 – 1/3) → B reçoit 25 000 → résultat de B =
15 000 − 25 000 = **−10 000**. « Faut-il abandonner B ? »
**Non** : sans B, résultat = 90 000 − 75 000 = **15 000** au lieu de 30 000.
On perd exactement les 15 000 de marge sur coût spécifique de B.

**On abandonnerait B seulement si** sa marge sur coût spécifique était
**négative**, ou si la capacité libérée permettait de faire mieux ailleurs.

### Autres questions possibles
- **Seuil de rentabilité d'un produit** (couverture de ses propres fixes) :
  fixes spécifiques ÷ taux de MCV du produit. B : 45 000 / 0,30 = **150 000 €**.
- **SR global** avec la composition des ventes actuelle :
  (spécifiques + communes) ÷ taux de MCV global = 190 000 / (220 000/600 000)
  = 190 000 / 0,3667 = **518 182 €**.
- **Produit prioritaire** à développer : celui qui a le **taux de MCV le plus
  élevé** (ici A), ou, en cas de contrainte de capacité, la **MCV par unité de
  facteur rare** (par heure-machine par exemple).

---

## 3. Coûts complets condensés — le choix des unités d'œuvre (type MiniCas ET 2024)

### La chaîne, sans stocks
Coût de revient d'un produit =
**charges directes** (matière, MOD) + **charges indirectes imputées** via les
unités d'œuvre.

Pour chaque centre : **coût de l'UO = charges du centre ÷ nombre d'UO**, puis
charges imputées au produit = coût de l'UO × UO consommées par le produit.
Résultat = CA − coût de revient.

### Une bonne unité d'œuvre — 3 critères à citer
1. **Causale** : ce qui fait réellement varier les charges du centre.
2. **Mesurable** et suivie pour chaque produit.
3. **Homogène** : chaque UO représente la même consommation de ressources.

**Exemples :** heure de MOD (atelier manuel) · **heure-machine** (atelier
automatisé) · kg de matière achetée (approvisionnement) · nombre de lots ou
de commandes (lancement, réception) · unité vendue ou **100 € de CA**
(distribution — c'est alors une **assiette de frais**, pas une vraie UO).

### La démonstration que l'énoncé attend

Atelier : 60 000 € de charges indirectes. Deux produits.

| | A | B | Total |
|---|---|---|---|
| Heures de MOD | 2 000 | 1 000 | 3 000 |
| Heures-machine | 500 | 2 500 | 3 000 |

- **UO = heure de MOD** : 60 000 / 3 000 = 20 €/h → A **40 000**, B **20 000**
- **UO = heure-machine** : 60 000 / 3 000 = 20 €/h → A **10 000**, B **50 000**

Mêmes charges, mêmes produits : **le coût s'inverse selon l'UO**. Si l'atelier
est automatisé (ses charges = amortissements, énergie, maintenance des
machines), c'est l'**heure-machine** qui est causale. Avec l'heure de MOD, A
est **surévalué** et B **sous-évalué** : **subventionnement croisé**, et on
risque de fixer un prix de B trop bas, ou d'abandonner A à tort.

### Phrases de réflexion qui rapportent
- « Le coût complet n'est pas une donnée objective : il dépend des **clés de
  répartition** choisies. »
- « Le choix de l'UO doit refléter la **cause** de la consommation des
  ressources, sinon les coûts sont faussés. »
- « Quand les charges indirectes pèsent lourd et que les produits sont
  hétérogènes, une **UO unique** fausse les coûts → piste : plusieurs UO par
  centre, ou la **méthode ABC** (inducteurs par activité). »
- « Pour décider (garder, abandonner, fixer un prix plancher), le **coût
  complet** est trompeur → on raisonne en **MCV** et en **marge sur coût
  spécifique**. »

---

## Les 3 minutes avant d'entrer

- Direct costing : CV sur les **quantités vendues** ; tableau avec **%** ;
  **SR = CF ÷ taux** ; point mort = SR/CA × 12 ; levier = MCV / R.
- Contrôle : au SR, **MCV = CF**.
- Coûts spécifiques : MCV → − fixes spécifiques → **marge sur coût
  spécifique** → − communes **en total seulement**.
- **On garde un produit si marge sur coût spécifique > 0.**
- UO : **causale, mesurable, homogène** ; changer d'UO peut **inverser** la
  rentabilité apparente.
- Toujours **conclure par une phrase** de gestion sous chaque calcul.
