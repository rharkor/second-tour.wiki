# Description de la base de données

## ```1. DICTIONNAIRE DES RELATIONS DE LA BASE DE DONNEES```
<br>

| RELATION      | DESCRIPTION                                                                     |  
|---------------|---------------------------------------------------------------------------------|
| CANDIDATS     | Ensemble des candidats se présentant au second tour                             |
| SERIE         | Ensemble des séries disponibles dans le lycée ( ici générale et technologique ) |
| MATIERES      | Ensemble des matières possible au second tour                                   |
| LISTE_MATIERE | Ensemble des matières évaluées par un professeur                                |
| CHOIX_MATIERE | Choix des 2 matières d'un candidat                                              |
| PROFESSEUR    | Ensemble des professeurs examinteur au second tour                              |
| UTILISATEURS  | Ensemble des utilisateurs pouvant se connecter a l'application web              |
| SALLE         | Ensemble des salles disponibles                                                 |
| CRENEAU       | Ensemble de créneaux disponibles                                                |
| TOKEN         | Ensemble des utilisateurs qui n'ont pas encore activé leur compte               |
| HORAIRES      | Ensemble des haoraires d'arrivée et de départ de chaque professeurs             |

<br>

## ```2. SCHEMA DES RELATIONS DE LA BASE DE DONNEES```

<br>

| RELATION      | SCHEMA                                                                         | CLE PRIMAIRE     | CLE UNIQUE                                      |  
|---------------|--------------------------------------------------------------------------------|------------------|-------------------------------------------------|
| CANDIDATS     | ID_CANDIDAT, NOM, PRENOM, ID_SERIE, TIERS_TEMPS, ABSENT                        | ID_CANDIDAT      |                                                 |
| SERIE         | ID_SERIE, NOM, SPECIALITE1, SPECIALITE2                                        | ID_SERIE         | NOM, SPECIALITE1, SPECIALITE2                   |
| MATIERES      | ID_MATIERE, ID_SERIE, NOM, NOM_COMPLET, TEMPS_PREPARATION, TEMPS_PREPARATION_TIERS_TEMPS, TEMPS_PASSAGE, TEMPS_PASSAGE_TIERS_TEMPS, LOGE | ID_MATIERE       | NOM, NOM_COMPLET, TEMPS_PREPARATION, TEMPS_PASSAGE  |
| LISTE_MATIERE | ID_LISTE_MATIERE, ID_PROFESSSEUR, ID_MATIERE                                   | ID_LISTE_MATIERE | ID_PROFESSEUR, ID_MATIERE                       |
| CHOIX_MATIERE | ID_CHOIX_MATIERE, ID_CANDIDAT, MATIERE1, MATIERE2                              | ID_CHOIX_MATIERE | ID_CANDIDAT, ID_MATIERE, DEBUT_PREPARATION      |
| PROFESSEUR    | ID_PROFESSEUR, ID_UTILISATEUR, NOM, PRENOM, SALLE, HEURE_ARRIVEE, HEURE_DEPART | ID_PROFESSEUR    | ID_UTILISATEUR, NOM, PRENOM                     |
| UTILISATEURS  | ID_UTILISATEUR, EMAIL, MOT_DE_PASSE, ADMIN                                     | ID_UTILISATEUR   | EMAIL, ADMIN                                    |
| SALLE         | ID_SALLE, NUMERO                                                               | ID_SALLE         | NUMERO                                          |
| CRENEAU       | ID_CRENEAU, ID_CANDIDAT, ID_MATIERE, ID_SALLE, DEBUT_PREPARATION, FIN_PREPARATION, FIN          | ID_CRENEAU       | ID_CANDIDAT                                     |
| TOKEN         | ID_TOKEN, EMAIL, TOKEN, ADMIN                                                  |                  |                        |
| HORAIRES      | ID_HORAIRE, HORAIRE_ARR1, HORAIRE_DEP1, HORAIRE_ARR2, HORAIRE_DEP2, HORAIRE_ARR3, HORAIRE_DEP3, ID_PROFESSEUR | ID_HORAIRE | ID_PROFESSEUR          |

<br>

## ```3. DICTIONNAIRE DES ATTRIBUTS DE LA BASE DE DONNEES```

<br>

