# Réplication & ☘️ Mongodb (NoSQL)

## 1. Introduction à la réplication

### Pourquoi répliquer ?

- Tolérance aux pannes (le cluster continue si un nœud tombe)
- Scalabilité (lectures distribuées)
- Meilleure performance en écriture
- Facteur de réplication recommandé : 3 copies

---

### Comment fonctionne la réplication

1. Le client envoie une écriture au nœud N1
2. N1 écrit les données localement (mémoire + log + disque)
3. N1 envoie des messages de réplication aux autres nœuds
4. Après confirmation des replicas → N1 acknowledge le client

---

### Modes de réplication

**Synchrone** : le maître attend les confirmations → forte cohérence, mais latence élevée

**Asynchrone** : le maître répond immédiatement → rapide, mais incohérences temporaires

---

### Durabilité des données

Chaque nœud écrit :

- Copie en RAM
- Copie sur disque
- Write-Ahead Log (WAL)

Les logs permettent la récupération après crash.

---

### Modèles de cohérence

- **Forte cohérence** : la lecture retourne la dernière écriture
- **Faible cohérence** : la lecture peut retourner des données obsolètes
- **Cohérence éventuelle** : les replicas convergent après un certain temps

---

### Architectures de réplication

**Primary → Secondary** (MongoDB)

- Le primaire gère les écritures
- Les secondaires répliquent les changements
- Les lectures peuvent être distribuées

**Pair-à-pair** (Cassandra)

- Tous les nœuds acceptent lectures et écritures
- Conflits possibles (résolution par timestamps)

---

### Récupération après panne

Les nœuds échangent des messages de heartbeat.

Si un secondaire tombe : le primaire continue et log les écritures manquantes.

Si le primaire tombe : une élection de leader est déclenchée (Raft, Paxos) → nouveau primaire automatiquement.

---

### Partition réseau (split-brain)

Si le cluster se divise en deux groupes :

- Risque : les deux groupes se croient primaires
- Solution : seule la partition majoritaire reste writable, l'autre devient read-only

---

### Technologies

- **MongoDB Replica Set**

  - 1 primaire + N secondaires
  - Écritures sur primaire uniquement
  - Failover automatique

- **Elasticsearch**

  - Shards primaires + shards de réplication
  - Réplication asynchrone
  - Si un shard primaire tombe, une replica le remplace

- **Cassandra**

  - Pair-à-pair, pas de maître
  - Cohérence tunable (ONE, QUORUM, ALL)
  - Architecture décentralisée

---

### TL;DR

- Objectif : tolérance aux pannes, scalabilité, durabilité
- Synchrone → forte cohérence / Asynchrone → cohérence éventuelle
- Pannes : heartbeat + récupération automatique
- Partitions : seule la majorité reste active

---

## 2. Installation de MongoDB en mode ReplicaSet

### 2.1 Créer un réseau Docker

```bash
docker network create mongo-cluster
```

Cela permet aux conteneurs MongoDB de communiquer entre eux.

### 2.2 Lancer les instances MongoDB

```bash
docker run -d --name mongo1 --net mongo-cluster \
  -p 27017:27017 \
  mongo \
  --replSet rs0 --bind_ip_all

docker run -d --name mongo2 --net mongo-cluster \
  -p 27018:27017 \
  mongo \
  --replSet rs0 --bind_ip_all

docker run -d --name mongo3 --net mongo-cluster \
  -p 27019:27017 \
  mongo \
  --replSet rs0 --bind_ip_all
```

### 2.3 Récupération de l'adresse IP

```bash
ifconfig | grep "inet "
    inet 127.0.0.1 netmask 0xff000000
    inet 10.100.21.254 netmask 0xffffe000 broadcast 10.100.21.255
```

D'ou l'adresse IP est `10.100.21.254`

### 2.4 Initialiser le ReplicaSet

Accédez au conteneur `mongo1` (nœud primaire) :

```bash
docker exec -it mongo1 mongosh
```

