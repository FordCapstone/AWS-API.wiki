# deleteMedia
The deleteMedia Lambda Function handles deleting media entries. It is called to handle HTTP DELETE requests sent to API Gateway _/media_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - Lambda Layer.

## Static Variables
There are no static variables contained inside deleteMedia.

## Functions & Classes
deleteMedia contains various functions for responding to API calls.

* _lambda_handler_ - Handler function for all Lambda events. Parses the information passed from API Gateway and attempts to delete a media entry from the database.
  * `lambda_handler(event, context)`

