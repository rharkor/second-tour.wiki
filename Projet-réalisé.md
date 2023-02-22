# Fonctionnalités implémentées

## Partie accueil

<details>
<summary>


</summary>

### Page d'accueil (route: "/")

<details>
<summary>


</summary>

- Page d'accueil affichant tous les créneaux de tous les élèves:

<details>
<summary>Détails :</summary>

> L'affichage comprend :
>
> - Nom
> - Prénom
> - Série
> - Epreuve 1
> - Epreuve 2
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![Capture](uploads/2da3b28f21edba87bb747183deea9bc0/Capture.JPG)
>
> </details>

</details>

- Bas de page sur la page d'accueil

<details>
<summary>Détails :</summary>

> Le bas de page renseigne les informations principales du site comme :
>
> - Adresse du lycée
> - Téléphone et fax de contact
> - Conditions générales d'utilisation
> - Email de contact du lycée
> - Copyright
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![Capture](uploads/76f919f35216fff18a94073990ec25ff/Capture.JPG)
>
> </details>

</details>

- Filtres de recherche

<details>
<summary>Détails :</summary>

> Les filtres de recherches permettent d'aller plus vite dans le traitement de l'information.
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/62ca4b1061b374b644ede8f60bd78fb8/image.png)
>
> </details>_Les filtres ne peuvent se combiner_

</details>
</details>

### Page de connexion (route: "/connexion")

<details>
<summary>


</summary>

- Page servant aux administrateurs et professeurs à accéder à l'espace admin

> 
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/27a06deab9e109db7cf43fa2c059eefa/image.png)
>
> </details>

</details>

### Page des CGU (route: "/cgu")

<details>
<summary>


</summary>

- Affichage du pdf des CGU

<details>
<summary>Details :</summary>

> Cet affichage permets de lire les cgu au format pdf ou encore de les télécharger.
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/eb663765817d05c8ad7a7395dafaabde/image.png)
>
> </details>

</details>
</details>
</details>

## Partie admin

<details>
<summary>


</summary>

### Page d'accueil (route: "/admin/accueil")

<details>
<summary>


</summary>

- Calendrier des candidats

<details>
<summary>Details :</summary>

> Sur cette page nous avons accès au calendrier des candidats.\
> L'affichage comprend :
>
> - Nom
> - Prénom
> - Série
> - Epreuve 1
> - Epreuve 2
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/7920945bd96ce8a6b6fc01c6fdc16bab/image.png)
>
> </details>

</details>

- Savoir si le calendrier est complet

<details>
<summary>Details :</summary>

> Nous pouvons connaître à tout moment l'état de complétion du calendrier, ce qui permets de ne pas oublier de rajouter les créneaux manquants si il y en a.
>
> <details>
> <summary>Images d'exemple :</summary>
>
> Calendrier non complet :\
> ![image](uploads/9dc01ec8c237c0f6109806aef6c8f800/image.png)
>
> Calendrier complet :\
> ![image](uploads/96ec85f05158b23576a527b847f399ce/image.png)
>
> </details>

</details>

- Pouvoir générer le calendrier

<details>
<summary>Details :</summary>

> Grâce au bouton `Générer le calendrier` nous pouvons activer le scripts de génération du calendrier. Celui ci pouvais prendre plusieurs minutes dans les premières versions et à été optimisé jusqu'à ne prendre plus que seulement quelques secondes dans les dernières versions.
>
> <details>
> <summary>Vidéo d'exemple :</summary>
>
> Génération du calendrier   
> ![test_cal_apres](uploads/835d52b5378607db70b4f5d77188c693/test_cal_apres.mp4)
>
> </details>

</details>

- Télécharger les créneaux des candidats

<details>
<summary>Details :</summary>

> Grâce au bouton `Télécharger` nous pouvons télécharger tous les créneaux en pdf.
>
> <details>
> <summary>Vidéo d'exemple :</summary>
>
> ![telecharger_creneaux](uploads/92dd007ae2239a1c827b12854629f770/telecharger_creneaux.mp4)
>
> </details>

