This class handles the formatting of the response to the client request

1. [__construct()](#1)
1. [__tostring()](#2)

##Public Methods
***
##<a name='1'></a>__construct($resultSet)
```PHP
__construct($resultSet)
```
Constructor method
###Parameters:
* array $resultSet An associative array containing the response result set.

***
##<a name='2'></a>__tostring()
```PHP
__tostring()
```
Encodes the results as a json object for sending to the client.
###Returns
string - JSON encoded string ready to send.