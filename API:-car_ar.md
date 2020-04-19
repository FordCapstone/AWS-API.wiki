# /car/ar
The /car/ar API Gateway resource is the API endpoint for read requests for AR features for a specific car (specified by the carId). It supports HTTP GET and POST requests.

## GET
HTTP GET requests are supported, and will return a list of all AR features for the car as JSON in the body of the response.

* _queryStringParameters_ - Required field in the header of the request.
  * _carid_ - A required parameter in the _queryStringParameters_ header. Its value must be set to an integer.

### JSON Format
The format of the returned JSON data is shown below.

```
[
  {
    "ar_buttonId": 1,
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

## POST
HTTP POST requests are supported for this resource. The body of the request must contain all of the information for a new AR feature formatted as JSON text as shown below.

* _Authorization_ - Required header field for all POST requests. POST requests are authenticated with Cognito user pools using the token set in this header.
  * Must be set to a valid Cognito token from the correct user pool. The token is usually obtained by logging in to the web app.

### JSON Format
The format of the JSON data for adding a new AR feature to a vehicle. This JSON payload must be sent in the body of the POST request.

```
[
  {
  "carId": 1,
  "enabled": true|false,
  "location": "Right Middle",
  "primaryTag": 22,
  "secondaryTag": null,
  "arButtonId": 1
  },
  ...
]
```

* _Authorization_ - Required header field for all POST requests. POST requests are authenticated with Cognito user pools using the token set in this header.
  * Must be set to a valid Cognito token from the correct user pool. The token is usually obtained by logging in to the web app.