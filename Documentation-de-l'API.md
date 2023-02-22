## ```1. Présentation de l'API```
Sur cette page vous retrouverez les informations vous permettant de comprendre l'API.

Tout d'abord l'API se retrouve sur le port : 443.

Elle contient 5 routes permettant de faire des requêtes sur toutes les Tables du site.

## ```2. Définition des Routes```
### POST
![fetch2](uploads/cedd30fea1bf7fd21ad4c790a29f3e25/fetch2.PNG)
> Cette route permet de retrouver le contenu d'une table, on peut soit récupérer toutes les rows de la table ou alors y ajouter des filtres pour retrouver seulement les rows recherchées. 
### INSERT
![insert](uploads/b0d4781745b4ec1cad5b256524651a46/insert.PNG)
> Cette route permet d'insérer une rows dans la table sélectionnée
### DELETE
![delete](uploads/c13158387410e938befea421b686d39f/delete.PNG)
> Cette route permet soit de supprimer toutes les rows de la table soit seulement celles qu'on veut en modifiant la requête en y ajoutant des filtres
### PATCH
![update](uploads/f8af5d917a39599253c008bfdddb2fb9/update.PNG)
> Cette route permet de modifier les rows d'une table. Elle nécessite des filtres.

## ```3. Exemples d'utilisation et de format pour chaque route```
### POST ET DELETE route : api/{table}
> Disclaimer : ces 2 requêtes peuvent prendre ou ne pas prendre de filtres, vous verrez ci-dessous que les filtres sont enregistrés dans la balise "content". Il faut savoir que cette balise, si elle est vide, la requête sera prise comme sans filtre. Vous pouvez donc laisser la balise dans tous les cas.

#### 2 façon de faire une requête sans filtre :
- 1:
```json
{
    "username": "admin",
    "password": "motdepasse"
} 
```
- 2:
```json
{
    "username": "admin",
    "password": "motdepasse",
    "content": {
    }
} 
```
##### Requête avec un filtre:
Pour la table salle par exemple:
```json
{
    "username": "admin",
    "password": "motdepasse",
    "content": {
           "numero": "D207"
    }
} 
```
> Cette requête correspond à trouver toutes les salles qui ont le numéro "D207" (POST), ou alors supprimer toutes les salles qui ont pour numéro "D207" (DELETE).

### La requête INSERT route : /api/{table}
> Ces requêtes demandent évidemment du "content", pour chaque attribut de la row que vous souhaitez ajouter. 
#### Modèle d'insertion d'une Salle :
```json
{
    "username": "admin",
    "password": "motdepasse",
    "content": {
           "id_salle": "null",
           "numero": "D207"
    }
}
```
On peut mettre l'id_salle ou tout autre attibut commençant par id en null, pour qu'il soit automatiquement créé avec un id unique.

### La requête PATCH route : /api/{table}
```json
{
  "username": "admin",
  "password": "motdepasse",
  "content": {
    "filter": {
      "id_salle": "1"
    },
    "data": {
      "numero": "D002"
    }
  }
}
```
> Ici le filter est la "balise" json où l'on va filtrer les rows de la table pour modifier seulement celles qui nous intéressent.
> Ensuite dans le "balise" data on va pouvoir spécifier les données que l'on souhaite remplacer.
> Ici par exemple on cherche la salle portant l' id "1" pour changer son nom en "D002", on est sûr qu'il modifie qu'une seule table car les ids sont unique à une seule row sur la table SALLE. 