| RELATION      | ATTRIBUT          | TYPE     | TAILLE | O/F | DESCRIPION                                                     |  
|---------------|-------------------|----------|:------:|:---:|----------------------------------------------------------------|
|```CANDIDATS```| ID_CANDIDAT       | NUMBER   |        | O   | Identifiant du candidat                                        |
|               | NOM               | VARCHAR2 | 200    | O   | Nom du candidat                                                |
|               | PRENOM            | VARCHAR2 | 150    | O   | Prénom du candidat                                             |
|               | ID_SERIE          | NUMBER   |        | O   | Identifiant de la série du candidat                            |
|               | TIERS_TEMPS       | BOOL     |        | O   | TRUE si le candidat dispose d'un tiers-temps sinon FALSE       |
|               | ABSENT            | BOOL     |        | O   | TRUE si le candidat ne se présente pas à l'épreuve sinon FALSE |
|||||||
|```SERIE```    | ID_SERIE          | NUMBER     |        | O   | Identifiant de la série                                      |
|               | NOM               | VARCHAR2   | 40     | O   | Nom de la série (Général ou STI2D)                           |
|               | SPECIALITE1       | VARCHAR2   | 50     | O   | Nom de la spécialité                                         |
|               | SPECIALITE2       | VARCHAR2   | 50     | F   | Nom de la deuxième spécialité NULL pour les séries STI2D     |
|||||||
|```MATIERES``` | ID_MATIERE                    | NUMBER   |        | O   | Identifiant de la matière                                   |
|               | ID_SERIE                      | NUMBER   |        | O   | Identifiant de la série auquelle cette matière est associée |
|               | NOM                           | VARCHAR2 | 30     | O   | Nom de la matière                                           |
|               | NOM_COMPLET                   | VARCHAR2 | 60     | O   | Nom complet de la matière                                   |
|               | TEMPS_PREPARATION             | NUMBER   |        | O   | Temps de préparation à l'épreuve                            |
|               | TEMPS_PREPARATION_TIERS_TEMPS | NUMBER   |        | O   | Temps de préparation à l'épreuve pour les candidats ayant un tiers temps                            |
|               | TEMPS_PASSAGE                 | NUMBER   |        | O   | Durée du passage de l'épreuve                               |
|               | TEMPS_PASSAGE_TIERS_TEMPS     | NUMBER   |        | O   | Durée du passage de l'épreuve pour les candidats ayant un tiers temps                              |
|               | LOGE                          | NUMBER   |        | F   | Loge associée au passage                                    |
|||||||
|```LISTE_MATIERE```| ID_LISTE_MATIERE  | NUMBER  |        | O   | Identifiant de la liste des matières évaluées par un professeur |
|                   | ID_PROFESSEUR     | NUMBER  |        | O   | Identifiant du professeur                                       |
|                   | ID_MATIERE        | NUMBER  |        | O   | Identifiant de la matière                                       |
|||||||
|```CHOIX_MATIERE```| ID_CHOIX_MATIERE  | NUMBER  |        | O   | Identifiant du choix des matières du candidat               |
|                   | ID_CANDIDAT       | NUMBER  |        | O   | Identifiant du candidat                                     |
|                   | MATIERE1          | NUMBER  |        | F   | Matière choisie 1                                           |
|                   | MATIERE2          | NUMBER  |        | F   | Matière choisie 2                                           |
|||||||
|```PROFESSEUR```| ID_PROFESSEUR     | NUMBER   |        | O   | Identifiant du professeur                                     |
|                | ID_UTILISATEUR    | NUMBER   |        | O   | Identifiant de l'utilisateur                                  |
|                | NOM               | VARCHAR2 | 30     | O   | Nom du professeur                                             |
|                | PRENOM            | VARCHAR2 | 30     | O   | Prénom du professeur                                          |
|                | MATIERE           | NUMBER   |        | O   | Matière évaluée                                               |
|                | SALLE             | NUMBER   |        | O   | Salle d'examen                                                |
|                | HEURE_ARRIVEE     | DATETIME |        | O   | Heure d'arrivée du professeur                                 |
|                | HEURE_DEPART      | DATETIME |        | O   | Heure de départ du professeur                                 |
|||||||
|```UTILISATEURS```| ID_UTILISATEUR    | NUMBER   |        | O   | Identifiant de l'utilisateur                                |
|                  | EMAIL             | VARCHAR2 | 200    | O   | Adresse mail de l'utilisateur                               |
|                  | MOT_DE_PASSE      | VARCHAR2 | 200    | O   | Mot de passe de l'utilisateur                               |
|                  | ADMIN             | BOOL     |        | O   | TRUE si l'utilisateur est un admin, sinon FALSE             |
|||||||
|```SALLE```    | ID_SALLE          | NUMBER   |        | O   | Identifiant de la salle                                        |
|               | NUMERO            | VARCHAR2 | 50     | O   | Numéro de la salle                                             |
|||||||
|```CRENEAU```  | ID_CRENEAU        | NUMBER   |        | O   | Identifiant du créneau                                         |
|               | ID_CANDIDAT       | NUMBER   |        | O   | Identifiant du candidat                                        |
|               | ID_MATIERE        | NUMBER   |        | O   | Identifiant de la matière                                      |
|               | ID_SALLE          | NUMBER   |        | O   | Identifiant de la salle                                        |
|               | DEBUT_PREPARATION | DATETIME |        | O   | Heure du début de la préparation                               |
|               | FIN_PREPARATION   | DATETIME |        | O   | Heure de la fin de la préparation                              |
|               | FIN               | DATETIME |        | O   | Heure de la fin de l'épreuve                                   |
|||||||
|```TOKEN```    | ID_TOKEN | NUMBER   |        | O   | Identifiant du token                                                    |
|               | EMAIL    | VARCHAR2 | 200    | O   | Email utilisé pour créer l'utilisateur                                  |
|               | TOKEN    | VARCHAR2 | 200    | O   | Le token                                                                |
|               | ADMIN    | BOOL     |        | O   | TRUE si l'utilisateur sera un admin, sinon FALSE                        |
|||||||
|```HORAIRES``` | ID_HORAIRE    | NUMBER   |        | O   | Identifiant des horaires                                           |
|               | HORAIRE_ARR1  | DATETIME |        | O   | Heure d'arrivée le jour 1                                          |
|               | HORAIRE_DEP1  | DATETIME |        | O   | Heure de départ le jour 1                                          |
|               | HORAIRE_ARR2  | DATETIME |        | O   | Heure d'arrivée le jour 2                                          |
|               | HORAIRE_DEP2  | DATETIME |        | O   | Heure de départ le jour 2                                          |
|               | HORAIRE_ARR3  | DATETIME |        | O   | Heure d'arrivée le jour 3                                          |
|               | HORAIRE_DEP3  | DATETIME |        | O   | Heure de départ le jour 3                                          |
|               | ID_PROFESSEUR | NUMBER   |        | O   | Identifiant du professeur                                          |
<br>

