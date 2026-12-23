<!--
  MODÈLE DE README — Pipeline Data, séquence 1, chapitre 5
  Les blocs comme celui-ci sont des consignes : GitHub ne les affiche pas.
  Remplace chaque [crochet] par ton texte, puis supprime les crochets.
  Repères Markdown : une ligne qui commence par # est un titre ; une ligne qui commence par - est une puce.
-->

# AeroSupply – Analyse des importations françaises de trois familles de produits aéronautiques

Comparer les importations françaises de pièces de moteurs, de pneumatiques et de trains d’atterrissage aéronautiques afin de prioriser la recherche de sources d’approvisionnement alternatives.

## 1. Le problème

- **Contexte** : AeroSupply est un équipementier aéronautique fictif implanté en France. L’entreprise souhaite identifier les familles de produits dont les approvisionnements présentent une forte concentration géographique.
Les données douanières permettent d’analyser les importations françaises, mais ne permettent pas de connaître la répartition des achats propres à AeroSupply.

- **Question centrale** : Comment analyser et comparer l’évolution de la répartition des importations françaises de pièces de moteurs, de pneumatiques et de trains d’atterrissage aéronautiques par pays fournisseur ?

  Pour prioriser la recherche de sources d’approvisionnement alternatives.

- **Utilisateur** : Le responsable des achats stratégiques d’AeroSupply utilise les indicateurs pour orienter ses recherches de fournisseurs alternatifs, après avoir confronté les résultats aux données internes de l’entreprise (commandes, stocks et fournisseurs).
## 2. Les données

| Source | Type | Ce qu'elle apporte |
| --- | --- | --- |
| [Eurostat – Comext](https://ec.europa.eu/eurostat) | API / CSV | Importations françaises mensuelles par pays partenaire et par catégorie de produits, en euros et en masse, de 2021 à 2025. |
| [Douane française – Le Kiosque](https://lekiosque.finances.gouv.fr/) | ZIP / CSV | Contrôle de cohérence des données Eurostat sur les périodes communes disponibles. |
### Périmètre de l'analyse

- Pays déclarant : France
- Flux : importations uniquement
- Période : janvier 2021 à décembre 2025
- Granularité : mensuelle
- Unités : euros (€) et kilogrammes (kg après conversion)

### Nomenclatures douanières étudiées

| Famille de produits | Code SH6 | Période |
| --- | --- | --- |
| Pièces de turboréacteurs et turbopropulseurs | 841191 | 2021–2025 |
| Pneumatiques neufs pour aéronefs | 401130 | 2021–2025 |
| Trains d'atterrissage et leurs parties | 880320 | 2021 |
| Trains d'atterrissage et leurs parties | 880720 | 2022–2025 |

### Points de vigilance méthodologiques

- Harmonisation des nomenclatures douanières modifiées en 2022.
- Exclusion des agrégats géographiques du détail par pays afin d'éviter les doubles comptages.
- Identification et traitement des partenaires géographiques non précisés.
- Conversion des masses exprimées en centaines de kilogrammes vers les kilogrammes.
- Contrôle de la couverture temporelle et géographique des données.

## 3. L'organisation du dépôt

<!-- Laisse cette liste telle quelle : elle décrit les dossiers créés au chapitre 3. -->
- `data/raw/` : les données brutes, telles que reçues, jamais modifiées
- `data/processed/` : les données nettoyées, prêtes pour l'analyse
- `notebooks/` : les notebooks Jupyter d'exploration et d'analyse
- `scripts/` : les scripts Python du projet
- `sql/` : les requêtes SQL
- `api/` : l'API du projet
- `dashboard/` : le tableau de bord interactif et ses captures d'écran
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
**Samir Moulay Aïssani** · Formation Data Analyst & IA · DataSuits · 2026
