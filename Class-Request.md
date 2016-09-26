This class handles and verifies JSON formatted requests from the client.

1. [__Construct()](#1)
1. [getRequestParameters()](#2)

##Public Methods
***
##<a name="1"></a>__Construct()
```PHP
__construct(string $code)
```
_Constructor Method_
###Parameters
* string $code the received JSON code string from client

***
##<a name="2"></a>getRequestParameters()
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