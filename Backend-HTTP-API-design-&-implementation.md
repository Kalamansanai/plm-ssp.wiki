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
 - domain error: the client request was valid, but the requested action could not be executed because the business / domain logic does not allow it

In both cases, a JSON object containing the status code (probably unnecessary), a general description referring to our classification, and a list of errors is returned.

The 500 Internal Server Error is also a generic status code because an "internal server error" might mean a lot of things. In a real life scenario, we might consider not including the list of errors in this case, as it may be a security concern.

#### ApiExceptionMiddleware

`ApiExceptionMiddleware` is a middleware in the response pipeline. It catches any exceptions that were thrown during the handling of the request, and constructs a JSON object describing why the exception occurred. This JSON will be sent back in the response body. 

If there were no exceptions, the middleware does nothing and passes the response through. 

We generally want to avoid sending a 400 Bad Request "manually" from a request handler, because we'd have to replicate the JSON structure the ApiExceptionMiddleware creates. 

If a validation error occurred, we should instead throw a ValidationFailureException containing the error description, or preferably use the [built-in FastEndpoints error handling functions](https://fast-endpoints.com/docs/validation#application-logic-validation), which throw a ValidationFailureException under the hood.

For domain errors, it's a bit more complicated. In any given function, you have 2 (that I know of) main ways of indicating to the caller that an "error" happened:
 - Result pattern: originates from functional programming languages. The function either returns a value, or something that represents an error. The return type can be something like `Result<T, E>`, where T is the type of the success value, and E the error value. If the caller wants to access the success value, it should also handle the error value.
 - exceptions: the function throws an exception when an error happens. The caller (or anyone above in the call stack) may catch the exception.
 - (for unrecoverable errors, you might also just end the execution of the program, but this doesn't really count here)

There are advantages to both approaches. I (rg) personally prefer using the Result pattern because the function signature encapsulates every possible response. With an API that uses exceptions, if you want to find out what types of exceptions a function might throw, the function signature is of no help, so unless the function documentation is proper (and up to date!), you need to know its implementation details (AND possibly the implementation details of all functions it calls!). Exceptions thus present a HIDDEN part of the API definition.

There's also the argument against exceptions that not all errors are "exceptions". For example, imagine a function `GetAddressOfUser(userid)` that returns the address of the user stored in the database, identified by `userid`. It's clear that the return value in case of success should be `Address`. If we can't get the address for a given userid, there might be several possible reasons for that (database is unreachable / user doesn't exist / user does exist, but without an address), not all of which are "exceptional".              










