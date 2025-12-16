# 🗄️ NoSQL Notes

## 📋 À propos

Ce dépôt contient des notes et travaux pratiques sur les bases de données NoSQL, explorant différentes technologies et leurs cas d'usage.

## 📚 Contenu

### 🔴 [Redis](redis.md)

Base de données en mémoire ultra-rapide, idéale pour le cache et les données en temps réel.

- Installation avec Docker & Docker Compose
- Structures de données (listes, sets, hashes, sorted sets)
- Pub/Sub et cas d'usage pratiques

### 🍃 [MongoDB](mongodb.md)

Système de gestion de base de données orienté documents avec schéma flexible.

- Configuration via Docker Compose
- Import de données (sample datasets)
- Requêtes avancées et opérations CRUD

### 🗺️ [MapReduce MongoDB](map-reduce-mongodb.md)

Guide pratique sur l'utilisation de MapReduce dans MongoDB pour l'analyse de données.

- 15 exercices complets (comptage, statistiques, agrégations)
- Utilisation de Map, Reduce et Finalize
- Cas d'usage analytiques avancés
- Manipulation de tableaux et structures complexes

### 🔄 [Réplication MongoDB](replication-mongodb.md)

Guide complet sur la réplication dans MongoDB pour la haute disponibilité.

- Concepts de réplication et tolérance aux pannes
- Installation d'un Replica Set avec Docker
- Configuration et gestion des nœuds
- Failover automatique et élection de leader
- Questions & Réponses (46 questions couvrant tous les aspects)

### 🧩 [Partitionnement MongoDB](partitionnement-mongodb.md)

Guide complet sur le sharding dans MongoDB pour la scalabilité horizontale.

- Concepts du sharding et architecture distribuée
- Configuration d'un cluster MongoDB shardé avec Docker
- Shard keys et stratégies de partitionnement
- Chunks, splitting et balancer automatique
- Optimisation des requêtes sur cluster shardé
- Questions & Réponses (25 questions sur tous les aspects du sharding)

### 🛋️ [CouchDB](couchdb.md)

Base de données NoSQL orientée documents avec API HTTP/REST native.

- Installation et configuration avec Docker
- Interface web Fauxton
- Requêtes via API REST
- Vues MapReduce et Mango queries

<!-- ### 🔷 [Cassandra](cassandra.md)

Base de données distribuée hautement scalable, conçue pour gérer de grandes quantités de données.

- Déploiement avec Docker Compose
- Modélisation orientée requêtes
- CQL (Cassandra Query Language)
- Réplication et consistance -->

## 🚀 Démarrage rapide

Chaque fichier contient les instructions complètes pour :

- Configurer l'environnement avec Docker
- Importer les données nécessaires
- Exécuter les requêtes d'exemple

## 🛠️ Technologies

- **Docker** & **Docker Compose** pour l'orchestration
- **Redis** - Cache & base clé/valeur
- **MongoDB** - Base documentaire NoSQL
- **MongoDB Replica Set** - Réplication et haute disponibilité
- **CouchDB** - Base documentaire avec API REST
<!-- - **Cassandra** - Base orientée colonnes pour Big Data -->
