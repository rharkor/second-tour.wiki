# 1. Présentation de Flask

***Flask*** est un micro framework open-source de développement web en ***Python***. Il est classé comme microframework car il est très léger. Flask a pour objectif de garder un ***noyau simple*** mais extensible. Il n'intègre pas de système d'authentification, pas de couche d'abstraction de base de données, ni d'outil de validation de formulaires. Cependant, de ***nombreuses extensions*** permettent d'ajouter facilement des fonctionnalités.

# 2. Débuter un projet avec le framework Flask

## ```1. INSTALLATION DU FRAMEWORK FLASK```

- Tout d'abord, il faut créer un dossier ou se trouvera l'ensemble du projet.
- Ouvrez un terminal et placez vous dans ce dossier et tapez les commandes suivantes : 

```shell
pip install flask    
```

<br>

## ```2. CREATION DE LA PREMIERE PAGE DU PROJET```

- Ouvrir un éditeur de code (nous avons personnellement utilisé VisualStudioCode)
- Créer un fichier en python (.py) 

exemple_main.py
```python
from flask import Flask          ## Ajouter Flask à notre projet

app = Flask(__name__)            ## Créer une application Flask

if __name__** "__main__" :       ## Permet d'exécuter notre application 
    app.run()
```

<br>

## ```3. DEFINITION DES DIFFERENTES ROUTES```

- Nous devons maintenant créer les premières pages de notre site web
- Pour le moment nous restons dans le fichier exemple_main.py

exemple_main.py
```python
from flask import Flask          

app = Flask(__name__)    

@app.route("/")          ## Définition de la route à laquelle notre page sera disponible
def home():              ## Définition du contenu trouvable sur notre page
     return "Bonjour! vous êtes sur la page d'accueil <h1> Bienvenue </h1>"

if __name__** "__main__" :       
    app.run()
```

<br>

## ```4. EXECUTER LE PROJET```

- Une fois notre première route créée, comment voir le résultat sur le site internet ?
     - Ouvrir un terminal 
     - Se placer dans le dossier du projet et taper la commande suivante :

```shell
python "exemple_main.py"
```
- Vous devriez obtenir un message semblable
```shell
 * Serving Flask app 'exemple_main.py' (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://10.13.87.234:5000/ (Press CTRL+C to quit)
```
- En rentrant l'adresse donnée dans un moteur de recherche, vous obtiendrez un accès à votre site internet

<br>

## ```5. HTML ET TEMPLATE```

- l'utilisation de HTML, CSS et de Bootstrap sont les mêmes que pour les autres Framework
- Il vous suffit juste d'ajouter ceci :
 
exemple_main.py
```python
from flask import Flask
from flask import render_template                  ## Permet d'utiliser la fonction "render_template"         

app = Flask(__name__)    

@app.route("/")          
     return render_template("index.html")          ## Permet de lier la page à son fichier html

if __name__** "__main__" :       
    app.run()
```
