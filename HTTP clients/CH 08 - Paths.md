# URL Paths
The URL Path comes right after the domain (or port if one is provided) in a URL string.

In this URL:
```
http://testdomain.com/root/next
```
The path is:
```
/root/next
```
### Path Conventions
Many static websites (websites where the content does not change, as opposed to dynamic web applications) use paths as a direct mapping to the path to the server's file system. For example, if we were running a static web server for "mystaticstate.com" from the root of a file system, a `GET` request to `http://mystaticstate.com/documents/hello.txt` would serve the file at `/documents/hello.txt` from a server.

Most dynamic web applications don't use this simple mapping of `URL path` → `file path`. Technically, a URL path is just a string that the web server can do what it wants with, & modern websites take advantage of that flexibility. Some common examples of what paths are used for include:
  * The hierarchy of pages on a website, whether or not that reflects a server's file structure
  * Parameters passed into an HTTP request, like the ID of a resource
  * The version of the API
  * The type of resource being requested

## Assignment
Fix the `get_resources` function
```py
import json
import random
from typing import TypedDict

from pyodide.http import pyfetch

class Project(TypedDict):
    completed: bool
    id: str
    title: str
    assignees: int

class Issue(TypedDict):
    title: str
    estimate: int

class UserProfile(TypedDict):
    name: str

class User(TypedDict):
    role: str
    experience: int
    remote: bool
    user: UserProfile

async def get_resources(path: str) -> list[Project | Issue | User]:
    full_url = f"https://api.boot.dev{path}"

    response = await pyfetch(
        full_url,
        method="GET",
        headers={
            "X-API-Key": generate_key(),
            "Content-Type": "application/json",
        },
    )
    return await response.json()

# don't touch below this line

def log_resources(resources: list[Project | Issue | User]) -> None:
    for resource in resources:
        print(f" - {json.dumps(resource)}")

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

projects = await get_resources("/v1/courses_rest_api/learn-http/projects")
print("Projects:")
log_resources(projects)
print(" --- ")

issues = await get_resources("/v1/courses_rest_api/learn-http/issues")
print("Issues:")
log_resources(issues)
print(" --- ")

users = await get_resources("/v1/courses_rest_api/learn-http/users")
print("Users:")
log_resources(users)
```

