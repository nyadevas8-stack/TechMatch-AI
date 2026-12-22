# 01 — DOCUMENT DE CADRAGE
## ReSecond AI — Système intelligent de recommandation d'ordinateurs reconditionnés

**Type de projet :** Projet personnel — Data Engineering, Data Science, Machine Learning & MLOps

---

## 1. Contexte et problématique

Le marché des ordinateurs reconditionnés propose aujourd'hui une grande diversité de produits, avec des caractéristiques techniques, des prix et des niveaux de qualité très variables. Malgré cette diversité, les utilisateurs rencontrent des difficultés pour identifier les équipements réellement adaptés à leurs besoins, à leurs usages et à leur budget.

La recherche repose généralement sur une comparaison manuelle de nombreuses offres, ce qui peut être long et complexe, notamment pour les personnes ne maîtrisant pas les caractéristiques techniques des ordinateurs.

**ReSecond AI** vise à répondre à cette problématique en développant un système intelligent capable d'accompagner les utilisateurs dans leur recherche et de leur proposer des recommandations personnalisées, pertinentes et explicables.

## 2. Objectifs du projet

L'objectif principal est de concevoir une plateforme intelligente de recommandation d'ordinateurs reconditionnés, capable d'exploiter des données produits et de comprendre les besoins exprimés par les utilisateurs en langage naturel.

Le système devra notamment permettre de :

- **Centraliser les données :** collecter et structurer des offres provenant de différentes sources afin de constituer un catalogue homogène d'ordinateurs reconditionnés.
- **Comprendre les besoins :** interpréter les demandes formulées en langage naturel et identifier les critères de recherche pertinents.
- **Personnaliser les recommandations :** sélectionner les ordinateurs correspondant aux préférences, aux contraintes techniques et au budget de chaque utilisateur.
- **Classer les résultats :** hiérarchiser les équipements selon leur adéquation avec les besoins exprimés.
- **Expliquer les recommandations :** générer des explications compréhensibles permettant de justifier la pertinence de chaque proposition.

## 3. Utilisateurs cibles

La plateforme s'adresse principalement aux particuliers souhaitant acquérir un ordinateur reconditionné adapté à leurs usages, sans nécessairement posséder de connaissances techniques approfondies.

Les utilisateurs ciblés comprennent notamment :

- Les étudiants recherchant un ordinateur adapté à leurs études et disposant d'un budget limité.
- Les développeurs et professionnels recherchant des configurations adaptées à leurs outils de travail.
- Les particuliers souhaitant un équipement polyvalent pour un usage quotidien.
- Les utilisateurs ayant des contraintes techniques ou budgétaires spécifiques.

## 4. Fonctionnalités attendues

Le système devra intégrer plusieurs fonctionnalités complémentaires :

1. **Catalogue de produits :** consultation d'ordinateurs reconditionnés avec leurs caractéristiques techniques, leurs prix, leur état et leurs informations commerciales.
2. **Recherche en langage naturel :** possibilité de décrire librement ses besoins sans devoir renseigner manuellement chaque critère technique.
3. **Analyse des besoins :** extraction des informations pertinentes de la requête afin de construire un profil de recherche exploitable.
4. **Recommandation intelligente :** identification des ordinateurs les plus adaptés à partir de méthodes de recommandation fondées sur les caractéristiques des produits et, lorsque les données le permettront, sur les interactions des utilisateurs.
5. **Classement personnalisé :** attribution d'un score de pertinence permettant de classer les produits selon leur adéquation avec la demande.
6. **Explicabilité :** génération d'un texte présentant les raisons pour lesquelles chaque ordinateur a été recommandé, notamment au regard du budget, des performances et de l'utilisation souhaitée.

## 5. Périmètre technique envisagé

Le projet sera développé selon une architecture orientée données, intégrant progressivement les différentes étapes du cycle de vie d'un système intelligent.

| Domaine | Technologies envisagées |
|---|---|
| Collecte et ingestion | Python, API REST |
| Stockage | PostgreSQL |
| Transformation | SQL, dbt |
| Orchestration | Apache Airflow |
| Analyse et préparation | Python, Pandas |
| Machine Learning | Scikit-learn |
| Recherche sémantique | NLP, embeddings |
| Intelligence générative | LLM |
| API applicative | FastAPI |
| Conteneurisation | Docker |
| Suivi et industrialisation | MLOps |

Ces technologies constituent une première orientation technique. Leur sélection définitive dépendra des besoins fonctionnels, des données disponibles et des contraintes de déploiement.

## 6. Résultat attendu

À terme, ReSecond AI devra proposer une solution fonctionnelle permettant à un utilisateur de décrire son besoin en langage naturel, d'obtenir une sélection d'ordinateurs reconditionnés classés par pertinence et de comprendre les raisons de chaque recommandation.

Au-delà du développement d'un algorithme de recommandation, le projet a pour ambition de mettre en œuvre une chaîne complète de valorisation des données, depuis leur collecte jusqu'à leur exploitation dans une application intelligente déployable et évolutive.
