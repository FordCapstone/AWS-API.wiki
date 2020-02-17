# readMedia_byCarTag
The readMedia_byCarTag Lambda Function handles read requests for Media by car and tag. It is called to handle HTTP GET requests sent to API Gateway _/car-tag/media_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - external library imported through a Lambda Layer.

## Static Variables
These are the static variables contained inside readMedia_byCarTag.

_There are currently no static variables._

## Functions & Classes
readMedia_byCarTag contains various functions for responding to API calls.

* _lambda_handler_ - Handler function for all Lambda events. Returns all of the Media by car and tag in the database as JSON text.
  * Uses the _commonCode_ Layer
  * `lambda_handler(event, context)`
* _get_media_by_car_tag_ - Retrieves all Media for a specific car and tag from the database. Returns the Media as JSON.
  * Takes a database connection as a parameter - _conn_
  * Selects Media based on specified parameters - _carId_ and _tagId_
  * `get_media_by_car_tag(conn, carId, tagId)`