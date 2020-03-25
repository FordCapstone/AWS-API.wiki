# /car/ar
The /car/ar API Gateway resource is the API endpoint for read requests for AR features for a specific car (specified by the carId). It supports HTTP GET requests.

## GET
HTTP GET requests are supported, and will return a list of all AR features for the car as JSON in the body of the response.

* _queryStringParameters_ - Required field in the header of the request.
  * _carid_ - A required parameter in the _queryStringParameters_ header. Its value must be set to an integer.

### JSON Format
The format of the returned JSON data varies based on the specified platform. (_This is not currently implemented, and the API currently returns the same JSON data for all platforms._)

**web & ios**  
The JSON data is formatted as a list containing a dictionary for each AR feature. And each dictionary contains the keys: _arid_, _carid_, and _feature_.  
```
[
  {
    "arid": 1,
    "carid": 1,
    "feature": "Audio Control",
    "section": "Steering Wheel",
    "location": "Left Middle",
    "primaryTag": 1,
    "secondaryTag": 4,
    "image": "https://example.com"
  },
  ...
]
```