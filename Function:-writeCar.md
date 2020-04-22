# writeCar
The writeCar Lambda Function handles write requests for cars. It is has no available endpoint in API Gateway, but it is needed to create cars in the database.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - Lambda Layer.

## Static Variables
There are no static variables contained inside writeCar.

## Functions & Classes
writeCar contains various functions for handling requests.

* _lambda_handler_ - Handler function for all Lambda events. Parses the information passed in and creates a new car in the database.
  * `lambda_handler(event, context)`
* _insertCar_ - Inserts a car into the car table in the database.
  * `insertCar(conn, car)`

