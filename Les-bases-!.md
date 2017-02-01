# Les variables

$nomDeVariable = 4;

$nomDeVariable = "Bonjour";

$nomDeVariable = true;


# Les Tableaux

$tableau = [ ]; 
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


# Les functions

* function $sayHello(name) {

   echo "Hello " + name + " !";

}

$sayHello("Sam");

 ` "Hello Sam !" `

* function $sayByeBye(name) {

   echo "Bye Bye " + name + " !";

}
`

# Les boucles for

* for 

for ($i=0; $i<10; $i++) {

  echo "compteur : " + compteur;

}

 ` compteur : 0 `

 ` compteur : 1 `

 ` compteur : 2 `

 ` compteur : 3 `

 ` compteur : 4 `

* while

$compteur;

while ($compteur < 5) {

echo "compteur : " + compteur;

}

 ` compteur : 0 `

 ` compteur : 1 `

 ` compteur : 2 `

 ` compteur : 3 `

 ` compteur : 4 `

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