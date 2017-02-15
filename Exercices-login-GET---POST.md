# get et post

Pour récupérer des données dans l'url on utilise GET : 

ex : www.nomdedomaine.com?username=sam&password=test

$_GET['username'] &#x2192; "sam"
$_GET['password'] &#x2192; "test"

Pour transférer des données entre fichiers on utilise en général POST

$_POST[nomdevariable]

## Exercices

### 1 - créer une page connexion.php et lui passer un "username" et un "password" dans l'url. Récupérer les valeurs et vérifier qu'elles correspondent aux vrais valeurs ( définies dans le code ) 

### 2 - Aller voir dans la base de donnée si ces valeurs existent ( SELECT ) 

### 3 - Utiliser le formulaire dans la partie code du github et récupérer les valeurs cette fois-ci envoyé en post vers connexion.php. Cette page retourne true si c'est bon ou false si les logins ne correspondent pas. 

