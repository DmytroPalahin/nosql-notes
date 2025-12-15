# 📘 MapReduce avec MongoDB

---

## 🧭 Introduction

L'objectif de ce TP est de manipuler l'opération MapReduce dans MongoDB à partir de la collection `films`.
Chaque question demande d'écrire une fonction `map` et une fonction `reduce`, puis de lancer l'opération `mapReduce()` pour produire un résultat stocké dans une nouvelle collection.

---

## 1. Compter le nombre total de films

### 1.1 Map

```js
var map = function() {
  emit("total", 1);
};
```

### 1.2 Reduce

```js
var reduce = function(key, values) {
  return Array.sum(values);
};
```

### 1.3 Exécution

```js
db.films.mapReduce(map, reduce, { out: "total_films" });
db.total_films.find();
```

---

## 2. Compter le nombre de films par genre

### 2.1 Map

```js
var map = function() {
  if (this.genres) {
    this.genres.forEach(genre => emit(genre, 1));
  }
};
```

### 2.2 Reduce

```js
var reduce = function(key, values) {
  return Array.sum(values);
};
```

### 2.3 Exécution

```js
db.films.mapReduce(map, reduce, { out: "films_par_genre" });
db.films_par_genre.find().sort({ value: -1 });
```

---

## 3. Compter le nombre de films par réalisateur

### 3.1 Map

```js
var map = function() {
  if (this.director) {
    emit(this.director, 1);
  }
};
```

### 3.2 Reduce

```js
var reduce = function(key, values) {
  return Array.sum(values);
};
```

### 3.3 Exécution

```js
db.films.mapReduce(map, reduce, { out: "films_par_realisateur" });
db.films_par_realisateur.find().sort({ value: -1 });
```

---

## 4. Compter le nombre d'acteurs uniques

### 4.1 Map

```js
var map = function() {
  if (this.cast) {
    this.cast.forEach(actor => emit(actor, 1));
  }
};
```

### 4.2 Reduce

```js
var reduce = function(key, values) {
  return 1;
};
```

### 4.3 Exécution

```js
db.films.mapReduce(map, reduce, { out: "acteurs_uniques" });
db.acteurs_uniques.count();
```

---

## 5. Lister le nombre de films par année de sortie

### 5.1 Map

```js
var map = function() {
  if (this.year) {
    emit(this.year, 1);
  }
};
```

### 5.2 Reduce

```js
var reduce = function(key, values) {
  return Array.sum(values);
};
```

### 5.3 Exécution

```js
db.films.mapReduce(map, reduce, { out: "films_par_annee" });
db.films_par_annee.find().sort({ _id: 1 });
```

---

## 6. Calculer la note moyenne par film

### 6.1 Map

```js
var map = function() {
  if (this.grades && this.grades.length > 0) {
    const sum = this.grades.reduce((acc, g) => acc + g.score, 0);
    emit(this.title, { sum: sum, count: this.grades.length });
  }
};
```

### 6.2 Reduce

```js
var reduce = function(key, values) {
  const totalSum = values.reduce((acc, v) => acc + v.sum, 0);
  const totalCount = values.reduce((acc, v) => acc + v.count, 0);
  return { sum: totalSum, count: totalCount };
};
```

### 6.3 Finalize

```js
var finalize = function(key, value) {
  return value.count > 0 ? value.sum / value.count : 0;
};
```

### 6.4 Exécution

```js
db.films.mapReduce(map, reduce, { out: "moyenne_par_film", finalize: finalize });
db.moyenne_par_film.find().sort({ value: -1 });
```

---

## 7. Calculer la note moyenne par genre

### 7.1 Map

```js
var map = function() {
  if (this.genres && this.grades && this.grades.length > 0) {
    this.genres.forEach(genre => {
      this.grades.forEach(grade => {
        emit(genre, grade.score);
      });
    });
  }
};
```

### 7.2 Reduce

```js
var reduce = function(key, values) {
  const sum = Array.sum(values);
  const count = values.length;
  return { sum: sum, count: count };
};
```

### 7.3 Finalize

```js
var finalize = function(key, value) {
  return value.count > 0 ? value.sum / value.count : 0;
};
```

### 7.4 Exécution

```js
db.films.mapReduce(map, reduce, { out: "moyenne_genre", finalize: finalize });
db.moyenne_genre.find().sort({ value: -1 });
```

---

## 8. Calculer la note moyenne par réalisateur

### 8.1 Map

```js
var map = function() {
  if (this.director && this.grades && this.grades.length > 0) {
    this.grades.forEach(grade => {
      emit(this.director, grade.score);
    });
  }
};
```

### 8.2 Reduce

```js
var reduce = function(key, values) {
  const sum = Array.sum(values);
  const count = values.length;
  return { sum: sum, count: count };
};
```

### 8.3 Finalize

```js
var finalize = function(key, value) {
  return value.count > 0 ? value.sum / value.count : 0;
};
```

### 8.4 Exécution

```js
db.films.mapReduce(map, reduce, { out: "moyenne_realisateur", finalize: finalize });
db.moyenne_realisateur.find().sort({ value: -1 });
```

---

## 9. Trouver le film avec la note maximale la plus élevée

### 9.1 Map

```js
var map = function() {
  if (this.grades && this.grades.length > 0) {
    const maxScore = Math.max(...this.grades.map(g => g.score));
    emit(this.title, maxScore);
  }
};
```

