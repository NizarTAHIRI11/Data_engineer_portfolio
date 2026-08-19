# Data Engineer Portfolio — Nizar TAHIRI

Bienvenue sur mon portfolio Data Engineering.

Ce portfolio présente les principaux projets réalisés au cours de mon parcours, depuis l’ingestion et le stockage des données jusqu’au traitement distribué, à l’orchestration, au cloud, au Machine Learning et aux systèmes RAG.

## Compétences principales

**Data Engineering**
- Python, SQL
- PostgreSQL, MongoDB, DuckDB
- Airbyte, dbt
- Apache Airflow, Kestra
- Kafka / Redpanda
- PySpark / Structured Streaming

**Cloud & déploiement**
- AWS RDS
- AWS ECS / CloudWatch
- Google Cloud Run
- Docker / Docker Compose

**Machine Learning & IA**
- Scikit-learn
- BentoML
- NLP
- Embeddings
- FAISS
- LangChain
- Mistral
- Retrieval-Augmented Generation (RAG)

---

# Projets

## 1. Healthcare CSV → MongoDB Pipeline

**Objectif :** migrer et fiabiliser un dataset médical depuis un fichier CSV vers MongoDB.

**Réalisations :**
- nettoyage et validation des données ;
- suppression des doublons et contrôle des valeurs manquantes ;
- transformation CSV → documents JSON ;
- migration vers MongoDB ;
- création d’index pour optimiser les recherches ;
- tests CRUD ;
- conteneurisation avec Docker Compose.

**Technologies :** Python, Pandas, MongoDB, PyMongo, Docker.

**Compétences démontrées :** ingestion, nettoyage, stockage NoSQL, indexation, tests et conteneurisation.

