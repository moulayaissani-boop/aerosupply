<!--
  MODÈLE DE README — Pipeline Data, séquence 1, chapitre 5
  Les blocs comme celui-ci sont des consignes : GitHub ne les affiche pas.
  Remplace chaque [crochet] par ton texte, puis supprime les crochets.
  Repères Markdown : une ligne qui commence par # est un titre ; une ligne qui commence par - est une puce.
-->

# AeroSupply – Analyse des importations françaises de pièces de moteurs aéronautiques


Analyser l’évolution de la répartition des importations françaises par pays fournisseur afin de prioriser la recherche de sources d’approvisionnement alternatives.
## 1. Le problème

- **Contexte** : AeroSupply est un équipementier aéronautique fictif implanté en France. L’entreprise souhaite suivre l’évolution de la répartition géographique des importations françaises de pièces de moteurs aéronautiques afin d’anticiper les risques liés à une forte concentration des approvisionnements. Les données douanières permettent d’analyser les importations françaises, mais ne permettent pas de connaître la répartition des achats propres à AeroSupply.

- **Question centrale** : Comment analyser et comparer l’évolution de la répartition des importations françaises de pièces de moteurs, de pneumatiques et de trains d’atterrissage aéronautiques par pays fournisseur ?

  Pour prioriser la recherche de sources d’approvisionnement alternatives.

- **Utilisateur** : Le responsable des achats stratégiques d’AeroSupply utilise les indicateurs pour orienter ses recherches de fournisseurs alternatifs, après avoir confronté les résultats aux données internes de l’entreprise (commandes, stocks et fournisseurs).
## 2. Les données

<!-- Une ligne par source envisagée, comme dans ta fiche projet. -->
| Source | Type | Ce qu'elle apporte |
| --- | --- | --- |
| [Nom de la source et qui la publie] | [CSV, Excel, site web, API, base de données] | [Les données utiles au projet] |
| [Nom de la source et qui la publie] | [Type] | [Les données utiles au projet] |

## 3. L'organisation du dépôt

<!-- Laisse cette liste telle quelle : elle décrit les dossiers créés au chapitre 3. -->
- `data/raw/` : les données brutes, telles que reçues, jamais modifiées
- `data/processed/` : les données nettoyées, prêtes pour l'analyse
- `notebooks/` : les notebooks Jupyter d'exploration et d'analyse
- `scripts/` : les scripts Python du projet
- `sql/` : les requêtes SQL
- `api/` : l'API du projet
- `dashboard/` : le rapport Power BI et ses captures d'écran
- `docs/` : la fiche projet et les documents du projet

## 4. L'avancement

<!-- Les étapes de ton projet. La première est faite. Tu cocheras les suivantes une fois le module terminé, quand tu appliqueras chaque méthode à ton projet : remplace alors [ ] par [x]. -->
- [x] Sujet choisi, dossiers créés, dépôt publié
- [ ] Collecte des données
- [ ] Requêtes SQL
- [ ] Nettoyage et dataset final
- [ ] Stockage en base
- [ ] API
- [ ] Analyse et tableau de bord

---
[Ton prénom et ton nom] · Formation Data Analyst & IA · DataSuits
