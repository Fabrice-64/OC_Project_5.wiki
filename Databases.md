# MySQL
## Database model
The database is a mySQL database.

The schema is available here:

[Link to Get a Better Diet DB Schema](https://github.com/Fabrice-64/OC_Project_5/blob/master/Project_5_Deliverables/Project_5_schema.sql)

The physical data model is available here:

[Link to Physical Data Model](https://github.com/Fabrice-64/OC_Project_5/blob/master/Project_5_Deliverables/Project_5_Physical_Data_Model.pdf)

* Remark 1: the current DB parameters don't include a password!
* Remark 2: to input your own connection parameters, just refer to the module config.py where you will find at the top the constant : DB_CONNECTION_PARAMETERS.
## Queries
The queries are all available in the module: config_queries.py

# Open Food Facts
## API Model
The API to get the data from Open Food Facts uses the **Requests** library.

All the parameters are contained in the module config_open_food_facts.py and can be easily modified.

## Cleaning the data
As Open Food Facts is based on crowd sourcing, the data need to be cleaned to remove the various quotation marks which may cause trouble either at uploading into the local DB or at displaying the results of a query.

In the module connect_to_OFF.py, you will find a short method, aiming at cleaning the data.

However, as the sources of bad typing are numerous, not every situation is taken into account. Therefore, this method, named check_special_characters() can be improved.
