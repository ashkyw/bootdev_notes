# Uniform Resource Identifiers
A [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier), or Uniform Resource Identifier, is a unique character sequence that identifies a resource that is (almost always) accessed via the internet.

Just like Python has syntax rules, so do URIs. These rules help ensure uniformity so that any program can interpret the meaning of the URI in the same way.

URIs come in two main types:

  * [URLs](https://en.wikipedia.org/wiki/URL)
  * [URNs](https://en.wikipedia.org/wiki/Uniform_Resource_Name)

This course will focus on URLs. But it's important to know that URLs are only one kind of URI.

![URIs](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/uris.png)

# Sections of a URL
URLs have quite a few sections. Some are required, some are not.

## Assignment
Let's use `urlparse` to parse a URL & extract all the different parts. We'll learn about each part later, but for now let's just split a URL & return its components.

Complete the `parse_url` function. It should return a dictionary containing all the parts of a URL. For example, given this URL:
`http://testuser:testpass@testdomain.com:8080/testpath?testsearch=testvalue#testhash`
Your function should return:
```py
{
    "protocol": "http",
    "username": "testuser",
    "password": "testpass",
    "hostname": "testdomain.com",
    "port": 8080,
    "pathname": "/testpath",
    "search": "testsearch=testvalue",
    "hash": "testhash",
}
```

You'll need to use the `urlparse` function & extract the following components:
  * protocol (scheme)
  * username
  * password
  * hostname
  * port
  * pathname (path)
  * search (query)
  * hash (fragment)

If any component is `None`, return an empty string for that component.
```py
from typing import TypedDict
from urllib.parse import urlparse

class UrlParts(TypedDict):
    protocol: str
    username: str
    password: str
    hostname: str
    port: int | str
    pathname: str
    search: str
    hash: str

def parse_url(url_string: str) -> UrlParts:
    parsed = urlparse(url_string)
    return {
        "protocol": parsed.scheme,
        "username": parsed.username or "",
        "password": parsed.password or "",
        "hostname": parsed.hostname or "",
        "port": parsed.port or "",
        "pathname": parsed.path,
        "search": parsed.query,
        "hash": parsed.fragment,
    }

```
