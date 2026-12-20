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
# Further Dissecting a URL
There are 8 main parts to a URL, though not all the sections are always present. Each piece plays a role in helping clients locate the resources they're looking for.

![URL breakdown](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/url%20breakdown.png)

| Part | Required|
|-|-|
| Protocol | Yes |
| Username | No |
| Password | No |
| Domain | Yes |
| Port | No (defaults to 80 or 443) |
| Path | No (defaults to /) |
| Query | No |
| Fragment | No |

### Don't Memorize
Because names for the different sections are not always present, it can be hard to keep things straight

Don't worry about memorizing this stuff. You can look it up later if you need it.

# The Protocol
The "protocol" (also referred to as the "scheme") is the first component of a URL. It defines the rules by which the data being communicated is displayed, encoded or formatted.

Some examples of different URL protocols:
 * http
 * ftp
 * mailto
 * https

For example:
 * `http://example.com`
 * `mailto:noreply@jello.app`

### Not All Schemes Require a "//"
The "http" in a URL is always followed by `://`. All URLs have the colon, but the `//` part is only included for schemes that have an [authority component]((https://www.rfc-editor.org/rfc/rfc3986#section-3.2)). As you can see above, the `mailto` scheme doesn't use an authority component, so it doesn't require the slashes.

## Assignment
Complete the `get_mailto_link_for_email` function.
```py
def get_mailto_link_for_email(email: str) -> str:
    return f"mailto:{email}"
```
# URL Ports
The port in a URL is a virtual point where network connections are made. Ports are managed by a computer's operating system & are numbered from `0` to `65,535` (_Though port `0` is reserved for the system API_).

Whenever you connect to another computer over a network, you're connecting to a specific port on that computer, which is listened to by a program on that computer. A port can only be used by one program at a time, which is why there are so many possible ports.

The port component of a URL is often not visible when browsing normal sites on the internet, because 99% of the time you're using the default ports for the HTTP & HTTPS schemes: `80` & `443` respectively.

Whenever you're not using a default port, you need to specify it in the URL. For example, `8080` is often used by web devs when they're running their server in "test mode" on their own machines.
