This class handles the formatting of the response to the client request

1. [__construct()](#__construct)
1. [__tostring()](#__tostring)

##Public Methods
***
##__construct($resultSet)
```PHP
__construct($resultSet)
```
_Constructor method_
###Parameters:
* array $resultSet An associative array containing the response result set.

***
##__tostring()
```PHP
__tostring()
```
_Encodes the results as a json object for sending to the client._
###Returns
* string - JSON encoded string ready to send.