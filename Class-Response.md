__This class handles the formatting of the response to the client request__

##Public Methods

1. [__construct()](#__construct)
1. [__tostring()](#__tostring)

***
##__construct()
```PHP
__construct($resultSet)
```
_Constructor method_
###Parameters:
| Type   | Name       | Description                                           |
|--------|------------|-------------------------------------------------------|
| array  | $resultSet | An associative array containing the query result set. |

***
##__tostring()
```PHP
__tostring()
```
_Encodes the results as a json object for sending to the client._
###Returns
* string - JSON encoded string ready to send.