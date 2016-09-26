#Class: User
This class handles user logins.
##Public Methods:
***
##__construct()
```PHP
__construct($userName) 
```
Class constructor.
###Parameters
* string $userName The username of this logged in user.

***
##authenticate()
```PHP
authenticate(string $password)
```
authenticates a user by verifying their credentials in the database.
###Parameters
* string $password the user's password

###Returns
* Boolean - true if verified

***
##updatePassword()
```PHP
updatePassword(string  $oldPassword, string  $newPassword)
```
updates a users password in the database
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
set's the user as logged in.
***
##setLastActivity()
```PHP
setLastActivity()
```
Updates the user's last activity timestamp for timeouts.
***
##isLoggedIn()
```PHP
isLoggedIn()
```
This method checks to see if the user is logged in and has not timed out.
###Returns
* boolean — true if the user is logged in

***
##getUsername()
```PHP
getUsername()
```
###Returns
* string — the username of this user.