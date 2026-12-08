# Techniques financières — le cours express

## Gaignette · 2 ECTS · écrit 1 h 30 · 100 % exercices · calculatrice autorisée

---

## L'épreuve, telle qu'elle est depuis 2022

**7 à 13 exercices courts, de 1 à 4 points, zéro question de cours.** Onze
types reviennent toujours. Si tu sais faire les onze, tu as la note.

**Ordre conseillé le jour J :** fais d'abord les exercices à 1 point
(intérêts, taux réel, qualification de rente, dates de valeur), garde le
**tableau d'amortissement** (3-4 points) pour quand tu es échauffé, mais ne le
laisse jamais en dernier.

---

## 1. Intérêts simples — placements courts

$$C_n = C_0\left(1 + i \times \frac{j}{\text{base}}\right) \qquad I = C_0 \times i \times \frac{j}{\text{base}}$$

- **Base 360** (année commerciale) **par défaut**, sauf si l'énoncé dit 365.
- **Compter les jours** : on exclut le jour de départ, on inclut le jour
  d'arrivée. Mois : janvier 31, février 28 (29), mars 31, avril 30, mai 31,
  juin 30, juillet 31, août 31, sept 30, oct 31, nov 30, déc 31.

**Exemples d'annales :**
- 10 000 € à 5 % du 21 janvier au 1er février 2022 : 11 jours →
  $10\,000(1 + 0{,}05 \times 11/360) = 10\,015{,}27$ €.
- 10 000 € à 5 % du 17 mars 2025 au 21 avril 2026, **base 365** :
  400 jours → $10\,000(1 + 0{,}05 \times 400/365) = 10\,547{,}95$ €.

## 2. Intérêts composés — capitalisation et actualisation

$$C_n = C_0(1+i)^n \qquad C_0 = C_n(1+i)^{-n} \qquad i = \left(\frac{C_n}{C_0}\right)^{1/n} - 1 \qquad n = \frac{\ln(C_n/C_0)}{\ln(1+i)}$$

**Exemples d'annales :**
- Taux pour **doubler en 8 ans** : $(1+i)^8 = 2$ → $i = 2^{1/8} - 1 = 9{,}05$ %.
- Placer $x$ maintenant et $x$ dans un an à 4 %, retirer 3 000 dans deux ans :
  $x(1{,}04)^2 + x(1{,}04) = 3\,000$ → $x(1{,}0816 + 1{,}04) = 3\,000$ →
  $x = 1\,414{,}03$ €.

**Méthode pour tout flux à des dates différentes : faire un axe du temps**,
ramener chaque flux à la **même date** (capitaliser vers la droite,
actualiser vers la gauche), écrire l'égalité.

## 3. Escompte d'un effet de commerce

$$E = V \times t \times \frac{j}{360} \qquad V_0 = V - E = V\left(1 - t \times \frac{j}{360}\right)$$

$V$ = valeur nominale, $j$ = jours entre la remise et l'échéance, **toujours
base 360**.

**Exemples d'annales :**
- 13 500 € à échéance du 23 février, remis le 20 janvier, 8,5 % :
  $j = 34$ → $E = 13\,500 \times 0{,}085 \times 34/360 = 108{,}37$ €,
  **$V_0 = 13\,391{,}63$ €**.
- Deux effets remis le 10 octobre à 7 % : 30 000 € au 14 novembre ($j = 35$)
  → 29 795,83 € ; 50 000 € au 13 décembre ($j = 64$) → 49 377,77 € ;
  **total reçu : 79 173,61 €** (le corrigé de l'annale écrit 79 173,30 : erreur d'addition).

**Piège :** l'escompte se **retranche** du nominal, il ne s'actualise pas en
composé.

## 4. Taux proportionnels et taux équivalents

| | Formule | S'utilise en |
|---|---|---|
| **Proportionnel** | $i_m = \dfrac{i_a}{12}$ · $i_s = \dfrac{i_a}{2}$ | intérêts **simples**, pratique bancaire courante (emprunts mensuels) |
| **Équivalent** | $(1+i_m)^{12} = 1+i_a$ → $i_m = (1+i_a)^{1/12} - 1$ | intérêts **composés** |

