# HTTP Methods - GET
HTTP defines a set of methods. We must choose one to use each time we make an HTTP request. The most common ones include:
  * `GET`
  * `POST`
  * `PUT`
  * `DELETE`

The [GET method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/GET) is used to "get" a _representation_ of a specified resource. It doesn't _take_ (remove) the data from the server but rather _gets_ a representation, or copy, of the resource in its current state. A GET request is considered a [_safe_](https://developer.mozilla.org/en-US/docs/Glossary/Safe/HTTP) method to call multiple times because it shouldn't alter the state of the server.

### Making a GET request Using Pyfetch
Normally, it's recommended to use the [requests]() library for making HTTP request in python. But in this course we will continue to use PyFetch.

The `pyfetch()` function accepts parameters that we can use to define things like:
  * `method`: the HTTP method of the request, like `GET`
  * `headers`: The headers to send
  * `body`: The body of the request, often encoded as JSON

Example `GET` request:
```py
await pyfetch(
  url,
  method= "GET",
  headers={
    "X-API-Key": "your-api-key",
  },
)
```
## Assignment
Complete the `get_users` function
```py

```
