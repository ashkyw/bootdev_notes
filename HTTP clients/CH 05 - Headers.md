# What are HTTP headers
An [HTTP header](https://developer.mozilla.org/en-US/docs/Glossary/HTTP_header) allows clients & servers to pass _additional_ information with each request or response. Headers are just case-insensitive [key-value pairs](https://en.wikipedia.org/wiki/Name%E2%80%93value_pair) that pass additional [metadata](https://en.wikipedia.org/wiki/Metadata) about the request or response.

HTTP requests from a web browser automatically carry with them many headers, including, but not limited to:
    * The type of client (e.g. Chrome)
    * The OS
    * The preferred language (e.g. US English)
As devs we can also define custom headers in each request.

### Headers in Python
In Python's HTTP libraries, headers are typically represented as dictionaries. When using PyFetch, we can access response headers through the `headers` property of the response object.

## Assignment
Complete the `get_content_type(resp: HeaderResponse) -> str` function. It takes a response object as input.
    1. Return the `Content-Type` header's value.
    2. If the header is missing, return an empty string.

Use the dictionary `.get()` method on the response's object `headers` property to get access to the header you need.
```py
from typing import Protocol

class HeaderResponse(Protocol):
    headers: dict[str, str]

def get_content_type(resp: HeaderResponse) -> str:
    return resp.headers.get("Content-Type", "")
```
