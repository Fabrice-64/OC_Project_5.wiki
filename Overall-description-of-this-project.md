# Overall design
![Overall design of the program](https://github.com/Fabrice-64/OC_Project_5/blob/master/Overall_Design.png)

# Core functionalities
Two Roles are differentiated: 
* the normal User, who is interested in consulting the database for his own interest;
* the Administrator, who sets up the database and makes it ready for the User.

Therefore, the functionalities to each and everyone may get access to are basically different. They are listed here below :
## Administrator
* Create a new database
* Select categories of food to be downloaded from Open Food Facts
* Partly or totally empty the database

## User
The core functionalities can be described as follows:
* Fetch a part of Open Food Facts DB available offline;
1. The user may choose some categories of products from a list
2. The excerpt of the database is downloaded and transferred to a mySQL database, where it is sorted out
* Compare food items through the criteria stored in the DB
3. Get access to a console where he can ask for an item to compare some criterion with equivalent items.
4. The user can subsequently compare another item or quit.

# Requirements
This application is developed using Python 3.8 and mySQL
A requirements.txt file has been set up for further use of this Application.
Python libraries used for this project are the following ones:
* requests
* mysql.connector
* json

