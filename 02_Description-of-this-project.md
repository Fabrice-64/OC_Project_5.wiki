# Concept
This application is built around the User Experience, in order to make it as simple as possible.
As this is a project developed in the framework of an education program, do not expect functionalities or an interface at the state of the art. Look at it as a sandbox.
However, this Wiki tries and explains as clearly as possible the ins and outs of this application so that anybody can play with it.

# Requirements
This application is developed using Python 3.8 and mySQL
A requirements.txt file has been set up for further use of this Application.
Python external libraries used for this project are the following ones:
* requests
* mysql-connector
* SQLALchemy

# Internal libraries
* curses
* json
* datetime
* time
* webbrowser

# Development model
This application is based on a MVC model, depicted in the picture here below.

![Picture representing the implementation of MVC model in this App](https://github.com/Fabrice-64/OC_Project_5/blob/master/Documentation/Picture_MVC_Project_5.jpg)
To be noticed: the Controller is linked to the View and Model via composite classes.

Therefore: 

As get_better_diet.py is the **Controller**, the composite class named UserDialog is to be found in this module.

The component classes are:
* Interface: which belongs to interface_management.py, which plays the **View** role.

* ORMConnection: from the module connect_to_mysql.py and ConnectToOFF(), from connect_to_OFF, which both form the **Model**.