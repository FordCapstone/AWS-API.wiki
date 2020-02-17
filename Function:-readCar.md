# readCar
The readCar Lambda Function handles read requests for information about cars. It is called to handle HTTP GET requests sent to API Gateway _/car_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - external library imported through a Lambda Layer.

## Static Variables
These are the static variables contained inside readCar.

_There are currently no static variables._

## Functions & Classes
readCar contains various functions for responding to API calls.

* _lambda_handler_ - Handler function for all Lambda events. Returns all of the cars in the database as JSON text.
  * Uses the _commonCode_ Layer
  * `lambda_handler(event, context)`
* _get_car_all_ - Retrieves all cars from the database. Returns the cars from the database as JSON.
  * Takes a database connection as a parameter - _conn_
  * `get_car_all(conn)`

