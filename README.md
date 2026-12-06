# BiblioJDBCL3 — Gestion des livres d'une bibliothèque universitaire

Application Java en mode console qui gère le fonds de livres d'une bibliothèque universitaire et les emprunts des étudiants. Toute la persistance passe par JDBC pur (`java.sql.*`), sans ORM (pas de JPA, pas d'Hibernate).

Projet réalisé dans le cadre du cours de Licence 3 (ISI), en 2 séances de 3 heures.

## Contexte

La bibliothèque gérait ses livres sur un cahier : impossible de savoir combien d'exemplaires étaient disponibles, qui avait emprunté quoi, ni quels emprunts étaient en retard. L'application résout ces trois problèmes.

## Stack technique

| Élément | Choix |
|---|---|
| Langage | Java 17 ou supérieur |
| Build | Maven |
| SGBD | PostgreSQL 15+ ou MySQL 8+ |
| Driver | `org.postgresql:postgresql` ou `com.mysql:mysql-connector-j` |
| Accès aux données | JDBC pur (`java.sql.*`), ORM interdit |
| Interface | Console (menu texte avec `Scanner`) |
| Tests | JUnit 5 |
| Base locale | Docker recommandé |

## Fonctionnalités

Le menu principal propose six modules.

### Module 1 — Catégories
- Ajouter, modifier, supprimer une catégorie (libellé unique)
- Lister les catégories avec le nombre de livres de chacune
- Refuser la suppression d'une catégorie qui contient encore des livres (message clair)

### Module 2 — Auteurs
- CRUD complet (nom, prénom, nationalité)
- Recherche par nom, partielle et insensible à la casse
- Liste des livres d'un auteur

### Module 3 — Livres
- Ajouter un livre : ISBN (unique), titre, année de publication, éditeur, nombre de pages, catégorie, nombre d'exemplaires total
- Associer un auteur à un livre (un livre a un seul auteur ; un auteur peut avoir écrit plusieurs livres)
- Modifier, supprimer un livre (suppression refusée si un emprunt est en cours)
- Recherche par titre, ISBN, auteur ou catégorie
- Détail d'un livre : auteur, catégorie, exemplaires disponibles / total
- Bonus : pagination des listes (10 livres par page)

### Module 4 — Étudiants
- CRUD : matricule (unique), nom, prénom, email (unique), filière, niveau (L1 à M2)
- Recherche par matricule ou par nom
- Historique des emprunts d'un étudiant

### Module 5 — Emprunts
- Enregistrer un emprunt : date d'emprunt = aujourd'hui, date de retour prévue = +14 jours
- Règles métier vérifiées avant chaque emprunt :
  - au moins un exemplaire disponible ;
  - l'étudiant a moins de 3 emprunts en cours ;
  - l'étudiant n'a aucun emprunt en retard.
- L'emprunt et la décrémentation du stock se font dans une seule transaction
- Enregistrer un retour (date de retour effective et réincrémentation du stock) dans une transaction
- Lister les emprunts en cours et en retard, avec le nombre de jours de retard
- Bonus : pénalité de 100 FCFA par jour de retard calculée au retour

Un emprunt est en cours tant que sa date de retour effective est vide. Il est en retard quand il est en cours et que sa date de retour prévue est dépassée.

### Module 6 — Statistiques
Toutes calculées en SQL (regroupements, comptages, jointures), pas en Java :
- les 5 livres les plus empruntés ;
- le nombre d'emprunts par catégorie ;
- les 5 étudiants les plus actifs ;
- le taux d'occupation du fonds (exemplaires empruntés / total).

## Architecture

Le code suit quatre couches. Chaque couche n'appelle que celle du dessous :

présentation → service → DAO → base de données

Aucune requête SQL n'apparaît en dehors de la couche DAO.

| Couche | Package | Responsabilité |
|---|---|---|
| Modèle | `sn.isi.biblio.model` | Classes métier : `Book`, `Author`, `Category`, `Student`, `Loan` |
| DAO | `sn.isi.biblio.dao` | Interfaces et implémentations JDBC, une par entité |
| Service | `sn.isi.biblio.service` | Règles métier, transactions, validation des saisies |
| Présentation | `sn.isi.biblio.ui` | Menus console, affichage, lecture clavier |
| Config | `sn.isi.biblio.config` | Connexion à la base, lecture de `db.properties` |
| Exceptions | `sn.isi.biblio.exception` | `DaoException`, `BusinessRuleException` |

### Arborescence

```
biblio-l3/
├── pom.xml
├── README.md
├── docker-compose.yml
├── sql/
│   ├── schema-postgres.sql
│   ├── schema-mysql.sql
│   └── data.sql
└── src/
    ├── main/java/sn/isi/biblio/
    │   ├── Main.java
    │   ├── config/DatabaseConnection.java
    │   ├── model/
    │   ├── dao/
    │   ├── service/
    │   ├── ui/
    │   └── exception/
    ├── main/resources/db.properties
    └── test/java/sn/isi/biblio/
```

### Modèle de données

Cinq tables : une catégorie regroupe plusieurs livres, un auteur peut avoir écrit plusieurs livres (chaque livre a un seul auteur), et chaque emprunt relie un étudiant à un livre.

| Table | Rôle | Clés et contraintes principales |
|---|---|---|
| `category` | Classement des livres | Clé primaire `id`, `label` unique |
| `author` | Auteurs | Clé primaire `id` |
| `book` | Fonds documentaire | Clé primaire `id`, `isbn` unique, clés étrangères `category_id` et `author_id`, `available_copies` entre 0 et `total_copies` |
| `student` | Emprunteurs | Clé primaire `id`, `student_number` et `email` uniques |
| `loan` | Emprunts | Clé primaire `id`, clés étrangères `student_id` et `book_id`, `return_date` vide tant que le livre n'est pas rendu |

### Principes JDBC appliqués

- Requêtes paramétrées uniquement (`PreparedStatement`), aucune concaténation de saisie dans le SQL
- Fermeture des ressources avec `try-with-resources`
- Connexion centralisée dans une seule classe, `DatabaseConnection`, qui lit `db.properties`
- Récupération des clés générées après chaque insertion
- Transactions pour l'emprunt et le retour (validation ou annulation en cas d'erreur)
- Exceptions SQL capturées dans les DAO et relancées en `DaoException` ; l'interface affiche toujours un message lisible
- Une méthode de mapping par DAO pour transformer une ligne en objet métier
- Détail d'un livre (auteur et catégorie) obtenu en une seule requête avec jointure
- Portabilité : seul `db.properties` change entre PostgreSQL et MySQL

## Configuration et tests

Les paramètres de connexion (URL, utilisateur, mot de passe) ne sont jamais écrits en dur : ils sont lus depuis `src/main/resources/db.properties`, non versionné. Un fichier `db.properties.example` est fourni dans le dépôt. Les tests unitaires utilisent JUnit 5, dont un test sur l'annulation (rollback) d'un emprunt refusé.

## Auteur

Fatou Samb — Licence 3 Génie logiciel, Institut Supérieur d'Informatique (ISI)

Projet encadré par Abdoulaye GAYE.
