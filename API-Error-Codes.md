# Backend API Error Codes

Here's the list of all possible error codes
and their meaning

## Possible Error Codes:
 - `invalid_request`: A required parameter is missing
   from the request
 - `invalid_grant`: The grant provided is not valid;
   i.e. the credentials are invalid
 - `unsupported_grant_type`: This grant type is not
   supported by the server. The server only supports
   the "resource owner password credentials" grant type. See:
   [RFC6749](https://datatracker.ietf.org/doc/html/rfc6749)
   (`grant_type` must be set to `password`)