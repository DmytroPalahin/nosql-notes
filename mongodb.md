# ☘️ Mongodb (NoSQL)

---

## 1. Lancement de MongoDB avec Docker

### 1.1 Docker Compose

   Nous utilisons Docker via ``docker-compose.yml`` pour lancer MongoDB avec persistance des données

```yaml
services:
    mongodb:
        image: mongo
        container_name: mongodb
        ports:
            - "27017:27017"
        environment:
            MONGO_INITDB_ROOT_USERNAME: root
            MONGO_INITDB_ROOT_PASSWORD: password
        volumes:
            - mongodb_data:/data/db
        restart: unless-stopped

volumes:
    mongodb_data:
        driver: local

```

### 1.2 Lancement MongoDB & MongoBD Compass

Pour lancer MongoDB, utilisez la commande suivante :

```bash
docker compose up -d
```

Pour arrêter MongoDB, utilisez :

```bash
docker compose down
```

Puis on va dans application MongoDB Compass et on se connecte avec les informations suivantes :

- **Hostname**: localhost
- **Port**: 27017
- **Username**: root
- **Password**: password

## 3. Installation des données

### 3.1 Sampledata Archive

On télécharge et restaure les données d'exemple fournies par MongoDB :

```bash
curl <https://atlas-education.s3.amazonaws.com/sampledata.archive-o sampledata.archive
```

Puis on ajoute les données à notre instance MongoDB locale :

```bash
mongorestore --archive=sampledata.archive mongodb://root:password@localhost:27017/
```

### 3.2 JSON films

On téléchargez le fichier `films.json`. et placez les données dans un fichier appelé `films.json` dans notre répertoire de travail.

Ensuite, on importe les données dans la base de données `lesfilms` et la collection `films` :

```bash
mongoimport \
  --uri "mongodb://root:password@localhost:27017/lesfilms?authSource=admin&authMechanism=SCRAM-SHA-256" \
  --collection films \
  --file films.json \
  --jsonArray
```

### 3.3 Verification de l'importation

Pour vérifier que les données ont été importées correctement, on peut se connecter à MongoDB et compter le nombre de documents dans la collection `films` :

```bash
use lesfilms
db.films.countDocuments()
278
```

Et pour verifier Sampledata Archive

```bash
show dbs

    admin               100.00 KiB
    config              108.00 KiB
    lesfilms            212.00 KiB
    local                72.00 KiB
    sample_airbnb        52.69 MiB
    sample_analytics      9.39 MiB
    sample_geospatial   980.00 KiB
    sample_guides        40.00 KiB
    sample_mflix         94.98 MiB
    sample_restaurants    5.91 MiB
    sample_supplies     968.00 KiB
    sample_training      42.24 MiB
    sample_weatherdata    2.39 MiB
```

## 4. Requêtes

Voici les requêtes MongoDB demandées dans le TP :

### 4.1. **Vérifiez que les données sont importées :**

   ```javascript
   db.films.countDocuments()
   278
   ```

Cela retourne le nombre total de documents dans la collection `films`

---

### 4.2. **Examiner un document :**

   ```javascript
   db.films.findOne()
   ```

Cela affiche un document aléatoire de la collection pour comprendre sa structure

---

### 4.3. **Afficher les films d'action :**

   ```javascript
   db.films.find({ genre: "Action" })
   ```

---

### 4.4. **Compter les films d'action :**

   ```javascript
    db.films.countDocuments({ genre: "Action" })
    36
   ```

---

### 4.5. **Afficher les films d'action produits en France :**

   ```javascript
   db.films.find({ genre: "Action", country: "FR" })
   ```

---

### 4.6. **Afficher les films d'action produits en France en 1963 :**

   ```javascript
   db.films.find({ genre: "Action", country: "FR", year: 1963 })
   ```

---

### 4.7. **Afficher les films d'action en France sans les notes (grades) :**

   ```javascript
   db.films.find({ genre: "Action", country: "FR" }, { grades: 0 })
   ```

---

### 4.8. **Afficher les films sans identifiants (_id) :**

   ```javascript
   db.films.find({ genre: "Action", country: "FR" }, { _id: 0, grades: 0 })
   ```

---

### 4.9. **Afficher les titres et grades des films d'action en France :**

   ```javascript
   db.films.find({ genre: "Action", country: "FR" }, { _id: 0, title: 1, grades: 1 })
   ```

---

### 4.10. **Afficher les films avec une note 10 :**

   ```javascript
   db.films.find({ genre: "Action", country: "FR", "grades.note": { $gt: 10 } }, { _id: 0, title: 1, grades: 1 })
   ```

---

### 4.11. **Afficher les films ayant toutes les notes 10 :**

   ```javascript
   db.films.find({ genre: "Action", country: "FR", grades: { $not: { $elemMatch: { note: { $lte: 10 } } } } }, { _id: 0, title: 1, grades: 1 })
   ```

---

### 4.12. **Lister les genres :**

   ```javascript
   db.films.distinct("genre")
    [
    'Action',          'Adventure',
    'Aventure',        'Comedy',
    'Comédie',         'Crime',
    'Drama',           'Drame',
    'Fantastique',     'Fantasy',
    'Guerre',          'Histoire',
    'Horreur',         'Musique',
    'Mystery',         'Mystère',
    'Romance',         'Science Fiction',
    'Science-Fiction', 'Thriller',
    'War',             'Western'
    ]
   ```

---

### 4.13. **Lister les grades :**

   ```javascript
   db.films.distinct("grades")
   ```

---

### 4.14. **Films avec des artistes spécifiques :**

   ```javascript
   db.films.find({ artists: { $in: ["artist:4", "artist:18", "artist:11"] } })
   ```

---

### 4.15. **Films sans résumé :**

   ```javascript
   db.films.find({ summary: { $exists: false } })
   ```

---

### 4.16. **Films avec Leonardo DiCaprio en 1997 :**

   ```javascript
   db.films.find({ "actors.first_name": "Leonardo", "actors.last_name": "DiCaprio", year: 1997 })
   ```

---

### 4.17. **Films avec Leonardo DiCaprio ou en 1997 :**

   ```javascript
   db.films.find({ $or: [{ "actors.first_name": "Leonardo", "actors.last_name": "DiCaprio"}, { year: 1997 }] })
   ```

---

## 5. Conclusion

Ce TP nous a permis de découvrir MongoDB, un système de gestion de base de données NoSQL orienté documents. Nous avons appris à lancer une instance MongoDB avec Docker, à importer des données et à effectuer diverses requêtes pour manipuler et interroger les données stockées. MongoDB offre une grande flexibilité grâce à son modèle de données basé sur JSON, ce qui facilite le stockage et la récupération d'informations complexes.
