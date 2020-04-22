# writeArButtons
The writeArButtons Lambda Function handles write requests for AR buttons. It is has no available endpoint in API Gateway, but it is needed to setup or update the AR buttons in the database.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - Lambda Layer.

## Static Variables
There are no static variables contained inside writeArButtons.

## Functions & Classes
writeArButtons contains various functions for handling requests.

* _lambda_handler_ - Handler function for all Lambda events. Parses the information passed in and attempts to add or update AR buttons in the database.
  * `lambda_handler(event, context)`
* _insertArButtons_ - Inserts AR buttons into the ar_button table in the database.
  * `insertArButtons(conn, buttons)`