Initialisez le ReplicaSet `rs0` avec l'adresse IP récupérée précédemment :

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    {_id: 0, host: "10.100.21.254:27017"},
    {_id: 1, host: "10.100.21.254:27018"},
    {_id: 2, host: "10.100.21.254:27019"}
  ]
})
```

### 2.5 Vérifier le statut

```javascript
rs.status().members.map(m => ({ name: m.name, stateStr: m.stateStr }))
```

Nous avons ce résultat :

```javascript
[
  { name: '10.100.21.254:27017', stateStr: 'PRIMARY' },
  { name: '10.100.21.254:27018', stateStr: 'SECONDARY' },
  { name: '10.100.21.254:27019', stateStr: 'SECONDARY' }
]
```

Nous pouvons désormais vérifier que les trois conteneurs MongoDB s'exécutent correctement :

```bash
docker ps
```

Et nous avons ce résultat :

```bash
CONTAINER ID   IMAGE                            COMMAND                  CREATED          STATUS          PORTS                                             NAMES
afc389ac3042   mongo                            "docker-entrypoint.s…"   14 minutes ago   Up 14 minutes   0.0.0.0:27019->27017/tcp, [::]:27019->27017/tcp   mongo3
89240b38a72e   mongo                            "docker-entrypoint.s…"   14 minutes ago   Up 14 minutes   0.0.0.0:27018->27017/tcp, [::]:27018->27017/tcp   mongo2
fb3f890c50be   mongo                            "docker-entrypoint.s…"   14 minutes ago   Up 14 minutes   0.0.0.0:27017->27017/tcp, [::]:27017->27017/tcp   mongo1
```

### 2.6 Reconfigurer en cas de besoin

```javascript
cfg = rs.conf()
cfg.members[0].host = "10.100.21.254:27017"
cfg.members[1].host = "10.100.21.254:27018"
cfg.members[2].host = "10.100.21.254:27019"
rs.reconfig(cfg, { force: true })
```

### 2.7 Se connecter au ReplicaSet

Nous pouvons nous connecter via une **connection string** avec `mongosh` ou MongoDB Compass.

**Connexion directe au nœud primaire :**

```bash
mongosh "mongodb://<host_ip>:27017/?directConnection=true"
```

Dans notre cas :

```bash
mongosh "mongodb://10.100.21.254:27017/?directConnection=true"
```

**Connexion au ReplicaSet (recommandé) :**

```bash
mongosh "mongodb://<host_ip>:27017,<host_ip>:27018,<host_ip>:27019/?replicaSet=rs0"
```

**Exemple sur votre machine :**

```bash
mongosh "mongodb://10.100.21.254:27017,10.100.21.254:27018,10.100.21.254:27019/?replicaSet=rs0"
```

Résultat :

```bash
Current Mongosh Log ID: 6931904f57d9c42393a5703c
Connecting to:  mongodb://10.100.21.254:27017,10.100.21.254:27018,10.100.21.254:27019/?replicaSet=rs0&appName=mongosh+2.5.10
Using MongoDB:  8.2.2
Using Mongosh:  2.5.10

For mongosh info see: https://www.mongodb.com/docs/mongodb-shell/
```

---

## 3. Questions & Réponses

### Partie 1 — Compréhension de base

**1. Qu'est-ce qu'un Replica Set dans MongoDB ?**

Un **Replica Set** est un groupe de serveurs MongoDB qui maintiennent la même copie des données. Il comprend au minimum un Primary (écritures) et des Secondaries (lectures). Les nœuds communiquent via des heartbeats pour détecter les pannes et élire automatiquement un nouveau Primary si nécessaire.

**2. Quel est le rôle du Primary dans un Replica Set ?**

Le Primary est le seul nœud qui accepte les écritures. Après chaque écriture, il envoie les changements (oplog) aux Secondaries pour maintenir la cohérence des données.

**3. Quel est le rôle essentiel des Secondaries ?**

Les Secondaries répliquent les données du Primary et acceptent les lectures. Ils servent de sauvegarde et permettent de distribuer la charge de lecture.

**4. Pourquoi MongoDB n'autorise-t-il pas les écritures sur un Secondary ?**

Pour éviter les divergences de données. Si deux nœuds acceptaient des écritures, il y aurait des conflits impossibles à résoudre automatiquement. Centraliser les écritures sur le Primary garantit une source unique de vérité.

**5. Qu'est-ce que la cohérence forte dans le contexte MongoDB ?**

Une lecture effectuée après une écriture retourne toujours le dernier état écrit. MongoDB l'offre par défaut en lisant sur le Primary.

**6. Quelle est la différence entre readPreference : "primary" et "secondary" ?**

- `primary` : lire uniquement sur le Primary (cohérence forte, mais charge concentrée)
- `secondary` : lire uniquement sur les Secondaries (distribution de charge, mais données potentiellement obsolètes)

**7. Dans quel cas pourrait-on souhaiter lire sur un Secondary malgré les risques ?**

Pour les rapports analytiques, les calculs non critiques, ou réduire la charge sur le Primary en acceptant une cohérence éventuelle.

---

### Partie 2 — Commandes & configuration

**8. Quelle commande permet d'initialiser un Replica Set ?**

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    {_id: 0, host: "10.100.21.254:27017"},
    {_id: 1, host: "10.100.21.254:27018"},
    {_id: 2, host: "10.100.21.254:27019"}
  ]
})
```