**Exemple :** emprunt remboursé par 18 mensualités à 3 % → taux mensuel
**proportionnel** $3\,\% / 12 = 0{,}25\,\%$.
**Exemple :** pour 6 % annuel, le mensuel **proportionnel** est $0{,}5\,\%$, le mensuel **équivalent** $(1{,}06)^{1/12} - 1 = 0{,}487\,\%$. Le proportionnel donne toujours un peu plus.

## 5. Taux actuariel

C'est le taux $i$ qui **égalise** ce qu'on reçoit et ce qu'on rend, actualisé.

**Exemple d'annale :** on prête 100, on reçoit 132 dans 2 ans :
$100 = 132(1+i)^{-2}$ → $i = \sqrt{1{,}32} - 1 = 14{,}891$ %.

**TAEG** (taux annuel effectif global) = taux actuariel calculé en
intégrant **tous les frais** (dossier, assurance), c'est le taux légal à
afficher.

## 6. Taux réel — relation de Fisher

$$1 + i_r = \frac{1 + i_n}{1 + \pi}$$

**Exemple d'annale :** nominal 5 %, inflation 3 % →
$i_r = 1{,}05/1{,}03 - 1 = 1{,}94$ %. **Pas 2 %** : l'approximation par
soustraction n'est pas la réponse attendue.

## 7. Typologie des rentes — 4 axes, toujours tous les quatre

| Axe | Possibilités |
|---|---|
| Nature | **certaine** / aléatoire |
| Montant | **constante** / variable |
| Durée | **temporaire** (nombre fini) / viagère (liée à la vie) / perpétuelle (infinie) |
| Versement | **à terme échu** (fin de période) / à terme à échoir (début) / différée (décalée) |

**Exemple d'annale :** 2 000 € à la fin de chaque année pendant 3 ans →
**certaine, constante, temporaire, à terme échu**.

## 8. Valeur d'une suite d'annuités constantes (fin de période)

$$V_0 = a \times \frac{1 - (1+i)^{-n}}{i} \qquad V_n = a \times \frac{(1+i)^n - 1}{i} \qquad a = V_0 \times \frac{i}{1 - (1+i)^{-n}}$$

$V_0$ = valeur **actuelle** (le capital emprunté), $V_n$ = valeur **acquise**
(l'épargne constituée).

**Annuités de début de période** (à échoir) : multiplier par $(1+i)$.

**Exemple d'annale :** 18 mensualités de 450 € à 3 % (donc 0,25 % par mois) :
$V_0 = 450 \times \dfrac{1 - 1{,}0025^{-18}}{0{,}0025} = 7\,910{,}79$ € (le corrigé arrondit à 7 910,78).

## 9. Tableaux d'amortissement d'emprunt — l'exercice le mieux payé

**Colonnes, toujours dans cet ordre :**

| Période | Capital dû début | Intérêts | Amortissement | Annuité | Capital dû fin |
|---|---|---|---|---|---|

**Les trois relations qui font tout le tableau :**
- **Intérêts** = capital dû début × taux
- **Annuité** = intérêts + amortissement
- **Capital dû fin** = capital dû début − amortissement (= capital dû début de
  la période suivante)

### Les quatre profils

**a) Amortissements constants** : amortissement $= \dfrac{C_0}{n}$ chaque
période → annuités **décroissantes**.
*1 000 000 € sur 5 ans à 10 %* : amortissement 200 000 ; intérêts 100 000,
80 000, 60 000, 40 000, 20 000 ; annuités 300 000 → 220 000.
**Total des intérêts : 300 000 €.**

**b) Annuités constantes** : on calcule d'abord $a = C_0 \dfrac{i}{1-(1+i)^{-n}}$,
puis pour chaque ligne : intérêts → amortissement $= a -$ intérêts. Les
amortissements **augmentent** (progression géométrique de raison $1+i$).

**c) In fine** : seulement les intérêts chaque période, tout le capital à la
dernière.
*Même emprunt* : 100 000 par an, puis 1 100 000 la 5e année.
**Total des intérêts : 500 000 €.**

**d) Avec franchise** — LE piège :
- **Franchise totale** : rien n'est payé, **les intérêts s'ajoutent au
  capital dû**.
