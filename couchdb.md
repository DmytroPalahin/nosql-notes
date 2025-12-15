# 🛋️ CouchDB (NoSQL)

---

## 1. Introduction et Mise en Place

**CouchDB** est une base de données NoSQL développée par Apache, qui se distingue par son approche document-oriented et son utilisation native de JSON. L'ensemble des interactions s'effectue via une API HTTP/REST, ce qui en fait une solution particulièrement accessible et flexible.

Ce document présente les étapes d'installation, les opérations CRUD essentielles, ainsi que l'utilisation du système MapReduce pour l'analyse de données complexes.

### 1.1 Déploiement avec Docker Compose

Configuration via Docker Compose pour un environnement isolé et reproductible :

```yaml
services:
    couchdb:
        image: couchdb
        container_name: couchdb
        ports:
            - "5984:5984"
        environment:
            COUCHDB_USER: admin
            COUCHDB_PASSWORD: myStrongLocalPass123!
        volumes:
            - couchdb_data:/opt/couchdb/data
        restart: unless-stopped

volumes:
    couchdb_data:
        driver: local
```

Lancement du service :

```bash
docker compose up -d
```

Arrêt du service :

```bash
docker compose down
```

### 1.2 Vérification de l'Installation

Test via curl :

```bash
curl -X GET http://admin:myStrongLocalPass123!@localhost:5984/
```

Réponse attendue confirmant le démarrage :

```json
{
  "couchdb": "Welcome",
  "version": "3.x.x"
}
```

### 1.3 Interface Web Fauxton

Accès à l'interface d'administration graphique :

```bash
http://localhost:5984/_utils
```

Identifiants de connexion :

- **Username**: admin
- **Password**: myStrongLocalPass123!

---

## 2. Opérations sur les Données

### 2.1 Initialisation d'une base

```bash
curl -X PUT http://admin:myStrongLocalPass123!@localhost:5984/films

curl -X POST http://admin:myStrongLocalPass123!@localhost:5984/films/_bulk_docs -d @films_couchdb.json -H "Content-Type: application/json"
```

### 2.2 Insertion des Données

#### Insertion unitaire

```bash
curl -X POST http://admin:myStrongLocalPass123!@localhost:5984/musiques \
  -H "Content-Type: application/json" \
  -d '{"titre":"Bohemian Rhapsody", "annee":1975}'
```

#### Insertion multiple

```bash
curl -X POST http://admin:myStrongLocalPass123!@localhost:5984/musiques/_bulk_docs \
  -H "Content-Type: application/json" \
  -d @catalogue_musical.json
```

### 2.3 Consultation et Modification

#### Lecture d'une entrée

```bash
curl -X GET http://admin:myStrongLocalPass123!@localhost:5984/musiques/doc_id
```

#### Mise à jour d'une entrée

```bash
curl -X PUT http://admin:myStrongLocalPass123!@localhost:5984/musiques/doc_id \
  -H "Content-Type: application/json" \
  -d '{"_rev":"1-xxx", "titre":"Stairway to Heaven", "annee":1971}'
```

---

## 3. Applications de MapReduce

### 3.1 Vue 1 : Statistiques par Année

#### Fonction Map

```javascript
function (doc) {
  if (doc.years && doc.title) {
    emit(doc.years, 1);
  }
}
```

#### Fonction Reduce

```javascript
function (keys, values, rereduce) {
  return sum(values);
}
```

Cette vue calcule la distribution des morceaux par année.

### 3.2 Vue 2 : Répertoire par Musicien

#### 3.2.1 Fonction Map

```javascript
function (doc) {
  if (doc.musiciens) {
    doc.musiciens.forEach(musicien => {
      emit(musicien.nom, doc.titre);
    });
  }
}
```

#### 3.2.2 Fonction Reduce

```javascript
function (keys, values) {
  return { total: values.length, morceaux: values };
}
```

Cette vue associe les morceaux à chaque musicien et calcule leur total.

### 3.3 Vue 3 : Catalogue par Compositeur

#### 3.3.1 Fonction Map

```javascript
function (doc) {
  if (doc.compositeur) {
    emit(doc.compositeur, doc.titre);
  }
}
```

#### 3.3.2 Fonction Reduce

```javascript
function (keys, values) {
  return values.length;
}
```

Cette vue regroupe les œuvres par compositeur avec leur décompte.

---

## 4. Analyse de Réseau avec MapReduce

### 4.1 Structure des Documents

Représentation des connexions entre artistes :

```json
{
  "artiste": "A1",
  "collaborations": [
    {"avec": "A2", "intensite": 0.5},
    {"avec": "A4", "intensite": 0.8}
  ]
}
```

### 4.2 Mesure d'Influence

#### 4.2.1 Fonction Map

```javascript
function (doc) {
  var total = 0;
  doc.collaborations.forEach(function (collab) {
    total += Math.pow(collab.intensite, 2);
  });
  emit(doc.artiste, Math.sqrt(total));
}
```

#### 4.2.2 Fonction Reduce

```javascript
function (keys, values, rereduce) {
  return values;
}
```

Cette vue évalue l'influence de chaque artiste dans le réseau.

### 4.3 Analyse des Relations

#### 4.3.1 Fonction Map

```javascript
function (doc) {
  doc.collaborations.forEach(function (collab) {
    emit(collab.avec, collab.intensite * I[collab.avec]);
  });
}
```

#### 4.3.2 Fonction Reduce

```javascript
function (keys, values, rereduce) {
  return values.reduce(function (a, b) { return a + b; }, 0);
}
```

Cette vue analyse la propagation de l'influence dans le réseau.

---

## 5. Synthèse

Ce travail pratique a permis d'explorer les fonctionnalités principales de CouchDB, depuis l'installation via Docker jusqu'aux requêtes MapReduce avancées.

**Points clés retenus :**

- **Simplicité d'utilisation** : L'API REST rend les interactions intuitives via HTTP
- **Flexibilité du schéma** : Le format JSON permet une adaptation rapide aux besoins métier
- **Puissance analytique** : MapReduce offre des possibilités d'agrégation sophistiquées
- **Réplication intégrée** : Mécanisme natif pour la synchronisation multi-instances

CouchDB s'avère particulièrement adapté aux applications nécessitant une synchronisation offline/online, comme les systèmes de gestion de contenu ou les applications mobiles avec réplication de données. Son architecture orientée disponibilité en fait également un bon candidat pour les environnements distribués où la cohérence éventuelle est acceptable.
