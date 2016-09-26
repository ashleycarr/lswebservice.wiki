#Class: Postman
This class handles sending and receiving of API requests and responses.
##Public Methods
***
###getClientRequest()
```PHP
getClientRequest()
```
Receives the client post request and returns an apiRequest object.

***
###sendClientResponse()
```PHP
sendClientResponse(\Lifesaver\APIHandlers\Response $response) 
```
Sends the client a result set response.
###Parameters
* \Lifesaver\APIHandlers\Response $response the result set response object to send

***
###setExpectedHeaders()
```PHP
setExpectedHeaders(array $headerVals) 
```
###Parameters
* array $headerVals Assoc array of required headers

***
###sendHeaders()
```PHP
sendHeaders($codeNum)
```
Sends the client the appropriate headers
###Parameters
* $codeNum the HTTP response code number to send

***
###sendJSONContentTypeHeader()
```PHP
sendJSONContentTypeHeader()
```
Sends the client a content-type: application/json header