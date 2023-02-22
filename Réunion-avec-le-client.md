# Sommaire

1. [Résumé de la première réunion : 22 octobre 2021](https://forge.iut-larochelle.fr/lhuort/pts2021_sujet14/-/wikis/R%C3%A9union-avec-le-client#r%C3%A9sum%C3%A9-de-la-premi%C3%A8re-r%C3%A9union-22-octobre-2021)
2. [Résumé de la deuxième réunion : 18 novembre 2021](https://forge.iut-larochelle.fr/lhuort/pts2021_sujet14/-/wikis/R%C3%A9union-avec-le-client#r%C3%A9sum%C3%A9-de-la-deuxi%C3%A8me-r%C3%A9union-18-novembre-2021)
3. [Résumé de la troisième réunion : 4 février 2022](https://forge.iut-larochelle.fr/lhuort/pts2021_sujet14/-/wikis/R%C3%A9union-avec-le-client#r%C3%A9sum%C3%A9-de-la-troisi%C3%A8me-r%C3%A9union-4-f%C3%A9vrier-2022)

<br>

# Résumé de la première réunion : 22 octobre 2021

## ```SUJET GLOBAL```

Les élèves participants au second tour sont ceux qui auront eu entre 8 et 10 au BAC.
Notre but sera de créer une interface web à la fois pour les élèves, les professeurs et l'admin (Jean Michel Giraud : jean-michel.giraud@ac-poitiers.fr).
L'application web sera un calendrier permettant de visualiser à quelle heure et où auront cours les candidats.
Elle permettra aussi de simplifier le travail de monsieur Giraud qui n'aura qu'à rentrer un certain nombre de paramètres pour que le planning se fasse tout seul et de façon optimisée.

## ```DEROULE D'UNE ANNEE TYPE```

### Avant le jour J

L'admin va rentrer en paramètre:
 - le nom des candidats, leur série (+ spécialisations si série = général)
 - Les professeurs associés à chaque matière et leur salle
 - L'heure de début
Tous les paramètres rentrés précédemment peuvent être modifiable à tout moment. Même une fois les épreuves commencées !

### Jour J

Dès le matin les élèves irons se présenter à l'admin avec leurs choix de matières, c'est l'admin qui se chargera de les ajouter sur l'application. Le candidat donnera son nom et les deux matières choisies.

## ```SPECIFICATIONS SUPPLEMENTAIRES```

 - 30 minutes de pause entre chaque épreuve d'un élève.
 - Les professeurs doivent manger entre 13h et 14h, il faut donc leur prévoir une pause.
 - Le planning se génère manuellement quand l'admin clique sur le bouton, à savoir qu'une fois l'heure de début dépassée on ne pourra modifier les heures de passage de chaque élève qu'individuellement.
 - Pour prévoir les retards tous les 5 créneaux un créneau est vide.
 - Les matières 2I2D et SI sont spéciales, en effet les préparations se font dans une salle prévue pour, elles durent 1h et 30minutes de passage à l'oral, à savoir que la salle de passage n'est pas indiquée, c'est un surveillant qui viendra chercher l'élève.
 - Les candidats de la série STI2D passent le premier jour.
 - On ne mélange pas les candidats de séries différentes.
 - Les matières Math et Physique des STI2D sont regroupés en (1 salle / 2 profs / 1 élève).
 - Les matières sont à chercher sur internet (Français et Philosophie sont inclus de base). 

Pour les STI2D c'est : 

   - Math / Physique
   - 2I2D
   - Philo
   - Français  

Pour les S c'est :
   - Philo
   - Français
   - Spécialité1
   - Spécialité2

<br>

 - Les noms des professeurs assignés aux élèves ne sont visibles que par l'administrateur.
 - Il faudra générer des feuilles d'émargement pour chaque prof/salle avec comme info : 

    | Nom du candidat | Heure de début de la préparation | Heure de début de passage | Heure de fin | Emargement     |  
    | :-------------- | :------------------------------: | :-----------------------: | :----------: | -------------: |  
    | NOMCANDIDAT1    | 8h00                             | 8h30                      | 9h00         | ...            | 
    | NOMCANDIDAT2    | 8h30                             | 9h00                      | 9h30         | ...            |  

 - La loge est considérée comme une salle à par entière et aura donc sa propre feuille d'émargement.
 - L'accès au compte admin se fera grâce à un système d'identifiant (nom d'utilisateur, mot de passe).
 - Le calendrier sera accessible de partout sans besoin de compte, il pourra aussi être imprimable.
 - Le fichier Excel fourni avant le jour J devra respecter le format suivant : 
    | Nom du candidat | Série   | Spécialisation |
    | :-------------- | :-----: | -------------: |
    | NOMCANDIDAT1    | STI2D   |                |
    | NOMCANDIDAT2    | S       | SI             |
    | NOMCANDIDAT2    | S       | SVT            |

<br>

# Résumé de la deuxième réunion : 18 novembre 2021

## ```SUJET GLOBAL```

Nous sommes revenus sur l’avancement du développement depuis la première rencontre avec le client et notre professeur encadrant ainsi que les modifications à implémenter. 

<br>

## ```MODIFICATIONS A APPORTER :```

- Système de case à cocher pour la sélection des matières lors de la création ou la modification des élèves (A discuter)
- Faire une distinction (dans le calendrier PDF aussi) entre la série générale et la série STI2D 
- Les profs de langue peuvent faire toutes les séries (Voir changement globale pour éviter les doublons de professeurs)
- Pour les élèves disposants d’un tier temps, il s’applique à la fois sur la préparation que sur le temps de passage (A discuter avec M. Malki)
- Générer automatiquement les matières lors de la création d'une série

<br>

## ```AJOUTS A IMPLEMENTER :``` 
- Rajouter un bouton " i " pour faire un onglet plus d'information sur les tableau (menu déroulant)
- Ajouter heure de début pour les profs (ex : s'ils arrivent plus tard). Heure de départ également
- Modifier la gestion du compte prise en compte des admins et autres  
- Rajouter l'informations jour pour les créneaux
- Rajouter une case pour les absences des élèves (A demander plus d'informations)
<br>

---

## ```PARTIE PROF :```
- Supprimer le bouton imprimer
- Supprimer la colonne émargement (Plutôt la cacher car sinon erreur lors de la génération du PDF)
- Demande d'accord pour l'utilisation de l'adresse mail académique du prof (Mail/Token Création du compte)

<br>

# Résumé de la troisième réunion : 4 février 2022

## ```SUJET GLOBAL```

Le développement de notre site étant bien avancé, nous avons parlé des dernières modifications à apporter et de la possibilité d'héberger notre site sur un serveur le plus vite possible pour que le client puisse le tester en temps réel. 

<br>

## ```MODIFICATIONS A APPORTER :```
- Bien séparer les séries générales et technologiques sur le calendrier en pdf
- Ajouter la matière et la série de chaque élèves sur la feuille d'émargement
- Agrandir le numéro de la salle sur la feuille d'émargement

<br>

## ```AJOUTS A IMPLEMENTER :``` 
- Ajouter un bouton modifier pour les matières tel que philosophie et français, qui sont générées automatiquement
- Mettre en place un moyen de voir les jours réels sur les différents emplois du temps
- Faire des tests
