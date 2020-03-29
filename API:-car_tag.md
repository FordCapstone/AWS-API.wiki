# /car/tag
The /car/tag API Gateway resource is the API endpoint for read requests for tag data for a specific car (specified by the carId). It supports HTTP GET requests.

## GET
HTTP GET requests are supported, and will return a list of all tags for the car as JSON in the body of the response.

* _queryStringParameters_ - Required field in the header of the request.
  * _carid_ - A required parameter in the _queryStringParameters_ header. Its value must be set to an integer.

### JSON Format
The format of the returned JSON data varies based on the specified platform. (_This is not currently implemented, and the API currently returns the same JSON data for all platforms._)

**web & ios**  
The JSON data is formatted as a list containing a dictionary for each tag. The dictionary keys are: _tagid_, _carid_, _name_, _primarytag_, _page_, and _primarytagid_.
```
[
  {
    "tagid": 1,
    "carid": 1,
    "name": "Entertainment System",
    "primarytag": true,
    "page": 67,
    "primarytagid": null
  },
  ...
]
```

## POST
HTTP POST requests are supported for this resource. The body of the request must contain all of the information for a new AR feature formatted as JSON text as shown below.

JSON Format
The format of the JSON data for adding a new AR feature to a vehicle. This JSON payload must be sent in the body of the POST request.

'''
{
  "carId": 1,
  "enabled": true|false,
  "location": "Right Middle",
  "primaryTag": 22,
  "secondaryTag": null,
  "arButtonId": 1
}
'''

* _Authorization_ - Required header field for all POST requests. POST requests are authenticated with Cognito user pools using the token set in this header.
  * Must be set to a valid Cognito token from the correct user pool. The token is usually obtained by logging in to the web app.