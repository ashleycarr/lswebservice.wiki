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
| Type   | Name      | Description                    | e.g.    |
|--------|-----------|--------------------------------|---------|
| string | $userName | The username for this session. | 'admin' |

***
##authenticate()
```PHP
authenticate(string $password)
```
_Authenticates a user by verifying their credentials in the database._
###Parameters
| Type   | Name      | Description                    | e.g.         |
|--------|-----------|--------------------------------|--------------|
| string | $password | The user's password to verify. | 'Myp4ssword' |

###Returns
* Boolean - true if verified

***
##updatePassword()
```PHP
updatePassword(string  $oldPassword, string  $newPassword)
```
_Updates a users password in the database_
###Parameters
| Type   | Name         | Description              | e.g.            |
|--------|--------------|--------------------------|-----------------|
| string | $oldPassword | The user's old password. | 'My0ldP4SsWord' |
| string | $newPassword | The user's new password. | 'N3wP4sSw0rD!'  |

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