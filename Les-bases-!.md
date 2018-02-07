En haut de page : <?php

# Les variables

$nomDeVariable = 4;

$nomDeVariable = "Bonjour";

$nomDeVariable = true;


# Les Tableaux

$tableau = []; 
ou 
$tableau = array();

$tableau = [2, 3, "hello"];
ou 
$tableau = array(2, 3, "hello");
ou
$tableau = array(0=>2, 1=>3, 2=>"hello");


array_push($tableau, "hello again");

 ` [2, 3, "hello", "hello again"] `

count($tableau);

 ` 4 `

$tableau[1];

 ` "3" `

# Les conditions

* if

$result = "La France à gagné !";
 
if ($result === "La France à gagné !") {

echo "Hourra !";

} 

else if ( $result === "Match ex aequo !") {

echo "Zut !";

}

else {

echo "Oh noon...";

}


# Les boucles for

* for 

for ($i=0; $i<5; $i++) {

  echo "compteur : ". $i;

}

 ` compteur : 0 `

 ` compteur : 1 `

 ` compteur : 2 `

 ` compteur : 3 `

 ` compteur : 4 `

* while

$compteur;

while ($compteur < 5) {

      echo "compteur : ". $compteur;
      $compteur++;
}

 ` compteur : 0 `

 ` compteur : 1 `

 ` compteur : 2 `

 ` compteur : 3 `

 ` compteur : 4 `

* foreach()

$couleurs = array("rouge", "vert", "bleu", "jaune");

foreach ($couleurs as $valeur) {
  echo "$valeur";
}

 ` rouge `
 ` vert `
 ` bleu `
 ` jaune `

$couleursDesFormes = array("cercle"=>"rouge", "rond"=>"vert", "triangle"=>"bleu"); 
ou $couleursDesFormes = ["cercle"=>"rouge", "rond"=>"vert", "triangle"=>"bleu"];

foreach ($couleursDesFormes as $clef => $valeur) {
    echo "Clé : ".$clef."; Valeur : ".$valeur." ";
}

 `Clé : cercle; Valeur : rouge  `
 `Clé : rond; Valeur : vert  `
 `Clé : triangle; Valeur : bleu  `


# Les functions

* function $sayHello($name) {

   return "Hello ".$name." !";

}

$sayHello("Sam");

 ` "Hello Sam !" `