- **Franchise d'amortissement** (partielle) : **on paie les intérêts**, pas le
  capital ; le capital dû ne bouge pas.

**Exemple d'annale (déc. 2025, 3 points)** : 50 000 € sur 5 semestres à 4 %
annuel (donc **2 % par semestre**) : 1 semestre de franchise totale, 2 de
franchise d'amortissement, puis 2 semestrialités constantes.

| Sem. | Capital dû | Intérêts | Amort. | Versement |
|---|---|---|---|---|
| 1 | 50 000,00 | 1 000,00 | 0 | **0** (franchise totale → capital passe à 51 000) |
| 2 | 51 000,00 | 1 020,00 | 0 | 1 020,00 |
| 3 | 51 000,00 | 1 020,00 | 0 | 1 020,00 |
| 4 | 51 000,00 | 1 020,00 | 25 247,52 | 26 267,52 |
| 5 | 25 752,48 | 515,05 | 25 752,48 | 26 267,52 (à 1 centime d'arrondi) |

Semestrialité : $51\,000 = s \times \dfrac{1 - 1{,}02^{-2}}{0{,}02}$ →
$s = 26\,267{,}52$ €.

**Question de réflexion classique (amortissements constants contre in fine)** :
*le coût est le même* (même taux). L'in fine fait payer **plus d'intérêts en
valeur absolue** (500 000 contre 300 000) **parce que le capital reste
emprunté plus longtemps**, pas parce qu'il est plus cher.

## 10. Coût d'un découvert bancaire

1. Reconstituer les **soldes** après chaque opération.
2. Pour chaque période débitrice : **nombre** = solde débiteur × nombre de
   jours.
3. **Intérêts débiteurs** = $\dfrac{\sum \text{nombres} \times t}{360}$.
4. **Commission du plus fort découvert** = plus fort solde débiteur **de
   chaque mois** × taux de commission.
5. **Coût total** = intérêts + commissions.

**Exemple d'annale (déc. 2025)** : soldes débiteurs 150 € × 28 j, 750 € × 7 j,
300 € × 12 j → nombres $4\,200 + 5\,250 + 3\,600 = 13\,050$ ;
intérêts $13\,050 \times 0{,}11 / 360 = 3{,}98$ € ; commissions (0,06 %)
juin 0,09 + juillet 0,45 + août 0,18 = 0,72 € ; **coût : 4,70 €**.

## 11. Dates de valeur sur livret — la règle de la quinzaine

| Opération | Date | Date de valeur |
|---|---|---|
| **Dépôt** | du 1er au 15 | le **16** du mois |
| **Dépôt** | du 16 à la fin du mois | le **1er du mois suivant** |
| **Retrait** | du 1er au 15 | le **1er** du mois |
| **Retrait** | du 16 à la fin du mois | le **16** du mois |

Toujours **défavorable au client** : l'argent travaille plus tard, et cesse
de travailler plus tôt.

**Intérêts d'un livret** : calculés par **quinzaines** (24 par an), capitalisés
le **31 décembre**.
**Exemple d'annale** : 3 810 € déposés le 4 juin 2022 → valeur au 16 juin →
13 quinzaines en 2022. Au 1er janvier 2024 :
$3\,810\,(1 + i \times 13/24)(1 + i)$ → **3 988,06 € à 3 %**, 3 910,45 € à 1,7 %.

---

## Les 2 minutes avant d'entrer

- **360** pour escompte, découvert et par défaut ; **365** seulement si
  l'énoncé le dit.
- Jours : on n'inclut pas le jour de départ.
- **Proportionnel** = diviser (simples) ; **équivalent** = racine (composés).
- **Fisher** : diviser, pas soustraire.
- **Rente** : les 4 axes, toujours.
- **Tableau** : intérêts = CD × i ; annuité = I + A ; CD suivant = CD − A.
- **Franchise totale** : les intérêts **s'ajoutent** au capital.
- In fine : plus d'intérêts **versés**, mais **même coût**.
- Découvert : **nombres** = solde × jours ; commission = **plus fort découvert
  de chaque mois**.
- Livret : dépôt → 16 ou 1er suivant ; retrait → 1er ou 16.
- Un axe du temps pour **chaque** exercice à flux multiples.
