# /car/ar
The /car/ar API Gateway resource is the API endpoint for read requests for AR features for a specific car (specified by the carId). It supports HTTP GET requests.

## GET
HTTP GET requests are supported, and will return a list of all AR features for the car as JSON in the body of the response.

* _queryStringParameters_ - Required field in the header of the request.
  * _carid_ - A required parameter in the _queryStringParameters_ header. Its value must be set to an integer.

### JSON Format
The format of the returned JSON data is shown below.

```
[
  {
    "arid": 1,
    "enabled" : true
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