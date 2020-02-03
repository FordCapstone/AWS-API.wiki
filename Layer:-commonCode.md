# commonCode
The commonCode Lambda Layer stores shared functionality for the other Lambda functions.
It is written in Python 3.7.

## Imports
This Layer imports a few libraries and Layers.

* _collections_ - python library.
* _psycopg2_ - Lambda Layer.

## Static Variables
These are the static variables contained inside commonCode.

* _valid_code_ - A list containing the supported platforms for the API.
  * `valid_code = ["web", "ios"]`

## Functions & Classes
commonCode contains functions used by other Lambda functions.

* _dbConnection_ - Makes a connection to the database specified by the parameters. Returns the connection to the database.
  * Uses the _psycopg2_ Layer
  * `dbConnection(dbName, dbUser, dbHost, dbPass)`
* _get_platform_ - Gets the target platform for the API call, where _event_ is the Lambda event object passed to the handler. Returns the platform as a string if a valid one is found, and an empty string otherwise.
  * `get_platform(event)`