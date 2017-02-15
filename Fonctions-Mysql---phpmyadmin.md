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
$sql = "CREATE TABLE users (
id INT(6) AUTO_INCREMENT PRIMARY KEY,
firstname VARCHAR(30) NOT NULL,
lastname VARCHAR(30) NOT NULL,
email VARCHAR(50) NOT NULL
)";
`

## Exécuter la requête

`
if ($conn->query($sql) === TRUE) {
    echo "Table MyGuests created successfully";
} else {
    echo "Error creating table: " . $conn->error;
}
`

## Fermer la connexion 

`
$conn->close();
`

## Requêtes les plus utilisés 
`
$sql = "SELECT * FROM users";
`