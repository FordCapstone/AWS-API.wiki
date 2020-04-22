# writeAr
The writeAr Lambda Function handles write requests for AR features. It is called to handle HTTP POST requests sent to API Gateway _/car/ar_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - Lambda Layer.

## Static Variables
There are no static variables contained inside writeAr.

## Functions & Classes
writeAr contains various functions for handling requests.

* _lambda_handler_ - Handler function for all Lambda events. Parses the information passed from API Gateway and attempts to add or update AR data in the database.
  * `lambda_handler(event, context)`
* _insertAr_ - Inserts AR data into the ar table in the database.
  * `get_tag_by_car(conn, ar)`

