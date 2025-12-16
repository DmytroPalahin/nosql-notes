# 🧩 Partitionnement (Sharding) sous MongoDB

---

## Introduction au sharding

### Qu'est-ce que le sharding ?

Le **sharding** découpe une collection en **chunks** distribués sur plusieurs **shards**. Ça sert à **scaler horizontalement** : plus de stockage, plus de débit, et moins de goulots d'étranglement.

### Pourquoi utiliser le sharding ?

- **Scalabilité horizontale** : augmenter la capacité en ajoutant des serveurs
- **Répartition de la charge** : distribuer les lectures et écritures
- **Performance améliorée** : moins de goulots d'étranglement
- **Flexibilité** : adapter la distribution à la localisation géographique

### Différence sharding vs réplication

- **Réplication** : mêmes données copiées → disponibilité / tolérance aux pannes
- **Sharding** : données réparties → scalabilité

En production, on combine : **shards en replica sets**.

### Composants d'un cluster shardé

- **Shards** : serveurs contenant les données partitionnées
- **Config servers** : stockent la métadonnées du cluster
- **mongos** : routeur qui dirige les requêtes vers les bons shards

### Rôle des config servers

Stocker la "carte" du cluster : chunks, collections shardées, shard keys, etc. Sans eux, `mongos` ne peut plus router.

### Rôle de mongos

Routeur : cible les shards, exécute scatter-gather si nécessaire, agrège et renvoie la réponse.

---

## TP — Configuration d'un cluster MongoDB shardé

### Objectif du TP

Mettre en place un **cluster MongoDB shardé** et observer :

- la **répartition** des données sur plusieurs shards
- le **splitting** des chunks
- la **migration** des chunks par le **balancer**
- les impacts sur les requêtes et la scalabilité

### Architecture attendue

- **Config Server** (CSRS) : 1 instance (répliquée en vrai, ici 1 seul nœud dans le TP)
- **Routeur** : `mongos`
- **2 shards** : `serveur1` et `serveur2` (chaque shard est un **replica set**)

---

## 1. Pré-requis

- Avoir `mongod`, `mongos` et `mongosh` installés (MongoDB Database Tools)
- Avoir 6 terminaux ouverts (pour suivre le TP "en temps réel")

> **Conseil :** donne un nom à chaque terminal (ConfigSvr / Router / Shard1 / Shard2 / Init / Client)

---

## 2. Création des répertoires de données

Dans un terminal (ex : **Init**), crée 3 répertoires :

- `configsvrdb/` pour le config server
- `serv1/` pour le shard 1
- `serv2/` pour le shard 2

```bash
mkdir -p configsvrdb serv1 serv2
```

---

## 3. Démarrer le Config Server (CSRS)

### 3.1 Lancer l'instance

Dans le terminal **ConfigSvr** :

```bash
mongod --configsvr --replSet replicaconfig --dbpath configsvrdb --port 27019
```

### 3.2 Initialiser le replica set du config server

Dans un terminal **Client** :

```bash
mongosh --port 27019
```

Puis initialiser :

```js
rs.initiate({
  _id: "replicaconfig",
  configsvr: true,
  members: [{ _id: 0, host: "localhost:27019" }]
})
```

### 3.3 Vérification

```js
rs.status().members.map(m => ({ name: m.name, stateStr: m.stateStr }))
```

---

## 4. Démarrer le routeur mongos

Dans le terminal **Router** :

```bash
mongos --configdb replicaconfig/localhost:27019
```

---

## 5. Démarrer les deux shards

### 5.1 Shard 1

Dans le terminal **Shard1** :

```bash
mongod --replSet replicashard1 --dbpath serv1 --shardsvr --port 20004
```

Initialisation :

```bash
mongosh --port 20004
```

```js
rs.initiate({
  _id: "replicashard1",
  members: [{ _id: 0, host: "localhost:20004" }]
})
```

### 5.2 Shard 2

Dans le terminal **Shard2** :

```bash
mongod --replSet replicashard2 --dbpath serv2 --shardsvr --port 20005
```

Initialisation :

```bash
mongosh --port 20005
```

```js
rs.initiate({
  _id: "replicashard2",
  members: [{ _id: 0, host: "localhost:20005" }]
})
```

---

## 6. Connecter et ajouter les shards

### 6.1 Connexion à mongos

Dans le terminal **Client** :

```bash
mongosh --port 27017
```

### 6.2 Ajouter les shards

```js
sh.addShard("replicashard1/localhost:20004")
sh.addShard("replicashard2/localhost:20005")
```

### 6.3 Vérification

```js
sh.status()
```

---

## 7. Activer le sharding sur une collection

### 7.1 Activer sur la base de données

```js
sh.enableSharding("mabasefilms")
```

### 7.2 Sharder la collection

Shard key du TP : `{ titre: 1 }`.

```js
sh.shardCollection("mabasefilms.films", { "titre": 1 })
```

> Si nécessaire, créer l'index :
>
> ```js
> use mabasefilms
> db.films.createIndex({ titre: 1 })
> ```

---

## 8. Insertion de données et observation

### 8.1 Insérer des données

Exécuter un script Python qui insère un grand volume de films. Pendant l'insertion, surveiller le cluster.

### 8.2 État général du cluster

```js
sh.status()
```

### 8.3 État du balancer

