## Identifiants de connexion
`
$servername = "localhost";
$username = "root";
$password = "password";
$dbname = "php_dc"; // créer la base avant dans phpmyadmin
`

## Connexion à la base
`
$conn = new mysqli($servername, $username, $password, $dbname);
// Check connection
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
} 
`
## Requête pour créer un table
`
$sql = "CREATE TABLE users (
id INT(6) AUTO_INCREMENT PRIMARY KEY,
username VARCHAR(30) NOT NULL,
password VARCHAR(50) NOT NULL
)";
`

## Exécuter la requête

`
if ($conn->query($sql) === TRUE) {
    echo "Table created successfully";
} else {
    echo "Error creating table: " . $conn->error;
}
`

## Fermer la connexion 

`
$conn->close();
`

# Code pour créer une base 

`
$servername = "localhost";
$username = "root";
$password = "password";
$dbname = "php_dc"; // créer la base avant dans phpmyadmin
`

`
$conn = new mysqli($servername, $username, $password, $dbname);
// Check connection
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
} 
`
`
$sql = "CREATE TABLE users (
id INT(6) AUTO_INCREMENT PRIMARY KEY,
username VARCHAR(30) NOT NULL,
password VARCHAR(50) NOT NULL
)";
`
`
if ($conn->query($sql) === TRUE) {
    echo "Table created successfully";
} else {
    echo "Error creating table: " . $conn->error;
}
`

`
$conn->close();
`

Modifier la variable $sql pour effectuer d'autres requêtes ! 

## Requêtes les plus utilisés 
`
$sql = "SELECT * FROM users";
`
// users étant le nom de la table et * va chercher toutes les colonnes

### Insérer des valeurs 

$sql = "INSERT INTO users (surname, password)
VALUES ('Samuel', 'freeman')";

if ($conn->query($sql) === TRUE) {
    echo "New record created successfully";
} else {
    echo "Error: " . $sql . "<br>" . $conn->error;
}


### Trouver une valeurs dans une colonne

$sql = "SELECT * FROM users WHERE username = sam"

// retourne les lignes où le username vaut sam

$sql = "SELECT username, password FROM users"

// va chercher uniquement les colonnes username et password dans la base

## Ex pour récupérer les valeurs en utilisant fetch_assoc : 

$result = $conn->query($sql);

if ($result->num_rows > 0) {
    // output data of each row
    while($row = $result->fetch_assoc()) {
        echo "id: " . $row["id"]. " - Name: " . $row["username"]. " " . $row["password"]. "<br>";
    }
} else {
    echo "0 results";
}

### Avec une variable 

$nom = "Samuel";

$sql = "SELECT * FROM users WHERE username = ".$nom." ";