## ```4. SCHEMA DE LA BASE DE DONNEES```

<br>

```mermaid
classDiagram

    SERIE <.. CANDIDATS
    SERIE <.. MATIERES

    CANDIDATS <.. CRENEAU
    CANDIDATS <.. CHOIX_MATIERE

    SALLE <.. MATIERES
    SALLE <.. PROFESSEUR
    SALLE <.. CRENEAU

    MATIERES <.. CHOIX_MATIERE
    MATIERES <.. CRENEAU
    MATIERES <.. LISTE_MATIERE
    MATIERES <.. PROFESSEUR

    PROFESSEUR <.. UTILISATEURS
    PROFESSEUR <.. LISTE_MATIERE
    PROFESSEUR <.. HORAIRES

    class CANDIDATS {
        + id_candidat : number
        + nom : varchar2
        + prenom : varchar2
        + id_serie : number
        + tiers_temps : bool
        + absent : bool
    }

    class SERIE {
        + id_serie : number
        + nom : varchar2
        + specialite1 : varchar2
        + specialite2 : varchar2
    }

    class MATIERES {
        + id_matiere : number
        + id_serie : number
        + nom : varchar2
        + nom_complet : varchar2
        + temps_preparation : number
        + temps_preparation_tiers_temps : number
        + temps_passage : number
        + temps_passage_tiers_temps : number
        + loge : number
    }

    class LISTE_MATIERE{
        + id_liste_matiere : number
        + id_professeur : number
        + id_matiere : number
    }

    class CHOIX_MATIERE{
        + id_choix_matiere : number
        + id_candidat : number
        + matiere1 : number
        + matiere2 : number
    }

    class PROFESSEUR{
        + id_professeur : number
        + nom : varchar2
        + prenom : varchar2
        + salle : number
        + heure_arrivee : datetime
        + heure_depart : datetime
    }

    class UTILISATEURS{
        + id : number
        + id_professeur : number
        + email : varchar2
        + mot_de_passe : varchar2
        + admin : bool
    }

    class SALLE{
        + id_salle : number
        + numero : varchar2
    }

    class CRENEAU{
        + id_creneau : number
        + id_candidat : number
        + id_matiere : number
        + id_salle : number
        + debut_preparation : datetime
        + fin_preparation : datetime
        + fin : datetime
    }

    class HORAIRES{
        + id_horaire : number
        + horaire_arr1 : datetime
        + horaire_dep1 : datetime
        + horaire_arr2 : datetime
        + horaire_dep2 : datetime
        + horaire_arr3 : datetime
        + horaire_dep3 : datetime
        + id_professeur : number
    }

    class TOKEN{
        + id_token : number
        + email : varchar2
        + token : varchar2
        + admin : bool
    }
```