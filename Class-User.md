This class handles user logins.

1. [__construct()](#1)
1. [authenticate()](#2)
1. [updatePassword()](#3)
1. [setLoggedIn()](#4)
1. [setLastActivity()](#5)
1. [isLoggedIn()](#6)
1. [getUsername()](#7)

##Public Methods:
***
##<a name="1"></a>__construct()
```PHP
__construct($userName) 
```
_Class constructor._
###Parameters
* string $userName The username of this logged in user.

***
##<a name="2"></a>authenticate()
```PHP
authenticate(string $password)
```
_authenticates a user by verifying their credentials in the database._
###Parameters
* string $password the user's password

###Returns
* Boolean - true if verified

***
##<a name="3"></a>updatePassword()
```PHP
updatePassword(string  $oldPassword, string  $newPassword)
```
_updates a users password in the database_
###Parameters
* string $oldPassword the user's old password
* string $newPassword the user's new password to update

###Returns
* boolean — true if the password was successfully updated

***
##<a name="4"></a>setLoggedIn()
```PHP
setLoggedIn()
```
_set's the user as logged in._
***
##<a name="5"></a>setLastActivity()
```PHP
setLastActivity()
```
_Updates the user's last activity timestamp for timeouts._
***
##<a name="6"></a>isLoggedIn()
```PHP
isLoggedIn()
```
This method checks to see if the user is logged in and has not timed out.
###Returns
* boolean — true if the user is logged in

***
##<a name="7"></a>getUsername()
```PHP
getUsername()
```
_Returns the username of this logged in user_
###Returns
* string — the username of this user.