</details>

- Télécharger le contenu de la Base de Données (sous forme de tableur)

<details>
<summary>Details :</summary>

> Grâce au bouton `Exporter au format XLSX` nous pouvons obtenir un fichier contenant toutes les informations stockées dans la base de donnée.
>
> <details>
> <summary>Vidéo d'exemple :</summary>
>
> ![export_xlsx](uploads/10fbee7fe9d8dadbfbaad29f8e2eac11/export_xlsx.mp4)
>
> </details>

</details>
</details>

### Salles (route: "/admin/salles")

<details>
<summary>


</summary>

- Affichage des salles

<details>
<summary>Details :</summary>

> Sur cette page nous avons accès à toutes les salles disponibles.\
> L'affichage comprend le numéro de la salle (suivi de `loge` si ça en est une).
>
> <details>
> <summary>Images d'exemple :</summary>
>
> ![image](uploads/ae4ead842f3880ed68ca6ea8ea320c88/image.png)
>
> Salle avec loge : ![image](uploads/46fdf4e21bcd89896dcb75e4c006136d/image.png)
>
> </details>

</details>

- Tableaux pliables

<details>
<summary>Details :</summary>

> Ces tableaux pliables et dépliables permettent d'afficher du contenu supplémentaire (ici les professeurs liés à la salle puis les élèves liés à ceux-ci). Cela permet d'avoir un affichage très simple mais très complet lorsque les tableaux sont étendus.
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/a564d49b5372b4409e4231feeed32cd9/image.png)
>
> </details>

</details>

- Télécharger les fiches d'émargements

<details>
<summary>Details :</summary>

