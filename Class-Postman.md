__This class handles sending and receiving of API requests and responses.__

##Public Methods

1. [getClientRequest()](#getclientrequest)
1. [sendClientResponse()](#sendclientresponse)
1. [setExpectedHeaders()](#setexpectedheaders)
1. [sendHeaders()](#sendheaders)
1. [sendJSONContentTypeHeader()](#sendjsoncontenttypeheader)

***
##getClientRequest()
```PHP
getClientRequest()
```
_Receives the client post request and returns an apiRequest object._

***
##sendClientResponse()
```PHP
sendClientResponse(\Lifesaver\APIHandlers\Response $response) 
```
_Sends the client a result set response._
###Parameters
| Type                            | Name      | Description                            |
|---------------------------------|-----------|----------------------------------------|
| \Lifesaver\APIHandlers\Response | $response | The result set response object to send |

***
##setExpectedHeaders()
```PHP
setExpectedHeaders(array $headerVals) 
```
_Sets the headers to check for when receiving a request_
###Parameters
| Type  | Name        | Description                     | e.g.                                        |
|-------|-------------|---------------------------------|---------------------------------------------|
| array | $headerVals | Assoc array of required headers | array('content-type' => 'application/json') |

***
##sendHeaders()
```PHP
sendHeaders($codeNum)
```
_Sends the client the appropriate headers_
###Parameters
| Type | Name     | Description                            | e.g.     |
|------|----------|----------------------------------------|----------|
| int  | $codeNum | The HTTP response code number to send. | 400, 200 |
***
##sendJSONContentTypeHeader()
```PHP
sendJSONContentTypeHeader()
```
_Sends the client a content-type: application/json header_