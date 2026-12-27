# Cahier des charges – Attrition et fidélisation des clients bancaires

Dec 21, 2026 · @Odzounalo Ofou Hance Welandi Cruz

## 1. Contexte et objectif

Ce projet est le deuxième projet de portfolio, après l'analyse ferroviaire. Il est mené **en parallèle avec un camarade** : chacun réalise tout le projet de son côté, et nous faisons des points réguliers pour comparer nos avancées et débloquer les difficultés. Il vise les banques et établissements de microfinance du Gabon (BGFIBank, UGB, Orabank, Ecobank, BICIG, Finam, Loxia…). Le but est d'attirer leur attention avec une analyse qui parle de leur vrai problème : **garder leurs clients et en gagner de nouveaux**.

**Objectif :** comprendre pourquoi des clients quittent leur banque, ce qui fidélise ceux qui restent, et comment les Gabonais utilisent (ou évitent) les banques, la microfinance et le mobile money. On utilise la chaîne Python (pandas) → SQL → Power BI, puis on présente des résultats chiffrés et des recommandations, comme le ferait un analyste CRM ou marketing dans une banque.

**Pourquoi deux jeux de données :** les banques ne publient jamais les données de leurs clients (secret bancaire). Aucun fichier public ne donne les clients de plusieurs banques gabonaises. On combine donc :

- **Volet 1 – Les clients d'une banque** : un fichier de 10 000 clients d'une banque de détail, avec qui est parti, ses produits, ses réclamations, sa satisfaction et sa carte de fidélité. C'est le cœur de l'analyse de l'attrition.
- **Volet 2 – Le marché gabonais** : l'enquête de la Banque mondiale auprès de 1 020 Gabonais, qui dit qui a un compte dans une institution financière, qui utilise le mobile money, et **pourquoi** certains n'ont pas de compte (manque de confiance, trop cher, trop loin…).

Le volet 1 dit **ce qui fait partir un client**. Le volet 2 dit **à quoi ressemble le client gabonais et ce qui l'éloigne des banques**. Ensemble, ils donnent des recommandations concrètes pour une banque ou une microfinance au Gabon.

## 2. Problématique et questions d'analyse

**Titre du projet :** Pourquoi les clients quittent-ils leur banque, et comment les fidéliser ? Application au marché gabonais

**Problématique :**

> Quels profils de clients quittent leur banque, quels facteurs les retiennent, et que doit faire une banque gabonaise pour fidéliser ses clients face à la concurrence du mobile money ?

**Questions auxquelles le projet doit répondre :**