> Nous pouvons télécharger les fiches d'émargements de toutes les salles d'un coup (ou simplement d'une salle).
>
> <details>
> <summary>Image d'exemple :</summary>
>
> Téléchargement simple (appui sur le bouton `Télécharger` à droite de la salle voulue) ![image](uploads/a2b1742345af6bd3fb29011a38e80657/image.png)
>
> Téléchargement de toutes les listes d'émargements (appui sur le bouton `Télécharger les fiches d'émargement` en haut à gauche ![image](uploads/2e6f44d2676b401b98a470de0e884305/image.png)
>
> </details>

</details>

- Ajouter/Modifier une salle

<details>
<summary>Details :</summary>

> Pour ajouter une salle il faut cliquer sur `Ajouter` en haut à droite. Pour modifier une salle il faut cliquer sur `Modifier` à droite du nom de la salle voulue
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/7e9d73300465ace069888717a8546915/image.png)
>
> </details>

</details>

- Supprimer une salle

<details>
<summary>Details :</summary>

> Pour supprimer une salle il faut cliquer sur `supprimer` à droite de la salle voulue. La suppression d'une salle induit les actions suivantes :
>
> - Modification des professeurs assignés à cette salle
> - Suppression des créneaux liés à cette salle
> - Suppression des matières liés à cette salle
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/ea57420d5ae1d38fdea0db7e3b6971da/image.png)
>
> </details>

</details>
</details>

### Series (route: "/admin/series")

<details>
<summary>


</summary>

- Affichage des series

<details>
<summary>Details :</summary>

> Sur cette page nous avons accès à toutes les séries disponibles.\
> L'affichage comprend le nom de la série et sa spécialité si il y en à une.
>
> <details>
> <summary>Images d'exemple :</summary>
>
> ![image](uploads/657a0472c61bd956595d8c1bb08bd0d0/image.png)
>
> </details>

</details>

- Tableaux pliables

<details>
<summary>Details :</summary>

> Ces tableaux pliables et dépliables permettent d'afficher du contenu supplémentaire (ici les élèves liés à la série). Cela permet d'avoir un affichage très simple mais très complet lorsque les tableaux sont étendus.
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/61a7070aa2834dbe1a90e0e8f550ce8a/image.png)
>
> </details>

</details>

- Ajouter/Modifier une série

<details>
<summary>Details :</summary>

> Pour ajouter une série il faut cliquer sur `Ajouter` en haut à droite. Pour modifier une série il faut cliquer sur `Modifier` à droite du nom de la série voulue
>
> <details>
> <summary>Image d'exemple :</summary>
>
> Série générale :\
> ![image](uploads/a23d96bc95af9e9c3de8b976e65e72de/image.png)
>
> Série Technologique :\
> ![image](uploads/0940a9ef8983803f9603dae030f3fa17/image.png)
>
> </details>

</details>

- Supprimer une série

<details>
<summary>Details :</summary>

> Pour supprimer une série il faut cliquer sur `supprimer` à droite de la série voulue. La suppression d'une série induit les actions suivantes :
>
> - Suppression des créneaux liés aux candidats liés à cette série
> - Suppression des choix de matières liés aux candidats liés à cette série
> - Suppression des candidats liés à cette série
> - Suppression des choix de matières des professeurs liés à cette série
> - Suppression des matières liés à cette série
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/c9eacae7894232725949913e2285b917/image.png)
>
> </details>

</details>
</details>

### Matières (route: "/admin/matieres")

<details>
<summary>


</summary>

- Affichage des matières

<details>
<summary>Details :</summary>

> Sur cette page nous avons accès à toutes les matières disponibles.\
> L'affichage comprend le nom de la matière, sa série associé, temps de préparation, temps de passage et loge assigné si il y en à une.
>
> <details>
> <summary>Images d'exemple :</summary>
>
> ![Capture](uploads/185bb8d22b99a6d5d6a1a566b86cb2a0/Capture.JPG)
>
> </details>

</details>

- Tableaux pliables

<details>
<summary>Details :</summary>

> Ces tableaux pliables et dépliables permettent d'afficher du contenu supplémentaire (ici les élèves liés à la matière). Cela permet d'avoir un affichage très simple mais très complet lorsque les tableaux sont étendus.
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/60b94d6e1e47bb7e09340f58be4ebefc/image.png)
>
> </details>

</details>

- Ajouter/Modifier une matière

<details>
<summary>Details :</summary>

> Pour ajouter une matière il faut cliquer sur `Ajouter` en haut à droite. Pour modifier une matière il faut cliquer sur `Modifier` à droite du nom de la matière voulue
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/2c7aaeaedad2e79b2d1086b290fcf3e3/image.png)
>
> </details>

</details>

- Supprimer une matière

<details>
<summary>Details :</summary>

> Pour supprimer une matière il faut cliquer sur `supprimer` à droite de la matière voulue. La suppression d'une matière induit les actions suivantes :
>
> - Suppression du choix matière des professeurs liés à cette matière
> - Suppression des créneaux liés à cette matière
> - Suppression des choix matières des étudiants liés à cette matière
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/b29c839854d057e259e2c6ad49d8a503/image.png)
>
> </details>

</details>
</details>

### Candidats (route: "/admin/candidats")

<details>
<summary>


</summary>

- Affichage des candidats

<details>
<summary>Details :</summary>

> Sur cette page nous avons accès à tous les candidats disponibles.\
> L'affichage comprend le nom, prénom, série, matières choisies et tiers temps du candidat. Il y à aussi un indicateur de si l'élève est présent ou non (vert : présent, rouge: absent)
>
> <details>
> <summary>Images d'exemple :</summary>
>
> ![image](uploads/d500c4f2b2b8e7fa68141ce1d21a546d/image.png)
>
> </details>

</details>

- Tableaux pliables

<details>
<summary>Details :</summary>

> Ces tableaux pliables et dépliables permettent d'afficher du contenu supplémentaire (ici les matières liés au choix du candidat). Cela permet d'avoir un affichage très simple mais très complet lorsque les tableaux sont étendus.
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/ab2df27263f9bdd629c0367f54630f1b/image.png)
>
> </details>

</details>

- Ajouter/Modifier un candidat

<details>
<summary>Details :</summary>

> Pour ajouter un candidat il faut cliquer sur `Ajouter` en haut à droite. Pour modifier un candidat il faut cliquer sur `Modifier` à droite du nom du candidat voulue
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/cfc627bff07d43fcf6eef294a5b899e0/image.png)
>
> </details>

</details>

- Supprimer un candidat

<details>
<summary>Details :</summary>

> Pour supprimer un candidat il faut cliquer sur `supprimer` à droite du candidat voulue (ou `supprimer tout les candidats` pour tous les supprimer). La suppression d'un candidat induit les actions suivantes :
>
> - Suppression des créneaux liés au candidat
> - Suppression des choix de matières liés au candidat
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/22eda04166a202d4774fa162b1c8a9d9/image.png)
>
> </details>

</details>
</details>

### Professeurs (route: "/admin/professeurs")

<details>
<summary>


</summary>

- Affichage des professeurs

<details>
<summary>Details :</summary>

> Sur cette page nous avons accès à tous les professeurs disponibles.\
> L'affichage comprend le nom, prénom, série, matières choisies et salle associé à ce professeur.
>
> <details>
> <summary>Images d'exemple :</summary>
>
> ![image](uploads/a99fb446b1d7a544004b3f35357cee16/image.png)
>
> </details>

</details>

- Tableaux pliables

<details>
<summary>Details :</summary>

> Ces tableaux pliables et dépliables permettent d'afficher du contenu supplémentaire (ici les candidats liés au professeur). Cela permet d'avoir un affichage très simple mais très complet lorsque les tableaux sont étendus.
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/9780477eeb14a9e0cd762478053dcc5c/image.png)
>
> </details>

</details>

- Ajouter/Modifier un professeur

<details>
<summary>Details :</summary>

> Pour ajouter un professeur il faut cliquer sur `Ajouter` en haut à droite. Pour modifier un professeur il faut cliquer sur `Modifier` à droite du nom du professeur voulue
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/bd5d357aae924e25bc206fa8b58deb2d/image.png)
>
> </details>

</details>

- Supprimer un professeur

<details>
<summary>Details :</summary>

> Pour supprimer un professeur il faut cliquer sur `supprimer` à droite du professeur voulue. La suppression d'un professeur induit les actions suivantes :
>
> - Suppression des créneaux liés à ce professeur
> - Suppression des comptes utilisateur liés à ce professeur
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/cd77fbcb9963d3b2cd155ab5132de931/image.png)
>
> </details>

</details>
</details>

#### Creneaux (route: "/admin/creneau")

<details>
<summary>


</summary>

- Affichage des créneaux

<details>
<summary>Details :</summary>

> Sur cette page nous avons accès à tous les créneaux disponibles.\
> L'affichage comprend le nom, prénom, matière, salle, jour, et horaires associé à ce créneau.
>
> <details>
> <summary>Images d'exemple :</summary>
>
> ![image](uploads/62068814f05c06e5f375d97326772bb6/image.png)
>
> </details>

</details>

- Ajouter/Modifier un créneau

<details>
<summary>Details :</summary>

> Pour ajouter un créneau il faut cliquer sur `Ajouter` en haut à droite. Pour modifier un créneau il faut cliquer sur `Modifier` à droite du nom du créneau voulue
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/d0454e5f8d5408147005a1ca58f655ab/image.png)
>
> </details>

</details>

- Supprimer un créneau

<details>
<summary>Details :</summary>

> Pour supprimer un créneau il faut cliquer sur `supprimer` à droite du créneau voulu (pour supprimer tous les créneaux d'un clic, appuyer sur `supprimer tous les créneaux` en haut à droite).
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/0e4ba4fc1f88a120a1dc34a4a4352291/image.png)
>
> </details>

</details>
</details>

### Comptes (route: "/admin/compte")

<details>
<summary>


</summary>

- Affichage des comptes

<details>
<summary>Details :</summary>

> Sur cette page nous avons accès à tous les comptes disponibles.\
> L'affichage comprend l'email, et le type de compte (affiche aussi les token liés aux comptes).
>
> <details>
> <summary>Images d'exemple :</summary>
>
> ![image](uploads/a2f2c331d80724a3945f47409db62a5e/image.png)
>
> </details>

</details>

- Ajouter un compte

<details>
<summary>Details :</summary>

> Pour ajouter un compte il faut cliquer sur `Ajouter` en haut à droite puis renseigner l'email du compte et si c'est un professeur ou administrateur.
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/fc38150ab607edda9a8bb0428010e460/image.png)
>
> </details>

</details>

- Supprimer un compte

<details>
<summary>Details :</summary>

> Pour supprimer un compte il faut cliquer sur `supprimer` à droite du compte voulu.
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/4662c2b49b134b84f375e31b39beca04/image.png)
>
> </details>

</details>
</details>
</details>


## Partie professeur

<details>
<summary>


</summary>

### Page d'enregistrement d'un compte (route: "/register/:token")

<details>
<summary>


</summary>

- Inscription du compte

<details>
<summary>Details :</summary>

> Pour confirmer l'inscription d'un professeur il suffît de :
>
> - Créer un mot de passe
> - Accepter les CGU
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/146892bf4cd80a08ba2fe58cb70cdfba/image.png)
>
> </details>

</details>
</details>

### Page d'accueil (route: "/professeur/accueil")

<details>
<summary>


</summary>

- Affichage des créneaux du professeur

<details>
<summary>Details :</summary>

> L'affichage comprends les nom, prénoms et horaires de passage des candidats.
>
> <details>
> <summary>Image d'exemple :</summary>
>
> ![image](uploads/1e3f2bf73617ee0d1d917d4f5c805f9c/image.png)
>
> </details>

</details>
</details>
</details>

# Rétrospective finale  
## Rétrospective individuelle  
### Maude  
Au cours de ce projet j'ai pu apprendre de nombreuses choses, en effet, comme nous devions mener un projet de A à Z et dans notre cas, sans contraintes techniques définie par notre client. Nous avons dû penser à chaque détails de notre application, faire le choix le plus judicieux concernant les technologies à utiliser comme le Framework, les langages de programmation… J'ai donc appris à utiliser le Framework Flask et le langage de programmation Python. Cela m'a aussi permis de mettre en pratique les aspects vus en cours comme la mise en place d'API, devoir s'en occuper sans directive et sans d'aide immédiate m'a permis de mieux intégrer ces notions et de les comprendre. Mais la principale chose que ce projet m'a appris, c'est comment gérer un projet dans son suivi et son organisation. Comment documenter un projet, organiser les tâches à faire et les attribuer à chaque membres de l'équipe selon leurs compétences et leurs capacités, c'est un domaine que j'ai vraiment aimé. 
Ce projet m'a aider à approfondir mes connaissances et ma compréhension des notions vues à l'IUT. Et avoir un véritable client et un projet concret qui pourrait, par le suite être utile était très motivant. Je pense que cela m'a donné une bonne vision sur la façon dont seront menés des projets en entreprise.

### Matthéo
Grâce à ce projet j'ai pu utiliser des connaissances acquis lors de mes deux années au sein de l'IUT et les additionner avec de nouvelles compétences apprise lors du PTS, comme l’utilisation de Flask. L’organisation de se projet ayant était très bien mise en place et respectée, je savais toujours ce que je devais faire et quelle tâche j’allais devoir faire par la suite, il n’y avait aucun moment de flottement. L’ambiance du groupe était agréable et se fut un plaisir de travailler sur ce projet.

### Théau
Le projet m'a appris tout d'abord de nouveau langage, notamment python ou js. Ce fut en effet dur au début car je devais apprendre en partant de 0, comprendre et savoir utiliser les fonctions.. J'ai alors pu, avec de la patience et de la persévérance, surmonter les problèmes rencontrés et en sortir encore et toujours plus fort. La méthodologie mise en place m'a permis d'être de plus en plus rigoureux et carré sur les autres projets en dehors du projet. Grâce à notre exceptionnel groupe, on a pu tous  se tirer vers le haut. Je suis vraiment très content d'avoir réaliser ce projet qui m'a tant aidé.

### Max
Durant ce projet, j'ai réalisé la création d'un professeur à travers l'envoi d'un mail automatique et une table nommée TOKEN. Ensuite j'ai réalisé la page des conditions générales d'utilisation (CGU). Au niveau de l'API, j'ai modifié les routes que l'on avait pour les adapter aux normes et j'ai par la même occasion pu créer des fonctions permettant de diminuer le nombre de routes et centraliser les requêtes par type (get, delete etc), afin de pouvoir gérer à travers la même route si il y a un filtre ou non. Pour ce qui est du reste, j'ai apporté des petites modifications un peu partout quand cela était nécessaire, j'ai aussi apporté mon aide pour tout ce qui est gestion de projet, documentation quand je n'avais aucune tâche à réaliser. Pour résumer, ce projet m'a beaucoup apporté, j'ai appris à utiliser python que je n'avait jamais utilisé auparavant, travailler sur un projet assez conséquent, d'une durée de plusieurs mois. Je suis réjoui du travail que nous avons pu effectuer et de l'envie que l'on a tous su démontrer pour ce projet, qui n'était pas notre choix au départ mais qui à su nous charmer.

### Louis
Lors de ce projet j'ai eu l'occasion de réaliser toute la base du site web, la création de l'algorithme de génération du calendrier, la création de la stack docker pour le projet, la séparation du projet en 3 entités puis la création des liens entre ces entités. J'ai de même réalisé une série de tests que ce soit des tests unitaires ou fonctionnels. J'ai aussi fait l'optimisation de la génération du calendrier et la moitié des améliorations ajoutés concernant celle ci. Pour ce qui est du frontend j'ai crée la possibilité de mettre un élève absent. Niveau documentation j'ai réalisé cette page et toutes la documentation swagger liée à l'API. 
Ce projet m'a énormément fait progresser que ce soit en gestion de projet, travail d'équipe ou encore développement. En effet avoir implémenté autant de fonctionnalités au sein de ce projet m'a permis de travailler autant sur du backend que du frontend et de plus avec de très nombreux langages différents.
Pour résumer j'ai à la fois adoré travailler sur un projet concret qui je suis sûr sera un jour utile et qui en plus m'a appris beaucoup personnellement.

## Rétrospective d'équipe  
Ceci est la troisième rétrospective, en effet nous en avons réalisé une à chaque fin d'Epic.
Lors de cette rétrospective nous avons réalisé beaucoup de modifications backend (environ 60% de notre travail), ajouter de la documentation (25%) et quelques fonctionnalités frontend (15%).
### Réalisations Backend
 - Mise en place d'une stack docker
 - Séparation du site en 3 entités distinctes (API / Base de Donnée / Site internet)
 - Mise en place de tests unitaire et fonctionnels
 - Amélioration et optimisation de la génération du calendrier
 - Ajout de l'envoi de mail

### Ajout de documentation
 - Ajout de la documentation nécessaire au rendu de projet
 - Documentation de l'API

### Réalisations Frontend
 - Ajout des horaires des début et fin pour les professeurs
 - Ajout des jours
 - Ajout de la possibilité de mettre un élève absent

### Continuité du projet
Si cette équipe et ce projet était amené à être poursuivis de nombreuses modifications seraient envisageables, en voici une liste non exhaustive: 
 - Migration totale vers VueJS ou ReactJS, pour un site plus dynamique et des appel api en background
 - Déploiement complet du site avec kubernetes
 - Ajout de la possibilité de faire fonctionner le site pour plusieurs lycée simultanément


# Bilan du projet

Par ce projet, nous avons pu élargir notre panel de connaissances. Cela nous as permis de découvrir et appréhender de nouvelles technologies: Python, Javascript, SQL, Vuejs, ExpressJS, FastAPI, création d'une stack docker et plein d'autres technologies.. Nous avons aussi pu découvrir la relation entre un groupe de projet et un client extérieur.

Pour finir, nous sortirons enrichis de bien des manières, et auront pu livrer une application répondant aux tâches demandées. Remplissant satisfaction de notre client et de nous mêmes.