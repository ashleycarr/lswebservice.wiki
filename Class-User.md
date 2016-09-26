__This class handles user logins.__

##Public Methods:

1. [__construct()](#__construct)
1. [authenticate()](#authenticate)
1. [updatePassword()](#updatepassword)
1. [setLoggedIn()](#setloggedin)
1. [setLastActivity()](#setlastactivity)
1. [isLoggedIn()](#isloggedin)
1. [getUsername()](#getusername)

***
##__construct()
```PHP
__construct($userName) 
```
_Class constructor._
###Parameters
* string $userName The username of this logged in user.

***
##authenticate()
```PHP
authenticate(string $password)
```
_Authenticates a user by verifying their credentials in the database._
###Parameters
* string $password the user's password

###Returns
* Boolean - true if verified

***
##updatePassword()
```PHP
updatePassword(string  $oldPassword, string  $newPassword)
```
_Updates a users password in the database_
###Parameters
* string $oldPassword the user's old password
* string $newPassword the user's new password to update

###Returns
* boolean — true if the password was successfully updated

***
##setLoggedIn()
```PHP
setLoggedIn()
```
_Set's the user as logged in._
***
##setLastActivity()
```PHP
setLastActivity()
```
_Updates the user's last activity timestamp for timeouts._
***
##isLoggedIn()
```PHP
isLoggedIn()
```
_Checks to see if the user is logged in and has not timed out._
###Returns
* boolean — true if the user is logged in

***
##getUsername()
```PHP
getUsername()
```
_Returns the username of this logged in user_
###Returns
* string — the username of this user.