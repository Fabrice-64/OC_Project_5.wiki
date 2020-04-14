# Overall description
The purpose of this page is to describe the user experience as a support to the development of this application.

# User's (short) journey through Get Better Diet
![BPMN Diagram for user's journey in the Application](https://github.com/Fabrice-64/OC_Project_5/blob/master/Documentation/Project_5_overall_design.jpeg)

# Interface

The interface based on the Curses library. Therefore, it use the Terminal !
On this terminal screen, the application displays two windows.

Usually, on the window on the left side, the User will input his requests.

The window on the right side is dedicated to the display of the query results and some functional messages.

To be noticed:
* The window should not be resized when using the program: it has not been designed for.
* When giving an input, neither special characters (like é, à, ë, etc), nor the numeric keypad are recognised.
* The mouse has not been implemented.

This is without any consequence on the normal use of the App, as: 
* MySQL queries are not case sensitive.
* The figures located in the upper bar of the keyboard work fine.
* The User does not need to go up and down, left and right: he is guided step by step all along the program.
* Back, Forward arrows do not work on this version. However, a short user's guide is available at the bottom of the left window, in order to help the User to properly correct one input or the other.

# Starting point
The starting point happens when the user launches the program through the module **get_better_diet.py**
Immediately, the Open Facts Food disclaimer is displayed. The user is requested to approve it.
* If he is OK with it, he can go further with the program
* If he is NOT OK with, the program quits.


To be noticed: in the current version, the T&C can only be scrolled down. I didn't get it through, yet how to scroll upwards :-/ 

# Creation of a local Database
At first use, once the user has approved the Terms and Conditions, he is oriented towards the creation of a local DB.

# Getting to the main menu
Once the User has accepted the Terms and Conditions, the main menu is displayed as a scroll-down list.
Currently, this main menu offers four options:
* Look for a food item,
* Retrieve a best product recorded some time ago,
* Download a dataset from a preselected category,
* Quit
Every time the user has ended iterating in one part of the program, he is redirected to this main menu.

# Peculiarities
* If the data belonging to a category seems obsolete, the User can download and then upload a new dataset. As the query is a REPLACE one, on the one hand he is sure that all his data are fresh and up to date. On the other hand, the records as "Best Product" are reset.
* In order to make sure that their is a sufficient amount of food item to search into, the number of food items available in each category is displayed.
* The Open Food Facts categories are organised in a sort of free text field. Therefore the field "categories" may contain up to 3, 4 different categories, sub-categories etc. For the sake of the simplicity, the get_better_diet database refers to only one category. 
If the User does not find an item in a category he may have a look in a close one.
* The list of categories proposed to the User represents the 15 most popular categories of Open Food Facts. In this short Application, every download of a category amounts to 1,000 rows max. 

**Note** that the data are cleaned, as far as possible before been downloaded. More details in the connect_to_mysql module.