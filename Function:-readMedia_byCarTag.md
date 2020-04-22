# readMedia_byCarTag
The readMedia_byCarTag Lambda Function handles read requests for media by car and tag. It is called to handle HTTP GET requests sent to API Gateway _/car-tag/media_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - Lambda Layer.

## Static Variables
There are no static variables contained inside readMedia_byCarTag.

## Functions & Classes
readMedia_byCarTag contains various functions for responding to API calls.

* _lambda_handler_ - Handler function for all Lambda events. Returns all media in the database by car and tag as JSON text.
  * `lambda_handler(event, context)`
* _get_media_by_car_tag_ - Retrieves all media for a specific car and tag from the database. Returns the media as JSON.
  * `get_media_by_car_tag(conn, carId, tagId)`