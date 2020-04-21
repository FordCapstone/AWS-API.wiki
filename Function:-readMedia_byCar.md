# readMedia_byCar
The readMedia_byCar Lambda Function handles read requests for Media for a specific car. It is called to handle HTTP GET requests sent to API Gateway _/car/media_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - external library imported through a Lambda Layer.

## Static Variables
There are no static variables contained inside readMedia_byCar.

## Functions & Classes
readMedia_byCar contains various functions for responding to API calls.

* _lambda_handler_ - Handler function for all Lambda events. Returns all of the media in the database by car as JSON text.
  * `lambda_handler(event, context)`
* _get_media_by_car_ - Retrieves all media for a specific car from the database. Returns the media as JSON.
  * `get_media_by_car_tag(conn, carId)`
* _get_tag_by_car_ - Retrieves all tags for a specific car from the database. Returns the tags as JSON.
  * `get_tag_by_car(conn, carId)`

