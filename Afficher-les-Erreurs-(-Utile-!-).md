Pour afficher les erreurs en php 

Sur Mac et Linux: 

dans bin/php (version de php ) /conf/php.ini

Sur Windows : 

Afficher les informations avec <?php phpinfo(); ?> pour trouver l'adresse du fichier php.ini 
OU cliquer sur le logo dans la barre de windows et cliquer sur php.init pour ouvrir le fichier

Trouver ces lignes et changer ces paramètres
`
display_errors = on 
error_reporting(E_ALL);
`
Redémarrer le serveur (Mamp, Xamp, Wamp, Apache... )

