__This class handles and verifies JSON formatted requests from the client.__

##Public Methods

1. [__Construct()](#__construct)
1. [getRequestParameters()](#getrequestparameters)

***
##__Construct()
```PHP
__construct(string $code)
```
_Constructor Method_
###Parameters
* string $code the received JSON code string from client

***
##getRequestParameters()
```PHP
getRequestParameters()
```
_Returns the coordinates of the client and requested number of results in an associative array._
###Parameters
* string $code the received JSON code string from client

###Returns
An assoc array with the following keys:
* 'lat' - Latitude of client
* 'lon' - Longitude of client
* 'numResults' - Number of results requested