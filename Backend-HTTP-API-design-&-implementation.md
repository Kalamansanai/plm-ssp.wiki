## Introduction

Each server response to a HTTP client request contains a status code that indicates the result of handling the request. Generally, the clients look at the status code to see whether their request was successful, and decide how to interpret the result data, or what subsequent actions to make based on the value of the status code. ...

The first digit of the status code defines the class of response, e.g. 2xx - success, 4xx - client error, 5xx - server error.

Some commonly used status codes:
 - 200 OK
 - 204 No Content
 - 400 Bad Request
 - 401 Unauthorized
 - 404 Not Found
 - 500 Internal Server Error

## API response structure

### Success responses

The response body contains the resulting data, if there is any. The status code depends on whether there is any data and how it should be interpreted:
 - 200 OK: generic success with data
 - 201 Created: data was created in response to the client request
 - 204 No Content: success, but there is no data to return

HTTP POST requests with the intention of creating something return 201. PUT, PATCH, and DELETE requests generally don't return data.

### Error responses

For generic error status codes such as 400 Bad Request, we generally want to provide additional information in the response body to let the client know exactly what went wrong. It's important that the response body has a consistent and unified structure, to make the client's job of parsing the contents of the response easier. If there were multiple reasons for the request to fail, we might want to list all of them in the response.

Imagine if endpoint X returns a JSON object containing an array of error descriptions, while endpoint Y returns the error descriptions in plain text, separated by newlines. In this case, the client needs to know how to handle both types of representations, and to use the appropriate "extractor" for any given response. If the client mistakenly treats the plain text error list as a JSON (or vice-versa), it won't be able to extract the error descriptions.

#### Current implementation

The following section describes how we currently handle API error responses, but this might not be 100% optimal.

Our API currently has 2 different classifications for 400 Bad Request responses:
 - validation error: the format of the client request was correct, the types were correct, but the values were invalid
 - domain error: the client request was valid, but the requested action could not be executed because of a domain logic does not allow it

In both cases, a JSON object containing the status code (probably unnecessary), a general description referring to our classification, and a list of errors is returned.

The 500 Internal Server Error is also a generic status code because an "internal server error" might mean a lot of things. In a real life scenario, we might consider not including the list of errors in this case, as it may be a security concern.

##### dsfjlkdfs

##### fdfs





