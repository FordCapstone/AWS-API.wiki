# writeMedia
The writeMedia Lambda Function handles write requests for media entries. It is called to handle HTTP POST requests sent to API Gateway _/car/media_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - Lambda Layer.

## Static Variables
There are no static variables contained inside writeMedia.

## Functions & Classes
writeMedia contains various functions for handling requests.

* _lambda_handler_ - Handler function for all Lambda events. Parses the information passed from API Gateway and attempts to add media entries to the database.
  * `lambda_handler(event, context)`
* _insertMedia_ - Inserts media into the media table in the database.
  * `insertMedia(conn, media)`