[Voir le projet](https://github.com/NizarTAHIRI11/healthcare-csv-mongodb-pipeline)

---

## 2. Weather Data Pipeline — dbt, PostgreSQL & AWS

**Objectif :** construire un pipeline ELT multi-sources pour collecter, transformer et stocker des données météorologiques.

**Architecture :**

`APIs météo → Airbyte → PostgreSQL / AWS RDS → dbt → Data Warehouse`

**Réalisations :**
- ingestion automatisée de plusieurs sources météo ;
- stockage PostgreSQL sur AWS RDS ;
- organisation dbt en couches `staging → intermediate → marts` ;
- modélisation en étoile ;
- tests de qualité `not_null`, `unique` et `relationships` ;
- documentation et lineage dbt ;
- environnement reproductible avec Docker.

**Technologies :** Airbyte, PostgreSQL, AWS RDS, dbt, Docker, Python.

**Compétences démontrées :** ELT, modélisation analytique, qualité des données, cloud et transformation SQL.

[Voir le projet](https://github.com/NizarTAHIRI11/weather-data-pipeline-dbt-postgres-aws)

---

## 3. VinFlow — Pipeline d’orchestration

**Objectif :** automatiser la réconciliation des données commerciales provenant d’un ERP et d’un CMS.

**Architecture :**

`ERP / CMS → nettoyage → contrôles qualité → fusion → agrégation → reporting`

**Réalisations :**
- orchestration complète avec Kestra ;
- traitements SQL avec DuckDB ;
- contrôles des doublons, valeurs manquantes et jointures ;
- calcul automatisé du chiffre d’affaires ;
- détection de produits premium avec Python ;
- exécution mensuelle planifiée.

**Résultats :**
- 714 produits réconciliés ;
- contrôles qualité intégrés au workflow ;
- rapports générés automatiquement.

**Technologies :** Kestra, DuckDB, Python, Docker.

**Compétences démontrées :** orchestration, automatisation, SQL, qualité et fiabilité des pipelines.

[Voir le projet](https://github.com/NizarTAHIRI11/vinflow)

---

## 4. Pipeline ETL Streaming — Redpanda & PySpark

**Objectif :** construire un pipeline de traitement temps réel pour des tickets clients générés en continu.

**Architecture :**

`Producer Python → Redpanda → PySpark Structured Streaming → résultats JSON`

**Réalisations :**
- génération continue de tickets ;
- ingestion temps réel avec Redpanda ;
- traitement distribué avec PySpark Structured Streaming ;
- transformation et agrégation du flux ;
- génération de résultats par type, priorité, ville et équipe ;
- supervision avec Redpanda Console ;
- infrastructure entièrement conteneurisée.

**Technologies :** Python, Redpanda, PySpark, Structured Streaming, Docker.

**Compétences démontrées :** streaming, traitement distribué, Kafka-compatible messaging et supervision.

[Voir le projet](https://github.com/NizarTAHIRI11/Pipeline_ETL_streaming_redpanda_pyspark)

---

## 5. Sport Data Solution — Pipeline Data Engineering de bout en bout

**Objectif :** construire une architecture complète combinant batch, streaming, transformation, orchestration et restitution BI.

**Architecture :**

`Sources RH / sport → Python → Batch + Kafka → PostgreSQL → dbt → Airflow → Slack / Power BI`

**Réalisations :**
- ingestion d’un historique en batch ;
- traitement des activités du jour en streaming via Kafka ;
- organisation PostgreSQL en `raw → staging → analytics` ;
- règles métier et tests avec dbt ;
- orchestration avec Apache Airflow ;
- notifications Slack automatisées ;
- dashboard Power BI ;
- environnement Docker Compose reproductible.

**Compétences démontrées :** architecture Data de bout en bout, batch, streaming, orchestration, qualité, automatisation et BI.

[Voir le projet](https://github.com/NizarTAHIRI11/sport_data_pipeline-ingestion_to_PowerBi)

---

## 6. Seattle Building Energy Prediction

**Objectif :** prédire la consommation énergétique des bâtiments non résidentiels de Seattle à partir de leurs caractéristiques structurelles.

**Réalisations :**
- analyse exploratoire et nettoyage des données ;
- feature engineering ;
- comparaison de plusieurs modèles de Machine Learning ;
- optimisation avec GridSearchCV ;
- évaluation avec R², MAE et RMSE ;
- exposition du modèle via une API BentoML ;
- conteneurisation avec Docker ;
- déploiement sur Google Cloud Run.

**Technologies :** Python, Pandas, Scikit-learn, BentoML, Docker, Google Cloud Run.

**Compétences démontrées :** Machine Learning, optimisation, API de modèle, conteneurisation et déploiement cloud.

[Voir le projet](https://github.com/NizarTAHIRI11/Seattle_building_energy_prediction)

---

## 7. Puls-Events — Assistant de recommandation RAG

**Objectif :** développer un POC capable de recommander des événements culturels à partir des données OpenAgenda et de requêtes en langage naturel.

**Architecture :**

`OpenAgenda → preprocessing → embeddings Mistral → FAISS → LangChain → Mistral LLM → réponse`

**Réalisations :**
- collecte automatique des événements OpenAgenda ;
- nettoyage et filtrage géographique et temporel ;
- génération d’embeddings avec Mistral ;
- indexation vectorielle avec FAISS ;
- orchestration du RAG avec LangChain ;
- génération des réponses avec Mistral ;
- tests unitaires du pipeline ;
- interface chatbot fonctionnelle.

**Technologies :** Python, OpenAgenda API, Mistral, FAISS, LangChain, NLP, RAG.

**Compétences démontrées :** NLP, embeddings, bases vectorielles, recherche sémantique, RAG et intégration LLM.

[Voir le projet](https://github.com/NizarTAHIRI11/puls-events-rag-assistant)

---

# Progression du parcours

```text
Ingestion
   ↓
Stockage
   ↓
Transformation
   ↓
Qualité des données
   ↓
Orchestration
   ↓
Batch & Streaming
   ↓
Cloud
   ↓
Machine Learning
   ↓
NLP / RAG / IA générative
```

Ces projets illustrent ma capacité à intervenir sur différentes étapes du cycle de vie de la donnée : collecte, transformation, stockage, automatisation, traitement temps réel, déploiement et exploitation de systèmes Data et IA.

---

## Projet POC → MVP

Le projet Puls-Events se poursuit par une étude de transformation du POC RAG vers un **MVP scalable et exploitable en production**, intégrant notamment :

- mémoire conversationnelle ;
- contexte géographique dynamique ;
- recherche web en temps réel ;
- architecture cloud AWS ;
- monitoring et KPI ;
- maîtrise des coûts BUILD et OPEX.

---

## GitHub

**Nizar TAHIRI**  
Data Engineer

GitHub : https://github.com/NizarTAHIRI11