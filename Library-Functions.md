This file contains a number of functions used for the Lifesaver Web Service

1. [getClosestProfessionals()](#1)
2. [localDBConnect()](#2)

***
##<a name="1"></a>getClosestProfessionals()
```PHP
getClosestProfessionals(\Lifesaver\Library\pdo $dbh, float $lat, float $lon, integer $maxResults)
```
returns an assoc array of the closest professionals to the user
###Parameters
* \Lifesaver\Library\pdo $dbh PDO connection to the local database
* float $lat Latitude of user
* float $lon Longitude of user
* integer $maxResults maximum number of results to return

***
##<a name="2"></a>localDBConnect()
```PHP
localDBConnect($dbName, $username, $password)
```
creates a new PDO object to the local DB
###Parameters
* string $dbName The database name to connect to.
* string $username MySQL Username	
* string $password MySQL Password

###Returns
PDO object on successful connection