Volet 1 – Attrition (clients d'une banque)

1. Quel est le taux d'attrition, et comment varie-t-il selon le pays, l'âge, le sexe et l'ancienneté ?
2. Quels produits et comportements retiennent le client : nombre de produits, carte de crédit, client actif ou non, solde ?
3. Quel est le lien entre réclamation, satisfaction, type de carte de fidélité et départ ?
4. Quels segments de clients sont les plus à risque, et combien d'argent (solde) part avec eux ?

Volet 2 – Le client bancaire gabonais

5. Quelle part des Gabonais a un compte dans une institution financière (banque ou microfinance), un compte mobile money, ou aucun des deux ? Comment cela varie-t-il selon l'âge, le sexe, le revenu, l'éducation et l'emploi ?
6. Pourquoi les Gabonais sans compte n'en ont-ils pas ?
7. Pour épargner, emprunter et payer, les Gabonais passent-ils par la banque, par le mobile money ou par l'informel (tontine, famille) ?

**Hors périmètre :** la comparaison nommée des banques gabonaises entre elles (aucune donnée publique), leurs tarifs et leurs résultats financiers. Le volet 1 ne concerne pas une banque gabonaise : ses chiffres servent à identifier des **facteurs** d'attrition, pas à décrire le Gabon.

## 3. Jeux de données

### 3.1 Volet 1 – Bank Customer Churn

**Source :** [Bank Customer Churn](https://www.kaggle.com/datasets/radheshyamkollipara/bank-customer-churn) (Kaggle), fichier *Customer-Churn-Records.csv*. Banque fictive ou anonymisée, clients en France, en Espagne et en Allemagne.

**Une ligne = un client de la banque.** Ce n'est ni un compte, ni une transaction.

**À vérifier sur notre fichier :**

- [ ] Nombre de lignes et de colonnes (10 000 lignes et 18 colonnes attendues)
- [ ] Pas de date dans le fichier : on ne sait pas à quel moment le client est parti
- [ ] Valeurs vides (normalement aucune)
- [ ] Nombre de clients avec un solde à 0

**Dictionnaire des colonnes** (à confirmer avec le fichier) :

| Colonne | Signification | Type | Valeurs / exemple |
| --- | --- | --- | --- |
| RowNumber | Numéro de ligne | Nombre | Inutile, à supprimer |
| CustomerId | Identifiant du client | Nombre | Un par ligne |
| Surname | Nom de famille | Texte | Inutile, à supprimer |
| CreditScore | Score de crédit | Nombre | 350 – 850 |
| Geography | Pays du client | Catégorie | France, Spain, Germany |
| Gender | Sexe | Catégorie | Male, Female |
| Age | Âge | Nombre | 18 – 92 |
| Tenure | Ancienneté dans la banque (années) | Nombre | 0 – 10 |
| Balance | Solde du compte | Nombre | En euros, 0 possible |
| NumOfProducts | Nombre de produits détenus | Nombre | 1 – 4 |
| HasCrCard | A une carte de crédit | Oui/Non | 1, 0 |
| IsActiveMember | Client actif | Oui/Non | 1, 0 |
| EstimatedSalary | Salaire estimé | Nombre | En euros |
| Exited | **A quitté la banque** | Oui/Non | 1, 0 |
| Complain | A déposé une réclamation | Oui/Non | 1, 0 |
| Satisfaction Score | Note de satisfaction | Nombre | 1 – 5 |
| Card Type | Niveau de carte de fidélité | Catégorie | SILVER, GOLD, PLATINUM, DIAMOND |
| Point Earned | Points de fidélité gagnés | Nombre | — |

**Points d'attention :**

- *Complain* et *Exited* sont presque identiques (presque tous les clients qui ont réclamé sont partis). C'est un résultat fort à montrer, mais il ne faut pas s'en servir seul : on analyse aussi les autres facteurs, **chez les clients sans réclamation**.
- Une corrélation n'est pas une cause : « les clients à 1 produit partent plus » ne prouve pas qu'ajouter un produit les retient. À formuler avec prudence.
- Les montants sont en euros : on les laisse en euros, on ne les convertit pas en FCFA pour ne pas faire croire qu'il s'agit d'une banque gabonaise.

### 3.2 Volet 2 – Global Findex 2021, Gabon

**Source :** [Gabon – Global Findex Database 2021](https://microdata.worldbank.org/index.php/catalog/4643) (Banque mondiale), fichier *micro\_gab.dta*. Enquête par téléphone menée par Gallup du 4 au 16 novembre 2021, en français et en fang.

**Accès :** inscription gratuite sur le site Microdata de la Banque mondiale, puis téléchargement. Le fichier est au format Stata (*.dta*) : pandas le lit directement avec `pd.read_stata()`. Citer la source dans le README (Demirgüç-Kunt et al., 2022, *The Global Findex Database 2021*, Banque mondiale).

**Une ligne = un Gabonais interrogé (15 ans et plus).** 1 020 personnes.

**À vérifier sur notre fichier :**

- [ ] 1 020 lignes et environ 120 colonnes
- [ ] Codage des réponses (1 = oui, 2 = non, 3 = ne sait pas, 4 = refus…) : à lire dans la documentation
- [ ] Questions posées seulement à une partie des personnes (ex. raisons de ne pas avoir de compte : seulement aux personnes sans compte) → vides légitimes

**Colonnes retenues** (sur environ 120) :

| Colonne | Signification |
| --- | --- |
| wgt | Poids de la personne (pour que les résultats représentent tout le Gabon) |
| female, age, educ, inc\_q, emp\_in | Sexe, âge, éducation, quintile de revenu, a un emploi |
| account | A un compte (institution financière ou mobile money) |
| account\_fin | A un compte dans une **institution financière** (banque, microfinance…) |
| account\_mob | A un compte **mobile money** |
| fin2, fin7 | A une carte de débit, une carte de crédit |
| fin5, fin6 | Utilise son téléphone ou internet pour accéder à son compte |
| fin9, fin10 | A fait un dépôt, un retrait |
| fin11a – fin11h | **Raison de ne pas avoir de compte** : trop loin, trop cher, pas de papiers, **pas confiance**, religion, pas assez d'argent, un proche en a déjà un, pas besoin |
| saved, fin17a, fin17a1, fin17b | A épargné ; via une institution financière, via mobile money, via une tontine |
| borrowed, fin22a, fin22b, fin22c | A emprunté ; à une institution financière, à la famille, à une tontine |
| fin32, fin34a, fin34b, fin34d | Reçoit un salaire ; sur un compte, sur le téléphone, en espèces |
| fin30, fin31a, fin31b, fin31c | Paie ses factures ; par compte, par téléphone, en espèces |

**Points d'attention :**

- La microfinance n'a pas de colonne à part : elle est comprise dans *account\_fin* (« institution financière »).
- **Toujours utiliser le poids `wgt`** pour calculer les pourcentages. Sans lui, les chiffres ne représentent pas le Gabon.
- 1 020 personnes, c'est peu pour des sous-groupes : ne pas découper plus fin que 2 variables à la fois (ex. sexe × revenu).

## 4. Indicateurs à calculer

| Indicateur | Définition / calcul | Question |
| --- | --- | --- |
| **Volet 1** | | |
| Nombre de clients | Nombre de lignes | Vue d'ensemble |
| Taux d'attrition (%) | Clients avec Exited = 1 / total des clients | Q1 |
| Taux d'attrition par segment (%) | Taux d'attrition par pays, sexe, tranche d'âge, ancienneté | Q1 |
| Taux d'attrition par nombre de produits (%) | Taux d'attrition pour 1, 2, 3 et 4 produits | Q2 |
| Écart actif / inactif (points) | Taux d'attrition des inactifs − taux des actifs | Q2 |
| Taux d'attrition des réclamants (%) | Exited = 1 parmi les clients avec Complain = 1 | Q3 |
| Satisfaction moyenne | Moyenne de Satisfaction Score, partis vs restés | Q3 |
| Taux d'attrition par type de carte (%) | Taux d'attrition pour SILVER, GOLD, PLATINUM, DIAMOND | Q3 |
| Solde perdu (€) | Somme de Balance des clients partis | Q4 |
| Part du solde perdue (%) | Solde perdu / solde total | Q4 |
| **Volet 2** (tous pondérés par wgt) | | |
| Taux de bancarisation (%) | account\_fin = oui / total | Q5 |
| Taux d'utilisation du mobile money (%) | account\_mob = oui / total | Q5 |
| Répartition des profils (%) | Banque seule / mobile money seul / les deux / aucun | Q5 |
| Taux de bancarisation par segment (%) | Par sexe, âge, revenu, éducation, emploi | Q5 |
| Raisons de ne pas avoir de compte (%) | Part de chaque raison fin11a–h parmi les personnes sans compte en institution financière | Q6 |
| Canal d'épargne et d'emprunt (%) | Institution financière vs mobile money vs informel | Q7 |
| Canal de paiement des salaires et factures (%) | Compte vs téléphone vs espèces | Q7 |

## 5. Démarche

Six étapes, dans l'ordre. On ne passe à la suivante que lorsque la précédente est terminée.

1. **Comprendre les données** (pandas)
   - Volet 1 : taille, types, distribution de chaque colonne, taux d'attrition global.
   - Volet 2 : lire la documentation de l'enquête, comprendre le codage des réponses, vérifier les vides légitimes.
   - Résultat : dictionnaires des colonnes vérifiés (section 3).
2. **Nettoyer et préparer** (pandas)
   - Volet 1 : supprimer RowNumber et Surname, créer les tranches d'âge (18–29, 30–39, 40–49, 50–59, 60+), les tranches d'ancienneté, un indicateur « solde nul », un libellé lisible pour Exited (Parti / Resté). Exporter *clients\_banque\_clean.csv*.
   - Volet 2 : garder les colonnes de la section 3.2, recoder les réponses en Oui / Non / Ne sait pas, traduire les libellés en français, créer la colonne « profil » (banque seule, mobile money seul, les deux, aucun). Exporter *findex\_gabon\_clean.csv*.
3. **Calculer les indicateurs** (SQL)
   - Charger les deux fichiers propres dans une base SQLite (deux tables séparées, sans lien entre elles).
   - Écrire une requête par indicateur de la section 4.
4. **Construire le tableau de bord** (Power BI)
   - Page 1 – Attrition, vue d'ensemble : nombre de clients, taux d'attrition, solde perdu, attrition par pays, âge, sexe.
   - Page 2 – Ce qui retient le client : nombre de produits, client actif, carte de crédit, ancienneté, réclamations, satisfaction, carte de fidélité.
   - Page 3 – Segments à risque : tableau des segments les plus à risque et solde associé.
   - Page 4 – Le client bancaire gabonais : bancarisation vs mobile money, profils, raisons de ne pas avoir de compte, canaux d'épargne et d'emprunt.
   - Filtres : pays, sexe, tranche d'âge (pages 1 à 3) ; sexe, tranche d'âge, revenu (page 4).
5. **Rédiger la synthèse**
   - Réponse à la problématique en 2 phrases.
   - 3 à 5 résultats chiffrés (au moins 1 par volet).
   - 2 ou 3 recommandations pour une banque ou une microfinance gabonaise, qui relient les deux volets. Exemple de forme : « Les clients à 1 seul produit partent X fois plus → proposer un 2e produit dès l'ouverture » ; « X % des Gabonais sans compte disent ne pas faire confiance aux banques → … ».
6. **Publier**
   - Dossier GitHub personnel avec README.
   - Post LinkedIn avec captures et lien GitHub.
   - Ligne ajoutée dans la rubrique « Projets » du CV.

**Bonus facultatif :** le Findex 2021 existe aussi pour le Cameroun et le Congo. Ajouter ces deux pays sur la page 4 permet de comparer le Gabon à ses voisins de la CEMAC.

## 6. Organisation avec mon camarade

Chacun réalise **tout le projet de son côté** : son propre notebook, ses requêtes SQL, son tableau de bord, son dépôt GitHub et son post LinkedIn. On ne se partage pas le travail : chacun doit pouvoir expliquer tout le projet en entretien.

On se retrouve à **chaque fin d'étape** du planning (section 8) pour un point d'environ 1 heure.

**Déroulé d'un point :**

1. Chacun montre où il en est (5 min chacun).
2. On compare les chiffres clés de l'étape. S'ils sont différents, on cherche pourquoi : c'est la meilleure façon de trouver une erreur.
3. Chacun présente ses blocages, et on cherche la solution ensemble.
4. On fixe ce que chacun doit avoir fini pour le prochain point.

**Chiffres à comparer à chaque point :**

| Point | Après l'étape | Chiffres à comparer |
| --- | --- | --- |
| 1 | Comprendre les données | Nombre de lignes et de colonnes des deux fichiers, taux d'attrition global, codage des réponses Findex |
| 2 | Nettoyer et préparer | Nombre de lignes après nettoyage, tranches d'âge, taux de bancarisation du Gabon (pondéré) |
| 3 | Tableau de bord | Les indicateurs de la section 4 : mêmes valeurs ? Échange de captures et avis sur la lisibilité |
| 4 | Requêtes SQL | Résultats des requêtes = valeurs du tableau de bord ? |
| 5 | Synthèse | Chacun lit la synthèse de l'autre et donne son avis sur les recommandations |

**Ce qui doit rester personnel :** la mise en forme du tableau de bord, la rédaction de la synthèse et les recommandations. Deux portfolios identiques se remarqueraient si un même recruteur voit les deux candidatures. On peut s'inspirer de l'autre, mais pas copier.

## 7. Livrables

| # | Livrable | Contenu | Outil |
| --- | --- | --- | --- |
| 1 | README | Problématique, sources, dictionnaires des colonnes, démarche, résultats, captures | Markdown (GitHub) |
| 2 | Notebooks de préparation | Un par volet : exploration, nettoyage, export | Python / pandas |
| 3 | Requêtes SQL | Base de données + un fichier de requêtes pour les indicateurs | SQLite |
| 4 | Tableau de bord | 4 pages + captures ou export PDF | Power BI |
| 5 | Synthèse | 1 page : réponse à la problématique, résultats chiffrés, recommandations | Dans le README |
| 6 | Post LinkedIn | Problématique, captures, 3 résultats clés, lien GitHub | LinkedIn |

**Organisation du dossier GitHub :**

```
attrition-fidelisation-bancaire/
├── README.md                                ← livrables 1 et 5
├── data/
│   ├── Customer-Churn-Records.csv           ← volet 1, brut
│   ├── clients_banque_clean.csv             ← volet 1, nettoyé
│   └── findex_gabon_clean.csv               ← volet 2, nettoyé (le .dta brut ne se redistribue pas : mettre le lien)
├── notebooks/
│   ├── 01_attrition_exploration_nettoyage.ipynb
│   └── 02_findex_gabon_exploration_nettoyage.ipynb
├── sql/
│   └── indicateurs.sql                      ← livrable 3
└── dashboard/
    ├── attrition_fidelisation.pbix          ← livrable 4
    └── captures/
```

Avant de publier le fichier Findex nettoyé, relire les conditions d'utilisation de la Banque mondiale. Si elles interdisent la redistribution, ne publier que les résultats agrégés et le code.

## 8. Planning

Objectif : projet publié mi-janvier 2027. Le SQL passe après Power BI si le temps manque. Un point avec mon camarade à la fin de chaque étape.

| Étape | Dates | Point avec mon camarade | Statut |
| --- | --- | --- | --- |
| 1. Comprendre les données | 22 – 24 déc. | Point 1 : 24 déc. | À faire |
| 2. Nettoyer et préparer | 26 – 29 déc. | Point 2 : 29 déc. | À faire |
| 4. Tableau de bord Power BI | 30 déc. – 5 janv. | Point 3 : 5 janv. | À faire |
| 3. Requêtes SQL | 6 – 8 janv. | Point 4 : 8 janv. | À faire |
| 5. Synthèse | 9 – 10 janv. | Point 5 : 10 janv. | À faire |
| 6. GitHub, LinkedIn et CV | 11 – 12 janv. | — | À faire |

À la fin, je dois connaître par cœur 3 résultats chiffrés, le profil du client le plus à risque et 1 recommandation pour une banque gabonaise.
