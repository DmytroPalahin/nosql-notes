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

## 5. Aux origines du MapReduce : Exercice "Matrice Web / PageRank"

### 5.1 Introduction

Cette partie répond à l'énoncé suivant :

1. Proposer un modèle (documents) pour représenter une matrice $\mathbf{M}(\mathbf{M}\text{ de } \mathbb{R}^{N \times N})$ de liens entre pages.
2. Définir un traitement MapReduce qui calcule la norme (L2) de chaque ligne $\mathbf{\|}V_{i}\| = \sqrt{\sum_{j=1}^{N} M_{ij}^2}$.
3. Définir un traitement MapReduce pour calculer le produit matrice-vecteur $\langle \phi_i = \mathbf{M} \cdot \mathbf{W} \rangle$, avec $\mathbf{W}=(w_1, \ldots, w_N)$ un vecteur dérivant la somme.

---

### 5.2 Modèle de données pour représenter la matrice $\mathbf{(M)}$

#### Option A — "Liste d'adjacence" (recommandée, sparse-friendly)

Chaque document représente une page $\mathbf{(P_i)}$ (une ligne $\mathbf{(i)}$ de la matrice), et stocke uniquement les liens sortants :

```json
{
  "_id": "P1",
  "type": "page",
  "out": [
    { "to": "P2", "w": 0.5 },
    { "to": "P4", "w": 0.8 }
  ]
}
```

- Avec $\mathbf{M}_{1,2}=0.5$, $\mathbf{M}_{1,4}=0.8$, et les autres $\mathbf{M}_{1,j}=0$
- Très adapté aux graphes web (matrices creuses)

#### Option B — "Entrées non nulles" (triplets)

Chaque document représente une entrée non nulle $(i, j, \mathbf{M}_{ij})$ :

```json
{
  "_id": "P1_P2",
  "type": "edge",
  "from": "P1",
  "to": "P2",
  "w": 0.5
}
```

---

### 5.3 Calcul de la norme de chaque ligne (norme L2)

**Objectif** : Pour chaque page $\mathbf{(P_i)}$, calculer :
$$\|V_i\| = \sqrt{\sum_{j=1}^{N} M_{ij}^2}$$

#### 5.3.1 Idée MapReduce

- **Map** : pour chaque lien sortant $(i \to j)$ de poids $(w)$, émettre $(w^2)$ sous la clé $(i)$
- **Reduce** : on somme les $(w^2)$ pour obtenir $(\sum_j M_{ij}^2)$
- **Puis** : on applique la racine $(\sqrt{\cdot})$ (souvent côté client, car toutes les plateformes ne supportent pas un "finalize")

#### 5.3.2 Exemple style CouchDB View

**Remarque** : CouchDB n'a pas de fonction `finalize` comme MongoDB MapReduce. On renvoie donc la somme des carrés, puis on fait la racine côté client.

##### 5.3.2.1 Map

```javascript
function (doc) {
  if (doc.type === "page" && doc.out && doc.out.length) {
    doc.out.forEach(function (e) {
      emit(doc._id, e.w * e.w);
    });
  } else if (doc.type === "page") {
    // page sans liens sortants → norme = 0
    emit(doc._id, 0);
  }
}
```

##### 5.3.2.2 Reduce

```javascript
function (keys, values, rereduce) {
  return sum(values);
}
```

#### 5.3.3 Interprétation du résultat

- La vue renvoie pour chaque page $P_i$ une valeur :
  - `value = ∑ w^2`
- La norme est :
  - `||V_i|| = sqrt(value)`

---

### 5.4 Produit matrice-vecteur : $(\phi_i = \mathbf{M} \cdot W)$

On veut :
$$\phi_i = \sum_{j=1}^{N} M_{ij} \cdot w_j$$

où $(w_j)$ est la composante $(j)$ du vecteur $(W)$.

#### 5.4.1 Idée MapReduce (logique)

- **Map** : pour chaque lien $(i \to j)$ de poids $(\mathbf{M}_{ij})$, calculer la contribution $(\mathbf{M}_{ij} \cdot w_j)$, et émettre sous la clé $(i)$
- **Reduce** : on somme toutes les contributions pour obtenir $(\phi_i)$

#### 5.4.2 Version générique MapReduce (Hadoop / Spark / MongoDB MR)

Ici on suppose vraiment que $W$ est accessible en RAM (variable globale / distributed cache).

#### 5.4.2.1 Map

```javascript
// W est supposé accessible globalement : W["P2"] = w2, etc.
function map() {
  if (this.type === "page" && this.out) {
    var i = this._id;
    this.out.forEach(function (e) {
      var j = e.to;
      var wij = e.w;
      var wj = W[j] || 0;  // composante (j) du vecteur (W)
      emit(i, wij * wj);
    });
  }
}
```

#### 5.4.2.2 Reduce

```javascript
function reduce(key, values) {
  return Array.sum(values);
}
```

#### 5.4.3 Résultat

- La collection/résultat contient $(\phi_i)$ pour chaque page $(P_i)$.

#### 5.4.4 Exemple MongoDB MapReduce (si vous étiez sur MongoDB)

```javascript
var W = { "P1": 0.1, "P2": 0.7, "P3": 0.0, "P4": 0.2 };

var map = function () {
  if (this.type === "page" && this.out) {
    var i = this._id;
    this.out.forEach(function (e) {
      emit(i, e.w * (W[e.to] || 0));
    });
  }
};

var reduce = function (key, values) {
  return Array.sum(values);
};

db.pages.mapReduce(map, reduce, { out: "phi", scope: { W: W } });
db.phi.find();
```

---

### 5.5 Remarque importante : "CouchDB vs MapReduce théorique"

- Dans **CouchDB**, une view (map/reduce) n'a pas accès à une variable externe dynamique $W$ stockée "ailleurs" (pas de distributed cache standard comme Hadoop).
- Donc, pour faire $(M \cdot W)$ "comme dans l'énoncé", on a typiquement :

  1. soit un moteur MapReduce type Hadoop/Spark,
  2. soit MongoDB mapReduce avec scope (ou un mécanisme équivalent),
  3. soit pré-intégrer $w$ dans le code (possible seulement si $W$ est fixe), ou on fait le produit côté application.

---

## 6. Synthèse

Ce travail pratique a permis d'explorer les fonctionnalités principales de CouchDB, depuis l'installation via Docker jusqu'aux requêtes MapReduce avancées.

**Points clés retenus :**

- **Simplicité d'utilisation** : L'API REST rend les interactions intuitives via HTTP
- **Flexibilité du schéma** : Le format JSON permet une adaptation rapide aux besoins métier
- **Puissance analytique** : MapReduce offre des possibilités d'agrégation sophistiquées
- **Réplication intégrée** : Mécanisme natif pour la synchronisation multi-instances

CouchDB s'avère particulièrement adapté aux applications nécessitant une synchronisation offline/online, comme les systèmes de gestion de contenu ou les applications mobiles avec réplication de données. Son architecture orientée disponibilité en fait également un bon candidat pour les environnements distribués où la cohérence éventuelle est acceptable.
