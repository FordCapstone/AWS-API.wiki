# readArButtons
The readArButtons Lambda Function handles read requests for information about the AR buttons. It is called to handle HTTP GET requests sent to API Gateway _/ar-button_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - external library imported through a Lambda Layer.

## Static Variables
There are no static variables contained inside readArButtons.

## Functions & Classes
readArButtons contains various functions for handling requests.

* _lambda_handler_ - Handler function for all Lambda events. Returns all available AR buttons as JSON text.
  * `lambda_handler(event, context)`
* _getArButtons_ - Retrieves all available AR buttons from the database. Returns the buttons as JSON.
  * `getArButtons(conn)`

