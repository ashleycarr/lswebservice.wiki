This class handles sending and receiving of API requests and responses.

1. [getClientRequest()](#1)
1. [sendClientResponse()](#2)
1. [setExpectedHeaders()](#3)
1. [sendHeaders()](#4)
1. [sendJSONContentTypeHeader()](#5)

##Public Methods
***
##<a name="1"></a>getClientRequest()
```PHP
getClientRequest()
```
_Receives the client post request and returns an apiRequest object._

***
##<a name="2"></a>sendClientResponse()
```PHP
sendClientResponse(\Lifesaver\APIHandlers\Response $response) 
```
_Sends the client a result set response._
###Parameters
* \Lifesaver\APIHandlers\Response $response the result set response object to send

***
##<a name="3"></a>setExpectedHeaders()
```PHP
setExpectedHeaders(array $headerVals) 
```
_Sets the headers to check for when receiving a request_
###Parameters
* array $headerVals Assoc array of required headers

***
##<a name="4"></a>sendHeaders()
```PHP
sendHeaders($codeNum)
```
_Sends the client the appropriate headers_
###Parameters
* $codeNum the HTTP response code number to send

***
##<a name="5"></a>sendJSONContentTypeHeader()
```PHP
sendJSONContentTypeHeader()
```
_Sends the client a content-type: application/json header_