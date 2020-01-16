# Overall design
![Overall Design of the program (to be improved)](https://github.com/Fabrice-64/OC_Project_5/blob/master/Documentation/Overall_Design.png)
# Core functionalities
Two Roles are differentiated: 
* the normal User, who is interested in consulting the database for his own interest
* the Administrator, who sets up the database and makes it ready for the User

Therefore, the functionalities to each and everyone may get access to are basically different. They are listed here below :
## Administrator
* Create a new database
* Select categories of food to be downloaded from Open Food Facts
* Upload the items in the DB
* Partly or totally empty the database

## User
The core functionalities can be described as follows:
* Out of the downloaded part of Open Food Facts DB, get a list of items corresponding with the selected criteria
* Record the result in a separate file
* Add an item in the database if not already recorded

### User's guide

1. The user may choose one  category of products from a list and the name of the product
2. Once his selection is validated, the database returns a list of products sorted out in accordance with the nutrition grade
3. If the product name is not found in the database, the user is proposed to select another name
4. Then the user may record this results if he wants to.
5. The user has the choice either to quit or to make a second search

# Requirements
This application is developed using Python 3.8 and mySQL
A requirements.txt file has been set up for further use of this Application.
Python libraries used for this project are the following ones:
* requests
* mysql.connector
* json

