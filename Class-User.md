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
__Class constructor.__
###Parameters
* string $userName The username of this logged in user.

***
##<a name="2"></a>authenticate()
```PHP
authenticate(string $password)
```
__Authenticates a user by verifying their credentials in the database.__
###Parameters
* string $password the user's password

###Returns
* Boolean - true if verified

***
##<a name="3"></a>updatePassword()
```PHP
updatePassword(string  $oldPassword, string  $newPassword)
```
__Updates a users password in the database__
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
__Set's the user as logged in.__
***
##<a name="5"></a>setLastActivity()
```PHP
setLastActivity()
```
__Updates the user's last activity timestamp for timeouts.__
***
##<a name="6"></a>isLoggedIn()
```PHP
isLoggedIn()
```
__Checks to see if the user is logged in and has not timed out.__
###Returns
* boolean — true if the user is logged in

***
##<a name="7"></a>getUsername()
```PHP
getUsername()
```
__Returns the username of this logged in user__
###Returns
* string — the username of this user.