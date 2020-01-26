# Overall description
The purpose of this page is to describe the user experience as a support to the development of this application.

# Starting point
The starting point happens when the user launches the program through the module **get_better_diet.py**
Immediately, the Open Facts Food disclaimer is displayed. The user is requested to approve it.
* If he is OK with it, he can go further with the program
* If he is NOT OK with, the program quits.

# Selecting the way one wants to use the program
The user interface is then driven by the module **initiate_account.py**
1. The user is requested to state whether he already owns an account
* If it is OK, the program asks him to login  either as an administrator or as customer, so that it can be checked that this account already exists in order to activate it.
Rmk: the login functionality is a basic one and does not include any authentication process
* If it is NOT OK, the programs proposes to create a new account

# Login as an administrator
The login as an administrator gives access to the following functionalities:
* Select categories of food and download them Open Food Facts
* Upload the items in the DB
* Partly or totally empty the database

# Login as a customer
The customer has access to the following functionalities:
* Out the criteria category, product name and nutrition grade, he gets a list of comparable products with a better nutrition grade.
* He may record the result in a separate file
* He may retrieve his search later on.
* Add or append an item or some details in the database if they are not already recorded.
* The customer is always given the choice either to do a second search or to quit.