# RESTful APIs
[**R**epresentational **S**tate **T**ransfer (REST)](https://developer.mozilla.org/en-US/docs/Glossary/REST) is a popular convention that many dynamic HTTP servers follow. Not all HTTP APIs are "REST APIs" or "RESTful", but it is _very_ common.

RESTful servers follow a loose set of rules that makes it easy to build reliable & predictable web APIs. REST is a set of conventions about how HTTP APIs _should_ be built.

### Separate & Agnostic
The big idea behind REST is that resources are transferred via well-recognized, language-agonstic client/server interactions. A RESTful style means the implementation of the client & server can be created independently of one another, as long as some simple standards, like the names of the available resources, have been established.

### Stateless
A RESTful architecture is _stateless_, which means the server does not need to know what state the client is in, nor does the client need to know what state the server is in. Statelessness in REST is enforced by interacting with _resources_ instead of _commands_. Keep in mind, this doesn't mean the _applications_ are stateless - what would "updating a resource" even mean if the server wasn't keeping track of its state?

### Paths in Rest
In a RESTful API, the last section of the `path` of a URL specifies the _resource_. In Jello, this means a `issue`, a `user`, or a `project`. Depending on whether the request is a `GET`, `POST`, `PUT` or `DELETE`, the resource is read, created, updated, or deleted.

The _Jello_ API we have been working on with is a RESTful API! Take a look at the URLs we've been using:
  * `https://api.boot.dev/v1/courses_rest_api/learn-http/projects`
  * `https://api.boot.dev/v1/courses_rest_api/learn-http/users`
  * `https://api.boot.dev/v1/courses_rest_api/learn-http/issues`
  1. The first part of the path specifies the _version_. In this case, version 1, or `v1`.
  2. The second part of the path tells our server that this is a REST API for the "Learn HTTP" course.
  3. The last part denotes which _resource_ is being accessed, be it a `project`, `user`, or `issue`.

# URL Query Parameters
A URL's query parameters appear next in the URL structure but are _not_ always present - they're optional. For example:
[https://www.google.com/search?q=boot.dev](https://www.google.com/search?q=boot.dev)
`q=boot.dev` is a query parameter. Like headers, query parameters are `key / value` pairs. In this case, `q` is the key & `boot.dev` is the value.

## Assignment
Update the `get_users` function's `full_url` with a _query parameter_ that will sort the users records by `experience`
```py
import random
from typing import TypedDict

from pyodide.http import pyfetch

class UserProfile(TypedDict):
    name: str

class User(TypedDict):
    experience: int
    user: UserProfile

async def get_users(url: str, api_key: str) -> list[User]:
    full_url = f"{url}?sort=experience"
    response = await pyfetch(
        full_url,
        method="GET",
        headers={
            "X-API-Key": api_key,
        },
    )
    return await response.json()

# don't touch below this line

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

base_url = "https://api.boot.dev/v1/courses_rest_api/learn-http/users"

api_key = generate_key()

users = await get_users(base_url, api_key)
for user in users:
    print(
        f"got user with name: {user['user']['name']}, "
        f"and experience: {user['experience']}"
    )
```
# The Documentation of an HTTP Server
You may be wondering:
> How the heck am I supposed to memorize how all these different servers work???

The good news is that _you don't need to!_ When you work with a backend server, it's the responsibility of that server's devs to provide you with instructions, or _documentation_ that explains how to interact with it. For example, the documentation should tell you:
 * The domain of the server
 * The resources you can interact with (HTTP paths)
 * The supported query parameters
 * The supported HTTP methods
 * Anything else you'll need to know to work with the server

### The Server is the Captain Now
The server has _complete control_ over how the path in a URL is interpreted & used in a request. The same goes for query parameters. While there are a lot of strong _conventions_ around how servers _should_ interpret paths & query parameters, the server can do whatever it wants. That's why you need docs.

# Multiple Query Parameters
Query Parameters are `key/value` pairs - that means there can be multiple pairs!
```
http://example.com?firstName=lane&lastName=wagner
```
In the example above:
* `firstName` = `lane`
* `lastName` = `wagner`

The `?` separates the query parameters from the rest of the URL. The `&` is then used to separate each _additional pair_ of query parameters after that.

## Assignment
Complete the `fetch_tasks` function. To should add two query parameters to the URL passed to `get_issues`:
 * `sort`
 * `limit`

 1. Sort by the `estimate` property
 2. Set the `limit` based on the `availability`
    * `Low` = 1 issue
    * `Medium`= 3 issues
    * `High` = 5 issues
```py
import random
from typing import TypedDict

from pyodide.http import pyfetch

class Issue(TypedDict):
    title: str
    estimate: int

async def fetch_tasks(base_url: str, availability: str) -> list[Issue]:
    amount_of_issues = {
        "Low": 1,
        "Medium": 3,
        "High": 5,
    }

    full_url = f"{base_url}?sort=estimate&limit={amount_of_issues[availability]}"
    return await get_issues(full_url, api_key)

# don't touch below this line

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

async def get_issues(url: str, api_key: str) -> list[Issue]:
    response = await pyfetch(
        url,
        method="GET",
        headers={
            "X-API-Key": api_key,
        },
    )
    return await response.json()

url = "https://api.boot.dev/v1/courses_rest_api/learn-http/issues"
api_key = generate_key()

low_issues = await fetch_tasks(url, "Low")
print("Getting issues for low availability user...")
for issue in low_issues:
    print(f"Issue: {issue['title']} - estimate: {issue['estimate']}")
print("---")

medium_issues = await fetch_tasks(url, "Medium")
print("Getting issues for medium availability user...")
for issue in medium_issues:
    print(f"Issue: {issue['title']} - estimate: {issue['estimate']}")
print("---")

print("Getting issues for high availability user...")
high_issues = await fetch_tasks(url, "High")
for issue in high_issues:
    print(f"Issue: {issue['title']} - estimate: {issue['estimate']}")
```
