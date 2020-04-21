# /car/media
The /car/media API Gateway resource is the API endpoint for read requests for media for a specific car (specified by the carId). It supports HTTP GET requests.

## GET
HTTP GET requests are supported, and will return a list of all media for the car as JSON in the body of the response.

* _queryStringParameters_ - Required field in the header of the request.
  * _carid_ - A required parameter in the _queryStringParameters_ header. Its value must be set to an integer.
  * _tagnames_ - An optional parameter in the _queryStringParameters_ header. It causes the names of the tags to be returned with the JSON data if its value is set to `"true"`.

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

If _tagnames_ is set to `true` in the _queryStringParameters_ header, each dictionary in the JSON list contains 2 additional entries.
```
[
  {
    "mediaid": 1,
    "carid": 1,
    "name": "Sync Instructional Video",
    "type": "Video",
    "link": "https://www.youtube.com/watch?v=d-Jju70Tqqg",
    "primarytag": 1,
    "secondarytag": null,
    "primarytagname": "Sync 3",
    "secondarytagname": "N/A"
  },
  ...
]
```


## POST
HTTP POST requests are supported for this resource. The body of the request must contain all of the information for a new media entry formatted as JSON text as shown below.

* _Authorization_ - Required header field for all POST requests. POST requests are authenticated with Cognito user pools using the token set in this header.
  * Must be set to a valid Cognito token from the correct user pool. The token is usually obtained by logging in to the web app.

### JSON Format
The format of the JSON data for adding new media to a vehicle. This JSON payload must be sent in the body of the POST request.

```
{
  "carId": 1,
  "name": "Sync Instructional Video",
  "type": "Video",
  "link": "https://example.com",
  "primaryTag": 22,
  "secondaryTag": null
}
```