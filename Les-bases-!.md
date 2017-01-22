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


tableau.push("hello again");

 ` [2, 3, "hello", "hello again"] `

var tableau = tableau.join("");

 ` "23hellohello again" `

var tableau = tableau.split("");

 ` ["2", "3", "h", "e", "l", "l", "o", "h", "e", "l", "l", "o", " ", "a", "g", "a", "i", "n"] `

tableau.length;

 ` 18 `

tableau[1];

 ` "3" `


# Functions

* function sayHello(name) {

   console.log("Hello " + name + " !");

}

sayHello("Sam");

 ` "Hello Sam !" `

* var function = sayByeBye(name) {

   console.log("Bye Bye " + name + " !");

}

sayByeBye("Antoine");

 ` "Bye Bye Antoine !" `

# Loops

* for 

for (var i=0; i<10; i++) {

  console.log("compteur : " + compteur);

}

 ` compteur : 0 `

 ` compteur : 1 `

 ` compteur : 2 `

 ` compteur : 3 `

 ` compteur : 4 `

* while

var compteur;

while (compteur < 5) {

console.log("compteur : " + compteur);

}

 ` compteur : 0 `

 ` compteur : 1 `

 ` compteur : 2 `

 ` compteur : 3 `

 ` compteur : 4 `

# Conditions

* if

var result = "La France à gagné !";
 
if (result === "La France à gagné !") {

console.log("Hourra !");

} 

else if ( result === "Match ex aequo !") {

console.log("Zut !")

}

else {

console.log("Oh noon...");

}