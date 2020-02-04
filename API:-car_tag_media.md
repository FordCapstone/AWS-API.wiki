# /car-tag/media
The /car-tag/media API Gateway resource is the API endpoint for read requests for media for a specific car and tag (specified by the carId and tagId). It supports HTTP GET requests.

## GET
HTTP GET requests are supported, and will return a list of all media for the car and tag as JSON in the body of the response.

* _queryStringParameters_ - Required field in the header of the request.
  * _carid_ - A required parameter in the _queryStringParameters_ header. Its value must be set to an integer.
  * _tagid_ - A required parameter in the _queryStringParameters_ header. Its value must be set to an integer.

### JSON Format
The format of the returned JSON data varies based on the specified platform. (_This is not currently implemented, and the API currently returns the same JSON data for all platforms._)

**web & ios**  
The JSON data is formatted as a list containing the media data. Each entry in the list is a dictionary describing a media entry from the database.
```
[
  {
    "mediaid": 1,
    "carid": 1,
    "name": "Sync Instructional Video",
    "type": "Video",
    "link": "https://www.youtube.com/watch?v=d-Jju70Tqqg",
    "primarytag": 1,
    "secondarytag": null
  },
  ...
]
```