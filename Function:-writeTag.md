# writeTag
The writeTag Lambda Function handles write requests for tags. It has no available endpoint in API Gateway, but it is needed to create tags in the database.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _commonCode_ - Lambda Layer.
* _json_ - python library.
* _os_ - python library.
* _psycopg2_ - Lambda Layer.

## Static Variables
There are no static variables contained inside writeTag.

## Functions & Classes
writeTag contains various functions for handling requests.

* _lambda_handler_ - Handler function for all Lambda events. Parses the information passed in and creates a new tag in the database.
  * `lambda_handler(event, context)`
* _insertTags_ - Inserts primary and secondary tags into the database.
  * `insertTags(conn, tags)`
* _insertPrimaryTag_ - Inserts a primary tag into the tag table in the database.
  * `insertPrimaryTag(conn, tag)`
* _insertSecondaryTags_ - Inserts a secondary tag into the tag table in the database.
  * `insertSecondaryTags(conn, tags)`

