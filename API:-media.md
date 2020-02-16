# /media
The /media API Gateway resource is the API endpoint for removing specific media entries. It supports HTTP DELETE requests.

## DELETE
HTTP DELETE requests are supported for this resource, and are used to delete a specific media entry. The body of the response contains a string describing the result of the request.

* _Authorization_ - Required header field for all DELETE requests. DELETE requests are authenticated with Cognito user pools using the token set in this header.
  * Must be set to a valid Cognito token from the correct user pool. The token is usually obtained by logging in to the web app.
* _queryStringParameters_ - Required field in the header of the request.
  * _mediaid_ - A required parameter in the _queryStringParameters_ header. Its value must be set to an integer.