### 9.2 Reduce

```js
var reduce = function(key, values) {
  return Math.max(...values);
};
```

### 9.3 Exécution

```js
db.films.mapReduce(map, reduce, { out: "max_notes" });
db.max_notes.find().sort({ value: -1 }).limit(1);
```

---

## 10. Compter le nombre de notes supérieures à 70

### 10.1 Map

```js
var map = function() {
  if (this.grades) {
    let count = 0;
    this.grades.forEach(grade => {
      if (grade.score > 70) {
        count++;
      }
    });
    if (count > 0) {
      emit("notes_sup_70", count);
    }
  }
};
```

### 10.2 Reduce

```js
var reduce = function(key, values) {
  return Array.sum(values);
};
```

### 10.3 Exécution

```js
db.films.mapReduce(map, reduce, { out: "notes_sup_70" });
db.notes_sup_70.find();
```

---

## 11. Lister tous les acteurs par genre, sans doublons

### 11.1 Map

```js
var map = function() {
  if (this.genres && this.cast) {
    this.genres.forEach(genre => {
      this.cast.forEach(actor => {
        emit(genre, actor);
      });
    });
  }
};
```

### 11.2 Reduce

```js
var reduce = function(key, values) {
  // Retirer les doublons en créant un Set
  return Array.from(new Set(values));
};
```

### 11.3 Exécution

```js
db.films.mapReduce(map, reduce, { out: "acteurs_par_genre" });
db.acteurs_par_genre.find();
```

---

## 12. Trouver les acteurs apparaissant dans le plus grand nombre de films

### 12.1 Map

```js
var map = function() {
  if (this.cast) {
    this.cast.forEach(actor => {
      emit(actor, 1);
    });
  }
};
```

### 12.2 Reduce

```js
var reduce = function(key, values) {
  return Array.sum(values);
};
```

### 12.3 Exécution

```js
db.films.mapReduce(map, reduce, { out: "acteurs_nb_films" });
db.acteurs_nb_films.find().sort({ value: -1 }).limit(10);
```

---

## 13. Classer les films par lettre de grade majoritaire (A, B, C, etc.)

### 13.1 Map

```js
var map = function() {
  if (this.grades && this.grades.length > 0) {
    const grades = {};
    this.grades.forEach(g => {
      const letter = g.grade;
      grades[letter] = (grades[letter] || 0) + 1;
    });
    const majorityGrade = Object.keys(grades).reduce((a, b) =>
      grades[a] > grades[b] ? a : b
    );
    emit(majorityGrade, this.title);
  }
};
```

### 13.2 Reduce

```js
var reduce = function(key, values) {
  return values;
};
```

### 13.3 Exécution

```js
db.films.mapReduce(map, reduce, { out: "films_par_grade" });
db.films_par_grade.find();
```

---

## 14. Calculer la note moyenne par année de sortie

### 14.1 Map

```js
var map = function() {
  if (this.year && this.grades && this.grades.length > 0) {
    this.grades.forEach(grade => {
      emit(this.year, grade.score);
    });
  }
};
```

### 14.2 Reduce

```js
var reduce = function(key, values) {
  const sum = Array.sum(values);
  const count = values.length;
  return { sum: sum, count: count };
};
```

### 14.3 Finalize

```js
var finalize = function(key, value) {
  return value.count > 0 ? value.sum / value.count : 0;
};
```

### 14.4 Exécution

```js
db.films.mapReduce(map, reduce, { out: "moyenne_par_annee", finalize: finalize });
db.moyenne_par_annee.find().sort({ _id: 1 });
```

---

## 15. Identifier les réalisateurs dont la note moyenne de tous leurs films est supérieure à 80

### 15.1 Map

```js
var map = function() {
  if (this.director && this.grades && this.grades.length > 0) {
    this.grades.forEach(grade => {
      emit(this.director, grade.score);
    });
  }
};
```

### 15.2 Reduce

```js
var reduce = function(key, values) {
  const sum = Array.sum(values);
  const count = values.length;
  return { sum: sum, count: count };
};
```

### 15.3 Finalize

```js
var finalize = function(key, value) {
  const average = value.count > 0 ? value.sum / value.count : 0;
  return { average: average, count: value.count };
};
```

### 15.4 Exécution

```js
db.films.mapReduce(map, reduce, { out: "realisateurs_note_80", finalize: finalize });
db.realisateurs_note_80.find({ value: { $elemMatch: { average: { $gt: 80 } } } });
// Ou plus simplement :
db.realisateurs_note_80.aggregate([
  { $match: { "value.average": { $gt: 80 } } },
  { $sort: { "value.average": -1 } }
]);
```

---

## 🧾 Conclusion

Ce TP a permis de maîtriser MapReduce dans MongoDB à travers :

- Agrégations simples (compter, sommer)
- Calculs statistiques (moyennes, maximums)
- Manipulation de tableaux et d'objets complexes
- Traitement de doublons et de structures imbriquées
- Utilisation de la fonction `finalize` pour post-traitement

La maîtrise de MapReduce permet de résoudre des problématiques analytiques avancées sur de très grands volumes de données.

**Note :** MapReduce a été partiellement remplacé par l'agrégation (`$group`, `$match`, etc.) dans les versions récentes de MongoDB, mais reste utile pour des cas complexes.
