# 📘 Redis (NoSQL)

## 🧭 Sommaire

1. Introduction  
2. Vidéos de référence  
3. Les familles de bases de données NoSQL  
4. Présentation générale de Redis  
5. Installation et exécution de Redis avec Docker  
6. Déploiement de Redis avec Docker Compose  
7. Manipulations réalisées avec Redis  

---

## 1. Introduction

Dans ce TP, nous étudions Redis à travers plusieurs manipulations guidées par des tutoriels vidéos, tout en le replaçant dans le contexte général des bases de données NoSQL.

L'objectif du travail est de comprendre son fonctionnement, d'expérimenter les principales commandes vues en séance, et d'explorer des fonctionnalités plus avancées non directement abordées dans les vidéos.

Redis est ici utilisé via Docker afin d'obtenir un environnement propre, réplicable et facile à gérer.

### 1.1 Vidéos de référence

Les manipulations s'appuient sur trois vidéos d'introduction :

1. [Introduction à Redis](https://www.youtube.com/watch?v=qeEY4giT3RM)
2. [Manipulation des ensembles ordonnés (*sorted sets*) et des hashes](https://www.youtube.com/watch?v=cYjx5WSeA9U)
3. [Démonstration du mécanisme *Publish/Subscribe*](https://www.youtube.com/watch?v=Y0bgXojSBNw&t=6s)

---

## 2. Les familles de bases de données NoSQL

Les bases NoSQL se divisent en quatre grandes catégories, chacune répondant à des besoins spécifiques.

### 2.1 Bases clé/valeur  

**Exemples :** Redis, Memcached

**Principes :**

- Stockage très simple sous forme *clé → valeur*  
- Rapidité extrême pour les lectures/écritures  
- Souvent utilisées pour le cache ou les sessions  

### 2.2 Bases documentaires  

**Exemples :** MongoDB, CouchDB

**Caractéristiques :**

- Stockage sous forme de documents (JSON/BSON)  
- Schéma flexible  
- Adaptées aux applications web et aux données hétérogènes  

### 2.3 Bases orientées colonnes  

**Exemples :** Apache Cassandra, HBase

**Caractéristiques :**

- Optimisées pour les très grands volumes  
- Excellente scalabilité horizontale  
- Utilisées dans les systèmes analytiques et le Big Data  

### 2.4 Bases orientées graphe  

**Exemples :** Neo4j, ArangoDB

**Caractéristiques :**

- Centrées sur les relations et les parcours de graphes  
- Adaptées aux réseaux sociaux, recommandations, fraude, etc.  

---

## 3. Présentation générale de Redis

Redis (*Remote Dictionary Server*) est une base clé/valeur en mémoire, particulièrement performante, mais dont les structures internes vont bien au-delà des simples paires clé/valeur.

### 3.1 Points essentiels

- Stockage en mémoire avec persistance optionnelle (AOF, RDB)  
- Prise en charge de nombreuses structures : listes, ensembles, zsets, hashes, bitmaps, HyperLogLog, streams  
- Très faible latence, adaptée aux scénarios temps réel  
- Peut servir de cache, de file de messages ou de système de pub/sub  

### 3.2 Fonctionnalités avancées étudiées

En complément des vidéos, plusieurs mécanismes puissants de Redis méritent d'être mentionnés :

- **Transactions atomiques** via `MULTI/EXEC`  
- **Clustering** et haute disponibilité via Redis Cluster  
- **Scripts Lua** exécutés côté serveur  
- **HyperLogLog** pour l'estimation d'ensembles volumineux  

---

## 4. Installation et exécution de Redis avec Docker

Redis a été lancé grâce à Docker pour éviter toute installation locale et faciliter la reproductibilité.

### 4.1 Téléchargement de l'image Redis

```bash
docker pull redis
```

### 4.2 Lancement d'un conteneur Redis

```bash
docker run -d --name redis-server -p 6379:6379 redis
```

Le serveur Redis est alors accessible sur le port `6379`.

### 4.3 Connexion au client Redis

```bash
docker exec -it redis-server redis-cli
```

Un simple test :

```bash
SET key1 "Hello Redis"
GET key1
```

---

## 5. Déploiement de Redis avec Docker Compose

Afin d'ajouter la persistance AOF et de centraliser la configuration, nous avons également utilisé `docker-compose` :

```yaml
services:
    redis:
        image: redis
        container_name: redis
        ports:
            - "6379:6379"
        volumes:
            - redis_data:/data
        command: ["redis-server", "--appendonly", "yes"]
        restart: unless-stopped

volumes:
    redis_data:
        driver: local

```

Démarrage :

```bash
docker compose up -d
```

Arrêt :

```bash
docker compose down
```

---

## 6. Manipulations réalisées avec Redis

Les sections suivantes résument les commandes expérimentées durant le TP.

### 6.1 Gestion des clés

#### 6.1.1 Créer une clé

```bash
SET key1 "Hello"
```

#### 6.1.2 Lire une clé

```bash
GET key1
```

#### 6.1.3 Supprimer une clé

```bash
DEL key1
```

### 6.2 Compteur de visiteurs

```bash
SET visitors 0
INCR visitors
DECR visitors
```

### 6.3 Listes

#### 6.3.1 Ajout d'éléments

```bash
RPUSH courses "Data"
RPUSH courses "Maths"
```

#### 6.3.2 Lecture

```bash
LRANGE courses 0 -1
```

### 6.4 Ensembles (sets)

```bash
SADD users "Alice"
SADD users "Bob"
SMEMBERS users
SREM users "Bob"
```

### 6.5 Ensembles ordonnés (sorted sets)

```bash
ZADD scores 19 "Toto"
ZADD scores 20 "Tata"
ZRANGE scores 0 -1
ZREVRANGE scores 0 -1
ZRANK scores "Toto"
```

### 6.6 Hashmaps

```bash
HSET user:1 username "Youssef" age 31 email "youssef@polytech.fr"
HGETALL user:1
HINCRBY user:1 age 1
```

### 6.7 Publication / Souscription (Pub/Sub)

#### 6.7.1 Abonnement

```bash
SUBSCRIBE mes_cours
```

#### 6.7.2 Publication

```bash
PUBLISH mes_cours "Nouveau cours disponible !"
```

#### 6.7.3 Abonnement par motif

```bash
PSUBSCRIBE mes_*
PUBLISH mes_notes "Nouvelle note"
```

---

## 7. Conclusion

Ce TP nous a permis de découvrir Redis, une base de données NoSQL clé/valeur en mémoire, reconnue pour sa rapidité et sa flexibilité grâce à ses nombreuses structures de données. Nous avons appris à lancer Redis avec Docker, à manipuler diverses structures telles que les listes, ensembles, zsets et hashes, ainsi qu'à utiliser le mécanisme de publication/souscription. Redis s'avère être un outil puissant pour des applications nécessitant des performances élevées et une gestion efficace des données en temps réel.
