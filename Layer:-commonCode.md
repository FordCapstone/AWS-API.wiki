# commonCode
The commonCode Lambda Layer stores shared functionality for the other Lambda functions.  
It is written in Python 3.7.

## Imports
This Layer imports a few libraries and Layers.

* _collections_ - python library.
* _psycopg2_ - Lambda Layer.
* _json_ - python library.

## Static Variables
These are the static variables contained inside commonCode.

* _valid_platforms_ - A list containing the supported platforms for the API.
  * `valid_platforms = ["web", "ios"]`

## Functions & Classes
commonCode contains functions used by other Lambda functions.

* _db_connect_ - Makes a connection to the database specified by the parameters. Returns the connection to the database.
  * Uses the _psycopg2_ Layer.
  * `dbConnection(dbName, dbUser, dbHost, dbPass)`
* _db_get_all_ - Gets all of the rows in the specified table. Returns all the rows formatted as JSON.
  * Uses the _psycopg2_ Layer.
  * `db_get_all(conn, table)`
* _db_get_where_ - Gets all rows from the specified table that match the given conditions. Returns all the matched rows formatted as JSON.
  * The columns and values lists should be the same length.
  * Passing empty lists to the columns and values parameters results in the same behavior as _db_get_all_.
  * A value of True in the use_or list indicates that OR should be used to join those 2 constraints instead of AND.
  * `db_get_where(conn, table, columns, values, use_or=[])`
  * Examples for use_or:  
    * ```
      columns = ["col1",    "col2",    "col3",    "col4"]
      values  = [  1,         2,         3,         4   ]
      
       use_or = [      False,      True,     False      ]
       output => "WHERE col1 = 1 AND (col2 = 2 OR col3 = 3) AND col4 = 4;"
      
       use_or = [      True                             ]
       output => "WHERE (col1 = 1 OR col2 = 2) AND col3 = 3 AND col4 = 4;"
      
       use_or = [      True,       False,    True       ]
       output => "WHERE (col1 = 1 OR col2 = 2) AND (col3 = 3 OR col4 = 4);"
      
       use_or = [                                       ]
       output => "WHERE col1 = 1 AND col2 = 2 AND col3 = 3 AND col4 = 4;"
      ```
* _get_queryString_ - Gets the specified parameter from the queryStringParameters header, where event is the Lambda event object passed to the handler. Returns the value as a string if a one is found, and an empty string otherwise.
  * `get_queryString(event, parameter)`
* _to_json_ - Takes a list of column names and a list of tuples containing rows from the database. Returns a JSON formatted string with column name : row datum pairs.
  * `to_json(columnNames, data)`

### HTTP Response Functions
These functions format HTTP responses to API calls.

* _response_ - Creates a HTTP response message with the given statusCode.
  * This is a more general version of the other HTTP response functions.
  * _other_info_ is a dictionary of values to be added to the HTTP response message.
  * `response(statusCode, body, other_info)`
* _response_ok_ - Creates a HTTP 200 (OK) response message.
  * Adds _other_info_ (dict) to the response if it is specified.
  * `response_ok(body, other_info={})`
* _response_bad_request_ - Creates a HTTP 400 (Bad Request) response message.
  * Adds _other_info_ (dict) to the response if it is specified.
  * `response_bad_request(reason, other_info={})`