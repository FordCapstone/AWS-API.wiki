# /car
The /car API Gateway resource is the API endpoint for read and write requests for cars. It supports HTTP GET, POST, and DELETE requests.

## GET
HTTP GET requests are supported, and returns a list of all supported cars as JSON in the body of the response.

* _queryStringParameters_ - Required field in the header of the request.
  * _platform_ - A required parameter in the _queryStringParameters_ header. Its value must be set to one of these values: `["web", "ios"]`

### JSON Format
The format of the returned JSON data varies based on the specified platform. (_This is not currently implemented, and the API currently returns the same JSON data for all platforms._)

**web & ios**  
The JSON data is formatted as a list of dictionaries, where each dictionary represents a car. Every dictionary for a car contains the keys: _carid_, _make_, _model_, _year_, and _ownermanual_.
```
[
  {
    "carid": 1,
    "make": "Ford",
    "model": "F-150",
    "year": 2019,
    "ownermanual": "https://example.com"
    "icon": "https://example.com/icon.png"
  },
  ...
]
```

## POST
HTTP POST requests are supported for this resource. The body of the request must contain all of the information for a new car formatted as JSON text as shown below.

* _Authorization_ - Required header field for all POST requests. POST requests are authenticated with Cognito user pools using the token set in this header.
  * Must be set to a valid Cognito token from the correct user pool. The token is usually obtained by logging in to the web app.

### JSON Format
The format of the JSON data for entering a new vehicle into the database. This JSON payload must be sent in the body of the POST request.

```
{
  "make": "Ford",
  "model": "F-150",
  "year": 2019
}
```

## DELETE
HTTP DELETE requests are supported for this resource, and are used to delete a specific car. The body of the response contains a string describing the result of the request.

* _Authorization_ - Required header field for all DELETE requests. DELETE requests are authenticated with Cognito user pools using the token set in this header.
  * Must be set to a valid Cognito token from the correct user pool. The token is usually obtained by logging in to the web app.
* _queryStringParameters_ - Required field in the header of the request.
  * _carid_ - A required parameter in the _queryStringParameters_ header. Its value must be set to an integer.

