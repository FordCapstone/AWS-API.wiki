# readAr_byCar
The readAr_byCar Lambda Function handles read requests for AR features by car. It is called to handle HTTP GET requests sent to API Gateway _/car/ar_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - external library imported through a Lambda Layer.

## Static Variables
There are no static variables contained inside readAr_byCar.

## Functions & Classes
readAr_byCar contains various functions for responding to API calls.

* _lambda_handler_ - Handler function for all Lambda events. Returns all of the AR buttons and AR features in the database by car as JSON text.
  * `lambda_handler(event, context)`
* _get_ar_by_car_ - Retrieves all AR features for a specific car from the database. Returns the AR features as JSON.
  * `get_ar_by_car(conn, carId)`