**9. Comment ajouter un nœud à un Replica Set après son initialisation ?**

```javascript
rs.add({_id: 3, host: "10.100.21.254:27020"})
```

**10. Quelle commande permet d'afficher l'état actuel du Replica Set ?**

```javascript
rs.status()
```

Ou pour une vue simplifiée :

```javascript
rs.status().members.map(m => ({ name: m.name, stateStr: m.stateStr }))
```

**11. Comment identifier le rôle actuel (Primary / Secondary / Arbitre) d'un nœud ?**

```javascript
rs.status().members
```

Chaque membre contient `stateStr` qui indique son rôle (PRIMARY, SECONDARY, ARBITER).

**12. Quelle commande permet de forcer le basculement du Primary ?**

```javascript
rs.stepDown()
```

Cela force le Primary à se rétrograder, déclenchant une élection pour choisir un nouveau Primary.

**13. Comment peut-on désigner un nœud comme Arbitre ? Pourquoi le faire ?**

```javascript
cfg = rs.conf()
cfg.members.push({_id: 3, host: "10.100.21.254:27020", arbiterOnly: true})
rs.reconfig(cfg)
```

**Pourquoi ?** Un arbitre ne stocke pas de données, donc léger en ressources. Utile pour les petits clusters où on veut une majorité sans ajouter de capacité de stockage.

**14. Donnez la commande pour configurer un nœud secondaire avec un délai de réplication (slaveDelay).**

```javascript
cfg = rs.conf()
cfg.members[1].slaveDelay = 120  // 120 secondes = 2 minutes
rs.reconfig(cfg)
```

---

### Partie 3 — Résilience et tolérance aux pannes

**15. Que se passe-t-il si le Primary tombe en panne et qu'il n'y a pas de majorité ?**

Le Replica Set passe en mode read-only. Les Secondaries ne peuvent pas élire un nouveau Primary sans majorité.

**16. Comment MongoDB choisit-il un nouveau Primary ? Quels critères utilise-t-il ?**

L'élection suit ces critères (dans l'ordre) :

1. Priorité du nœud (configurable)
2. Données les plus récentes (oplog)
3. Temps de réponse réseau

**17. Qu'est-ce qu'une élection dans MongoDB ?**

Un processus automatique où les nœuds votent pour élire un nouveau Primary si l'actuel devient injoignable. Nécessite une majorité de votes.

**18. Que signifie auto-dégradation du Replica Set ? Dans quel cas cela survient-il ?**

Le Primary se rétrograde automatiquement en Secondary si la majorité des nœuds le déclare injoignable (perte réseau ou surcharge).

**19. Pourquoi est-il conseillé d'avoir un nombre impair de nœuds dans un Replica Set ?**

Avec 3 nœuds, la majorité est 2. Avec 4 nœuds, la majorité est 3. Ajouter un 4e nœud n'améliore pas la tolérance aux pannes, donc on privilégie 3 ou 5.

**20. Quelles conséquences a une partition réseau sur le fonctionnement du cluster ?**

