# Communicating on the Web
Instagram would be pretty terrible if you had to manually copy your photos to your friend's phone when you wanted to share theme. Modern applications need to be able to communicate information _between devices_ over the internet.
  * Gmail doesn't just store your emails in variables on your computer, it stores them on computers in data centers
  * You don't lose your Stack messages if you drop your computer in a lake, they exist on Slack's servers

### How does Web communication work?
When two computers communicate with each other, they need to use the same rules. An English speaker can't communicate verbally with a Japanese speaker, similarly, two computers need to speak the same language to communicate.

This "language" is called a [protocol](https://en.wikipedia.org/wiki/Communication_protocol). The most popular for web communication is HTTP, or Hypertext Transfer Protocol.

### Jello
We'll be building parts of an online issue tracking app called "Jello".

## Assignment
Call `log_issues` with an argument of the `issues` variable returned from `get_issue_data`
```py
import random
from typing import TypedDict

from pyodide.http import pyfetch

class Issue(TypedDict):
    title: str

async def main() -> None:
    issues = await get_issue_data()
    log_issues(issues)

# don't touch below this line

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

async def get_issue_data() -> list[Issue]:
    api_key = generate_key()
    response = await pyfetch(
        "https://api.boot.dev/v1/courses_rest_api/learn-http/issues",
        method="GET",
        headers={
            "X-API-Key": api_key,
            "Content-Type": "application/json",
        },
    )
    return await response.json()

def log_issues(issues: list[Issue]) -> None:
    for issue in issues:
        print(issue["title"])

await main()
```
# HTTP Requests & Responses
At the heart of HTTP is a simple request-respose system. The "requesting" computer, also known as the ["client"](https://en.wikipedia.org/wiki/Client_(computing)), asks another computer for some information. That computer, ["the server"](https://en.wikipedia.org/wiki/Server_(computing))sends back a response with the information that was requested.

![HTTP Requests](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/http%20request.svg)

Think of it as a simple question-and-answer system.
 * Request: "What issues are on Jello"
 * Response: `["Fix bug", "Improve auth flow"]`

# HTTP Powers Websites

There are other protocols for communicating over the internet, but HTTTP is the most popular and is _particularly great for websites & web applications._ Each time you visit a website, your browser is making an HTTP request to that website's server. The server responds with all the text, images, & styling information that your browser needs to render.

![HTTP powers websites](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/http%20powers.svg)

# HTTP URLs
A URL, or [Uniform Resource Locator](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_is_a_URL), is the address of another computer or "server" on the internet. Part of the URL specifies _where to reach_ the server, & part of si tells the server _what information we want_.

Put simply, a URL represents a _piece of information on some computer somewhere_. We can get access to it by making a _request_, & reading the _response_ that the server replies with.

## Assignment
Fix the code so that the call to `get_data` function uses the provided `issue_url`.
```py
import random
from typing import TypedDict

from pyodide.http import pyfetch

class Issue(TypedDict):
    title: str

async def main() -> None:
    test_url = "http://why.wont.it.fetch"
    issue_url = "https://api.boot.dev/v1/courses_rest_api/learn-http/issues"

    issues = await get_data(issue_url)

    log_issues(issues)

# don't touch below this line

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

async def get_data(url: str) -> list[Issue]:
    api_key = generate_key()
    response = await pyfetch(
        url,
        method="GET",
        headers={
            "X-API-Key": api_key,
            "Content-Type": "application/json",
        },
    )
    return await response.json()

def log_issues(issues: list[Issue]) -> None:
    for issue in issues:
        print(issue["title"])

await main()
```
# Using URLs in HTTP
The `http://` at the beginning of a website URL specifies that the `http` protocol will be used for communication.

Other communication protocols use URLs as well (hence, "Uniform Resource Locator"). That's why we need to be specific when we're making HTTP requests by prefixing the URL with `http://`

# Pyfetch
In this course we'll be using the `pyfetch` function from the `pyodide.http` module to make HTTP requests. We already used it in previous assignments.

The `pyfetch` function is designed to work in WebAssembly environments & follows an API pattern similar to the browser's `fetch` API but adapted for Python.

### Using Pyfetch
```py
response = await pyfetch(url, method="GET", headers=headers)
response_data = await response.json()
```

We'll go in-depth on the various things happening in this standard `pyfetch` call later, but let's cover some basics for now:
 * `response` is the data that comes back from the server
 * `url` is the URL we are making a request to
 * `method` specifies the HTTP method to use (GET, POST, etc.)
 * `headers` is a dictionary containing HTTP headers to send with the request
 * `await response.json()` converts the JSON response data from the server into a Python object

## Assignment
Fix the bug. We're not waiting for the response to come back before continuing the code. We call `.json` on a coroutine instead.
```py
import random
from typing import TypedDict

from pyodide.http import pyfetch

class Issue(TypedDict):
    title: str

async def main() -> None:
    url = get_url()
    headers = get_headers()

    response = await pyfetch(url, method="GET", headers=headers)
    response_data = await response.json()

    log_issues(response_data)

# don't touch below this line

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

def get_headers() -> dict[str, str]:
    api_key = generate_key()
    return {
        "X-API-Key": api_key,
        "Content-Type": "application/json",
    }

def get_url() -> str:
    return "https://api.boot.dev/v1/courses_rest_api/learn-http/issues"

def log_issues(issues: list[Issue]) -> None:
    for issue in issues:
        print(issue["title"])

await main()
```
# Web Clients
As we've discussed, a web client is a device making requests to a web server. 

A client can be any type of device but is often something users physically interact with. For example:
 * A desktop computer
 * A mobile phone
 * A tablet

In a website or web application, we call the user's device the "front-end".

A front-end client makes requests to a back-end server.

# Web Servers
Up to this point, most of the data we've worked with in our code has simply been generated & stored locally in variables.

While you'll always use variables to store & manipulate data while a program is running, most websites & apps use a web server to store, sort, & serve that data so that it sticks around for longer than a single session, & can be accessed by multiple devices.

### Listening & Serving Data
Similar to how a server at a restaurant brings your food to the table, a web server serves web resources, such as web pages, images & other data. The server is turned on & "listening" for inbound requests constantly so that the secon it receives a new request, it can send an appropriate response.

### The Server is the Back-end
While the "front-end" of a website or web application is the device the user interacts with, the "back-end" is the server that keeps all the data housed in a central location.

### A Server is just a computer
"Server" is just the name we give to a computer that is taking on the role of serving data across a network connection. A good server is turned on & available 24/7. While you laptop _can_ be used as a server, it makes more sense to use a computer in a data center that's designed to be running constantly.
