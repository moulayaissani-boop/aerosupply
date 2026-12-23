# AeroSupply — Journal de bord

Samir Moulay Aïssani · DataSuits · Module 7

[README du projet](../README.md) · [Fiche projet F08](F08-Projet-AeroSupply-Samir-Moulay-Aissani.docx)

## 23 décembre 2026 — Cadrage et étude de faisabilité

### Décision métier

Le responsable des achats cherche à déterminer pour quelles familles de produits il doit étudier en priorité des sources d’approvisionnement alternatives. Les statistiques françaises donnent un premier signal géographique. Pour évaluer l’exposition réelle d’AeroSupply, il faudra confronter ce signal aux commandes, aux fournisseurs et aux stocks de l’entreprise.

### Périmètre retenu

L’analyse porte sur les importations françaises mensuelles de janvier 2021 à décembre 2025, par pays partenaire et par famille. Les exportations sont hors périmètre.

| Famille | Code SH6 en 2021 | Code SH6 de 2022 à 2025 |
| --- | --- | --- |
| Pièces de turboréacteurs et de turbopropulseurs | 841191 | 841191 |
| Pneumatiques neufs pour aéronefs | 401130 | 401130 |
| Trains d’atterrissage et leurs parties | 880320 | 880720 |

Le titane et les radars ont été écartés. Au niveau SH6, les catégories étudiées regroupent plusieurs usages et ne permettent pas d’isoler les approvisionnements aéronautiques visés.

### Vérifications réalisées

- Les quatre extractions Eurostat Comext ont livré 8 275 observations en euros, agrégats géographiques compris. Pour chaque famille, le total mondial en valeur est présent sur les 60 mois.
- Les trains d’atterrissage couvrent 12 mois sous le premier code et 48 sous le second. Le traitement devra conserver les codes sources et rattacher les deux séries à une même famille.
- Le README et la fiche F08 ont été actualisés. La fiche est conservée dans `docs/`. Le doublon à la racine a été supprimé.

### Règles à appliquer dans le pipeline

1. Conserver les fichiers bruts. Vérifier l’unicité de la combinaison mois, partenaire, produit et indicateur avant le pivot.
2. Séparer les euros des masses. Multiplier les valeurs de `QUANTITY_IN_100KG` par 100 pour obtenir des kilogrammes.
3. Isoler `WORLD` comme total de référence. Ajouter les agrégats régionaux ou mondiaux aux pays compterait plusieurs fois les mêmes flux.
4. Identifier les codes géographiques particuliers avant de classer les partenaires. Suivre la part du total mondial attribuée à des pays identifiés.
5. Calculer le CR1 sur le total mondial et le HHI sur les parts recalculées entre pays identifiés. Comparer les HHI à couverture comparable. Pour une année, recalculer les parts sur les montants annuels.
6. Mesurer l’évolution en valeur par rapport au même mois de l’année précédente. Laisser le taux indéfini si la base est absente ou nulle.

### Prochaine séance

- [ ] Automatiser les quatre extractions Eurostat et reproduire les contrôles de couverture.
- [ ] Vérifier la signification de `QW` dans la nomenclature des partenaires.
- [ ] Comparer les montants avec ceux de la Douane française sur les périodes communes, à périmètre équivalent.
