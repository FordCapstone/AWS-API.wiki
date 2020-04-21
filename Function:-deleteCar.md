# deleteCar
The deleteCar Lambda Function handles deleting cars. It is called to handle HTTP DELETE requests sent to API Gateway _/car_.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _boto3_ - python library.
* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _re_ - python library.
* _requests_ - Lambda Layer.

## Static Variables
There are no static variables contained inside deleteCar.

## Functions & Classes
deleteCar contains various functions for responding to API calls.

* _lambda_handler_ - Handler function for all Lambda events. Parses the information passed from API Gateway and attempts to delete a car from the database.
  * `lambda_handler(event, context)`