Si le cluster se divise en deux groupes (partition), seul le groupe avec majorité continue de fonctionner en tant que Replica Set normal. L'autre groupe devient read-only.

---

### Partie 4 — Scénarios pratiques

**21. Vous avez 3 nœuds : 27017 (Primary), 27018 (Secondary), et 27019 (Arbitre). Que se passe-t-il si le Primary devient injoignable ?**

Une élection est déclenchée. Le Secondary (27018) et l'Arbitre (27019) votent. Comme c'est une majorité (2/3), le Secondary devient le nouveau Primary.

**22. Vous avez configuré un Secondary avec un slaveDelay de 120 secondes. Quelle est son utilité ? Quels usages peut-on en faire dans la vraie vie ?**

**Utilité :** Protection contre les suppressions accidentelles de données ou les bugs critiques.

**Usages :** Récupération d'une version antérieure des données, audit des modifications, test en environnement très proche de la production.

**23. Un client exige une lecture toujours à jour, même en cas de bascule. Quelles options de readConcern et writeConcern recommanderiez-vous ?**

```javascript
db.collection.find().readConcern("majority").readPreference("primary")
db.collection.insertOne({...}, {writeConcern: {w: "majority"}})
```

- `writeConcern: {w: "majority"}` garantit que l'écriture est confirmée par la majorité
- `readConcern: "majority"` lit des données confirmées par la majorité
- `readPreference: "primary"` pour la cohérence forte

**24. Dans une application critique, vous voulez garantir que l'écriture est confirmée par au moins deux nœuds. Quelle option de writeConcern devez-vous utiliser ?**

```javascript
db.collection.insertOne({...}, {writeConcern: {w: 2}})
```

Cela garantit l'écriture sur le Primary et au minimum un Secondary.

**25. Un étudiant a lu depuis un Secondary et récupéré une donnée obsolète. Expliquez pourquoi et comment éviter cela.**

**Pourquoi :** Les Secondaries répliquent de manière asynchrone. Si une écriture vient de se faire sur le Primary, le Secondary ne l'a peut-être pas encore reçue.

**Comment :** Utiliser `readPreference: "primary"` pour lire les données critiques, ou attendre avant de lire si on accepte une légère latence.

**26. Montrez la commande pour vérifier quel nœud est actuellement Primary dans votre Replica Set.**

```javascript
rs.isMaster()
```

Ou :

```javascript
rs.status().members.find(m => m.stateStr === "PRIMARY")
```

**27. Expliquez comment forcer une bascule manuelle du Primary sans interruption majeure.**

```javascript
rs.stepDown(300)  // primary se rétrograde pendant 300 secondes
// élection est immédiatement déclenchée
```

Les clients seront redirigés automatiquement vers le nouveau Primary.

**28. Décrivez la procédure pour ajouter un nouveau nœud secondaire dans un Replica Set en fonctionnement.**

```bash
docker run -d --name mongo4 --net mongo-cluster \
  -p 27020:27017 \
  mongo \
  --replSet rs0 --bind_ip_all

# 2. ajouter le nœud
rs.add({_id: 4, host: "10.100.21.254:27020"})

# 3. attendre la synchronisation
rs.status()
```

**29. Quelle commande permet de retirer un nœud défectueux d'un Replica Set ?**

```javascript
rs.remove("10.100.21.254:27020")
```

**30. Comment configurer un nœud secondaire pour qu'il soit caché (non visible aux clients) ? Pourquoi ferait-on cela ?**

```javascript
cfg = rs.conf()
cfg.members[1].hidden = true
cfg.members[1].priority = 0  // empêcher son élection en Primary
rs.reconfig(cfg)
```

**Pourquoi :** Pour les nœuds dédiés à des tâches spéciales (backup, analytics) sans qu'ils reçoivent du trafic direct des clients.

**31. Montrez comment modifier la priorité d'un nœud afin qu'il devienne le Primary préféré.**

```javascript
cfg = rs.conf()
cfg.members[0].priority = 10  // priorité élevée
cfg.members[1].priority = 5   // priorité moyenne
cfg.members[2].priority = 1   // priorité basse
rs.reconfig(cfg)
```

**32. Expliquez comment vérifier le délai de réplication d'un Secondary par rapport au Primary.**

