# readArTag_byCar
The readArTag_byCar Lambda Function handles read requests for AR features and Tags by car. It is called to handle HTTP GET requests sent to API Gateway _/car/ar-tag_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - external library imported through a Lambda Layer.

## Static Variables
These are the static variables contained inside readArTag_byCar.

_There are currently no static variables._

## Functions & Classes
readArTag_byCar contains various functions for responding to API calls.

* _lambda_handler_ - Handler function for all Lambda events. Returns all of the AR features and Tags by car in the database as JSON text.
  * Uses the _commonCode_ Layer
  * `lambda_handler(event, context)`
* _get_ar_by_car_ - Retrieves all AR features for a specific car from the database. Returns the AR features as JSON.
  * Takes a database connection as a parameter - _conn_
  * Selects AR features based on a specified parameter - _carId_
  * `get_ar_by_car(conn, carId)`
* _get_tag_by_car_ - Retrieves all Tags for a specific car from the database. Returns the Tags as JSON.
  * Takes a database connection as a parameter - _conn_
  * Selects Tags based on a specified parameter - _carId_
  * `get_tag_by_car(conn, carId)`