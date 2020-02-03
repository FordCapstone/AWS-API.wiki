# /car/ar-tag
The /car/ar-tag API Gateway resource is the API endpoint for read requests for AR features and tag data for a specific car (specified by the carId). It supports HTTP GET requests.

## GET
HTTP GET requests are supported, and will return a list of all AR features and tags for the car as JSON in the body of the response.

* _queryStringParameters_ - Required field in the header of the request.
  * _carid_ - A required parameter in the _queryStringParameters_ header. Its value must be set to an integer.

### JSON Format
The format of the returned JSON data varies based on the specified platform. (_This is not currently implemented, and the API currently returns the same JSON data for all platforms._)

**web & ios**  
The JSON data is formatted as a list containing 2 lists.  
The first list inside the outer list contains the AR features. The AR feature list contains a dictionary for each feature. And each dictionary contains the keys: _arid_, _carid_, and _feature_.  
The second list inside the outer list contains the Tags. Again, the Tag list contains a dictionary for each tag. The dictionary keys are: _tagid_, _carid_, _name_, _primarytag_, _page_, and _primarytagid_.
```
[
  [
    {
      "arid": 1,
      "carid": 1,
      "feature": "Entertainment System"
    },
    ...
  ],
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
]
```