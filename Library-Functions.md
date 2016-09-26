__This file contains a number of functions used for the Lifesaver Web Service__

##Functions

1. [getClosestProfessionals()](#getclosestprofessionals)
1. [localDBConnect()](#localdbconnect)

***
##getClosestProfessionals()
```PHP
getClosestProfessionals(\Lifesaver\Library\pdo $dbh, float $lat, float $lon, integer $maxResults)
```
_Returns an assoc array of the closest professionals to the user_
###Parameters
* \Lifesaver\Library\pdo $dbh PDO connection to the local database
* float $lat Latitude of user
* float $lon Longitude of user
* integer $maxResults maximum number of results to return

***
##localDBConnect()
```PHP
localDBConnect($dbName, $username, $password)
```
_Creates a new PDO object to the local DB._
###Parameters
* string $dbName The database name to connect to.
* string $username MySQL Username	
* string $password MySQL Password

###Returns
PDO object on successful connection