##Access
After successful installation, accessing the back end of the service to input professionals is a matter of navigating to the administration page in any web browser.  The URL for the website will be of the form:

`www.mysite.com/public_dir_with_installed_files/admin`

Navigating to this page will present you with a login page where you will need to enter your credentials set up during installation.

![Login Page](https://github.com/ashleycarr/lswebservice/blob/master/admin/images/login.png)

##Adding professionals
Simply clicking on the "Add Professional" link on the navigation panel will present a window where you will be able to add a professional.  In this window you will enter the professional's name, address, email and phone number.  This will be used to generate a latitude and longitude automatically for the address using google's geocoding API.

##Searching for an existing professional
Click on the "Search Professionals" link on the navigation panel.  This will present you a window where you can enter the name of the professional you would like to select.  After clicking search, a list of professionals that match the search string will be presented.

##Deleting professionals
After each entry in the main professional list in the center of the screen is the trash can icon:

![Delete Icon](https://github.com/ashleycarr/lswebservice/blob/master/admin/images/trash.png)

Clicking on this icon following the the professional you wish to delete will immediately remove it from the database.

##Updating professionals
After each entry in the main professional list in the center of the screen is the edit icon:

![Edit Icon](https://github.com/ashleycarr/lswebservice/blob/master/admin/images/edit.png)

Clicking on this icon following the the professional you wish to update will bring up an update window which allows you to modify any detail about the selected professional.