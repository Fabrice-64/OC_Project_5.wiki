# MySQL
## Database model
The database is a mySQL database.

The schema is available here is directly implemented when launching the program for the very first time. It uses SQLAlchemy to perform this task.

The physical data model is available here:

[Link to Physical Data Model](https://github.com/Fabrice-64/OC_Project_5/blob/master/Project_5_Deliverables/Project_5_Physical_Data_Model.pdf)

* Remark 1: the current DB parameters don't include a password!
* Remark 2: to input your own connection parameters at the first use, just start the App: the User will be guided step by step.
## Queries
The queries are all introduced through the class ORMConnection. They do not use a SQL Syntax, as they are written down to communicate with the ORM

# Open Food Facts
## API Model
The API to get the data from Open Food Facts uses the **Requests** library.

All the parameters are contained in the module config_open_food_facts.py and can be easily modified.

## Cleaning the data
As Open Food Facts is based on crowd sourcing, the data need to be cleaned to remove the various quotation marks which may cause trouble either at uploading into the local DB or at displaying the results of a query.

In the module connect_to_OFF.py, you will find a short method, aiming at cleaning the data.

However, as the sources of bad typing are numerous, not every situation is taken into account. Therefore, this method, named check_special_characters can be improved.
