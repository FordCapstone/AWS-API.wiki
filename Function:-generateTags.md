# generateTags
The generateTags Lambda Function handles generating tags for cars. It is called by the createCar Function.  
It is written in Python 3.7.

## Imports
This Function imports a few libraries and Layers.

* _boto3_ - python library.
* _io_ - python library.
* _json_ - python library.
* _PyPDF2_ - Lambda Layer.
* _requests_ - Lambda Layer.

## Static Variables
These are the static variables contained inside generateTags.

* _ignoreTags_ - A list of tags to ignore when parsing the owner's manual tags.

## Functions & Classes
generateTags contains various functions for handling requests.

* _lambda_handler_ - Handler function for all Lambda events. Parses the information passed from createCar and returns a list of valid tags.
  * `lambda_handler(event, context)`
* _loadPdf_ - Loads tags from a pdf file. Takes in a carid and pdf url and returns a list of valid cars.
  * `loadPdf(carId, url)`
* _cleanTag_ - Reformats a tag to remove specified characters, convert to title case, strip whitespaces, and check if the tag is an ignored tag.
  * `cleanTag(tag)`
* _parseTags_ - Parses a list of tags from a pdf file of an owner's manual.
  * `parseTags(pdf, carId)`

