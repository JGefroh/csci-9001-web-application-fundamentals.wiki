### HTTP
HTTP allows for several commands - the following are the most commonly used:
* `GET` - Retrieve the contents of a file.
* `POST` - Upload data to the specified location.
* `PUT` - Modify data at the specified location.
* `DELETE` - Remove data at the specified location.

The server responds with various `STATUS` codes:
* `200` - OK, everything went well.
* `404` - I couldn't find the requested resource. 
* `500` - I encountered an error while trying to perform the action.
* `418` - I'm a teapot.

When the browser makes a request, it can send in the following data, which the server can use:
* `Request Header` - can contain key-value pairs of information, such as the browser type, or session id.
* `Request Body`- can send any plain-text data, such as a `JSON` payload.

When the server responds, it can send the following data, which the client can use:
* `Response Header` - can contain key-value pairs of information
* `Response Body` - can be any text data - an HTML file, JSON data, empty.
* `Status Code` - the code indicating the result of the request

# $http
$http is Angular's library for performing HTTP requests.
* `$http.get()`  
* `$http.put()`  
* `$http.post()`  
* `$http.delete()`  
Each of these takes different parameters. All of them take a URL as their first parameter. All of them return a promise. See the API docs for more information.