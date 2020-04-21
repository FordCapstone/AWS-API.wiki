# createCar
The createCar Lambda Function handles creating new cars. It is called to handle HTTP POST requests sent to API Gateway _/car_.  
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
These are the static variables contained inside createCar.

* _lambdaClient_ - Contains a reference to the Lambda client.

## Functions & Classes
createCar contains various functions for responding to API calls.

* _lambda_handler_ - Handler function for all Lambda events. Parses the information passed from API Gateway and attempts to create a new car in the database.
  * `lambda_handler(event, context)`

