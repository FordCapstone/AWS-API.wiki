# /ar-button
The /ar-button API Gateway resource is the API endpoint for read requests for all available AR buttons on the web application. It supports HTTP GET requests.

## GET
HTTP GET requests are supported, and returns a list of all available AR buttons as JSON in the body of the response.

## JSON Format
The format of the returned JSON data is shown below.

```
[
  {
    "ar_buttonId": 1,
    "feature": "Audio Control",
    "section": "Steering Wheel",
    "image": "https://example.com"
  },
  ...
]
```