```javascript
rs.status().members.map(m => ({
  name: m.name,
  optime: m.optime,
  lag: m.optime ? (new Date() - m.optime.ts * 1000) / 1000 : "N/A"
}))
```

**33. Que fait la commande rs.freeze() et dans quel scénario est-elle utile ?**

```javascript
rs.freeze(300)  // gèle le nœud pendant 300 secondes
```

Empêche le nœud de se présenter comme candidat au Primary. Utile lors de maintenance ou de changement de configuration.

**34. Comment redémarrer un Replica Set sans perdre la configuration ?**

```bash
# arrêter tous les nœuds
docker stop mongo1 mongo2 mongo3

# redémarrer tous les nœuds
docker start mongo1 mongo2 mongo3

# configuration est conservée automatiquement
rs.status()  # vérifier que le cluster est revenu
```

**35. Expliquez comment surveiller en temps réel la réplication via les logs MongoDB ou commandes shell.**

```bash
# lire les logs du conteneur
docker logs -f mongo1

# depuis mongosh, afficher l'oplog (journal d'opérations)
use local
db.oplog.rs.find().tail()
```

---

### Questions complémentaires

**37. Qu'est-ce qu'un Arbitre (Arbiter) et pourquoi ne stocke-t-il pas de données ?**

Un Arbitre est un nœud qui participe au vote lors des élections mais ne réplique ni ne stocke les données. Cela économise des ressources (disque, mémoire, CPU) tout en permettant une majorité.

**38. Comment vérifier la latence de réplication entre le Primary et les Secondaries ?**

```javascript
rs.status().members.map(m => ({
  name: m.name,
  optimeDate: m.optimeDate,
  lastHeartbeat: m.lastHeartbeat
}))
```

La différence entre `optimeDate` du Primary et celle des Secondaries indique le délai.

**39. Quelle commande MongoDB permet d'afficher le retard de réplication des membres secondaires ?**

```javascript
db.adminCommand("getReplicationInfo")
```

Affiche également la taille de l'oplog et le temps d'opérations disponibles.

**40. Quelle est la différence entre la réplication asynchrone et synchrone ? Quel type utilise MongoDB ?**

- **Asynchrone :** Le Primary répond immédiatement au client avant que tous les Secondaries confirment (rapide, mais risque d'incohérence)
- **Synchrone :** Le Primary attend les confirmations (lent, mais très cohérent)

MongoDB utilise **l'asynchrone par défaut**, mais vous pouvez forcer une attente avec `writeConcern: {w: "majority"}`.

**41. Peut-on modifier la configuration d'un Replica Set sans redémarrer les serveurs ?**

Oui, avec `rs.reconfig()`. La plupart des changements (priorité, hidden, slaveDelay) ne nécessitent pas redémarrage.

**42. Que se passe-t-il si un nœud Secondary est en retard de plusieurs minutes ?**

Il continue de se rattraper asynchronement. Si l'oplog du Primary n'est plus assez grand, le Secondary peut avoir besoin d'une resynchronisation complète (re-sync initial).

**43. Comment MongoDB gère-t-il les conflits de données lors de la réplication ?**

Il n'y a pas de conflits car **seul le Primary accepte les écritures**. Les Secondaries répliquent passivement sans jamais modifier les données.

**44. Est-il possible d'avoir plusieurs Primarys simultanément dans un Replica Set ? Pourquoi ?**

Non. MongoDB empêche activement ce scénario (split-brain) en ne permettant au Primary de rester actif que s'il a la majorité du cluster.

**45. Pourquoi est-il déconseillé d'utiliser un Secondary pour des opérations d'écriture même en lecture préférée secondaire ?**

Les Secondaries ne peuvent pas accepter les écritures. Toute tentative d'écriture sur un Secondary sera rejetée. Les écritures doivent toujours aller au Primary.

**46. Quelles sont les conséquences d'un réseau instable sur un Replica Set ?**

- Elections fréquentes (flapping)
- Retard de réplication important
- Clients redirigés constamment
- Possibilité de partitions réseau (split-brain)

Solution : monitorer la latence réseau et augmenter les timeouts si nécessaire.