```js
sh.getBalancerState()
sh.isBalancerRunning()
```

### 8.4 Métadonnées (base config)

```js
use config
db.collections.find({ _id: "mabasefilms.films" }).pretty()
db.chunks.find({ ns: "mabasefilms.films" }).sort({ min: 1 }).pretty()
```

---

## 9. Questions — Réponses

### Q1 — Qu'est-ce que le sharding et pourquoi l'utiliser ?**

Le **sharding** découpe une collection en **chunks** distribués sur plusieurs **shards**. Ça sert à **scaler horizontalement** : plus de stockage, plus de débit, et moins de goulots d'étranglement.

### Q2 — Différence sharding vs réplication

- **Réplication** : mêmes données copiées → disponibilité / tolérance aux pannes
- **Sharding** : données réparties → scalabilité

En production, on combine : **shards en replica sets**.

### Q3 — Quels sont les composants d'un cluster shardé ?**

- **Shards** : serveurs contenant les données partitionnées
- **Config servers** : stockent la métadonnées du cluster
- **mongos** : routeur qui dirige les requêtes

### Q4 — Quel est le rôle des config servers ?**

Stocker la "carte" du cluster : chunks, collections shardées, shard keys, etc. Sans eux, `mongos` ne peut plus router.

### Q5 — Quel est le rôle de mongos ?**

Routeur : cible les shards, exécute scatter-gather si nécessaire, agrège et renvoie la réponse.

### Q6 — Comment un document est-il placé sur un shard ?**

La shard key → le chunk → le shard (via `config.chunks`).

### Q7 — Qu'est-ce qu'une shard key ?**

Clé de partitionnement : elle détermine la distribution et conditionne les performances des requêtes.

### Q8 — Caractéristiques d'une bonne shard key**

- Cardinalité élevée
- Distribution uniforme
- Compatible avec les requêtes
- Pas monotone
- Stable

### Q9 — Qu'est-ce qu'une clé monotone et quel est son problème ?**

Clé dont les valeurs augmentent continuellement (ex : timestamps croissants, IDs séquentiels). Problème : les inserts arrivent toujours sur les mêmes chunks → même shard → goulot d'étranglement.

### Q10 — Quand utiliser une shard key hashed ?**

Pour répartir uniformément quand les valeurs sont monotones. Moins bon pour requêtes par intervalle.

### Q11 — Quand utiliser une shard key ranged ?**

Pour requêtes par plages. Attention au risque de hot shard si insertion monotone.

---

### Partie 3 — Chunks et balancer

### Q12 — Qu'est-ce qu'un chunk ?**

Unité logique déplacée entre shards ; définie par une plage de shard key.

### Q13 — Qu'est-ce que le splitting de chunk ?**

Quand un chunk grossit, il est split pour rester migrable et pour aider l'équilibrage.

### Q14 — Qu'est-ce que le balancer ?**

Processus qui migre des chunks pour équilibrer le cluster.

### Q15 — Comment observer les migrations de chunks ?**

```js
sh.isBalancerRunning()
// puis inspecter config.chunks
use config
db.chunks.find({ ns: "mabasefilms.films" }).sort({ min: 1 }).pretty()
```

### Q16 — Qu'est-ce qu'un hot shard ?**

Shard surchargé (souvent dû à une shard key monotone). On l'évite avec clé non monotone ou hashed.

---

### Partie 4 — Configuration et management

### Q17 — Commande pour activer le sharding sur une DB et une collection**

```js
sh.enableSharding("db")
sh.shardCollection("db.col", { key: 1 })
```

### Q18 — Commande pour ajouter un shard**

```js
sh.addShard("replica/host:port")
```

### Q19 — Commandes pour vérifier l'état du cluster**

```js
sh.status()
sh.getBalancerState()
use config
db.collections.find({ _id: "db.col" }).pretty()
db.chunks.find({ ns: "db.col" }).pretty()
```

### Q20 — Qu'est-ce que le zone sharding ?**

Associer des plages de clé à des shards (conformité/localisation/contrôle).

---

### Partie 5 — Requêtes et optimisations

### Q21 — Qu'est-ce qu'une requête scatter-gather ?**

Requête sans filtre sur shard key : doit interroger tous les shards, plus coûteux.

### Q22 — Comment optimiser les requêtes sur un cluster shardé ?**

- Requêtes ciblées : filtrer sur shard key
- Index adaptés
- `$match` tôt dans agrégation
- Éviter les sorts globaux

### Q23 — Que se passe-t-il si un shard devient indisponible ?**

Les requêtes impliquant ce shard peuvent échouer. En production : replica set par shard.

### Q24 — Procédure pour sharder une collection existante**

1. Choix de la shard key
2. Créer l'index sur la shard key
3. `sh.enableSharding("db")`
4. `sh.shardCollection("db.col", { key: 1 })`
5. Attendre l'équilibrage

---

### Partie 6 — Monitoring et maintenance

### Q25 — Comment monitorer un cluster shardé ?**

- `sh.status()` : état général
- `config.*` : métadonnées
- Logs MongoDB
- `serverStatus()`, `mongostat`, `mongotop`
- Profiler

---

## 10. Conclusion

- **Sharding** = scalabilité horizontale
- **Shard key** = choix critique
- **Chunks** = split + migration
- **Balancer** = équilibrage automatique
- **En production** : shards répliqués (HA)
