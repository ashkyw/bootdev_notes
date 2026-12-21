# JSON Syntax
JSON (JavaScript Object Notation) is a standard for representing _structured_ data based on JavaScript's object syntax. It is commonly used to transmit data in web apps via HTTP. For example, the HTTP `pyfetch()` requests we have been using in this course have been returning _Jello_ projects, users & issues as JSON.

JSON supports the following primitive data types:
  * Strings
  * Numbers
  * Boolean
  * Null

And the following collection types:
  * Arrays
  * Object literals e.g. `{"key" : "value"}`

JSON looks a lot like Python dictionaries & lists. The following is valid JSON data
```json
{
  "movies": [
    {
      "id": 1,
      "genre": "Action",
      "title": "Iron Man",
      "director": "Jon Favreau"
    },
    {
      "id": 2,
      "genre": "Action",
      "title": "The Avengers",
      "director": "Joss Whedon"
    }
  ]
}
```
A JSON object contains key-value pairs, sometimes called _fields_. In the example above, the first movie has fields like `"id": 1` & `"title": "Iron Man"`. A colon separates each key from its value, and commas separate the fields within each object.

### Parsing HTTP responses as JSON
Python provides us with tools to help us work with JSON. After making an HTTP request with `pyfetch()`, we get a response object. That response object offers us methods that help us interact with the response. One such method is the `.json()` method. The `.jsor()` method takes the response stream returned by a pyfetch request & returns an awaitable that resolves into a Python object (dictionaries & lists) parsed from the JSON body of the HTTP response!
```py
resp = await pyfetch(...)
python_object_response = await resp.json()
```

## Assignment
Our `get_projects` function is almost done, we just need to parse the response data as JSON & return it.
```py
import random
from typing import TypedDict

from pyodide.http import pyfetch

class Project(TypedDict):
    title: str
    assignees: int

async def get_projects() -> list[Project]:
    api_key = generate_key()
    url = "https://api.boot.dev/v1/courses_rest_api/learn-http/projects"
    response = await pyfetch(
        url,
        method="GET",
        headers={
            "X-API-Key": api_key,
            "Content-Type": "application/json",
        },
    )
    return await response.json()

# Don't touch below this line

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

projects = await get_projects()
print("Got some projects from the server.")
for project in projects:
    print(f"- title: {project['title']}, assignees: {project['assignees']}")
```
# JSON Review
JSON is a _stringified representation_ of a [JavaScript Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects), which makes it perfect for saving to a file or sending in an HTTP request. Remember, an actual JavaScript object is something that exists only within your program's variables. If we want to send an object outside our program, for example, across the internet in an HTTP request, we need to convert it to JSON first.

### JSON isn't just for JavaScript
Just because JSON is called _JavaScript_ Object Notation doesn't mean it's only used by JavaScript code! JSON is a common standard that is recognized & supported by every major programming language. For example, even though Boot.dev's backend is written in Go, we still use JSON as the communication format between front-end & back-end.

### Common Use Cases
  * In HTTP request & response bodies
  * As formats for text files `.json` files are often used as config files
  * In NoSQL databases like MongoDB

# Sending JSON
`JSON` isn't just something we get from the server. We can also _send_ JSON data.

In Python, we use the `json` module which provides two main functions:
`json.loads()` & `json.dumps()`

### json.dumps()
`json.dumps()` is useful for _sending_ JSON.

As you may expect, the JSON `dumps()` function does the opposite of loads. It takes a Python dictionary or list as input & converts it into a string. This is useful when we need to serialize the objects into strings to send them to our server to store them in a database.
```py
import json

data: dict[str, str | bool] = {"name": "waseem", "chad": True}
json_string = json.dumps(data)
print(json_string)  # {"name": "waseem", "chad": true}
# only the boolean changed!
```
## Assignment
Users need to be able to mark their projects as completed. However, `update_project_by_id(project_id: str, project_obj: Project) -> Project` is passing an invalid value to pyfetch, causing an error.

The `body` parameter in `pyfetch` expects a string when sending JSON data. You need to convert the Python dictionary to a JSON string before sending it.

Fix the code by converting `project_obj` dictionary to a JSON string using `json.dumps()`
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

async def update_project_by_id(project_id: str, project_obj: Project) -> Project:
    path = f"https://api.boot.dev/v1/courses_rest_api/learn-http/projects/{project_id}"
    response = await pyfetch(
        path,
        method="PUT",
        headers=get_headers(),
        body=json.dumps(project_obj),
    )
    response.raise_for_status()
    return await response.json()

# Don't touch below this line

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

api_key = generate_key()
project_id = "0194fdc2-fa2f-4cc0-81d3-ff12045b73c8"

async def get_project_by_id(project_id: str) -> Project:
    path = f"https://api.boot.dev/v1/courses_rest_api/learn-http/projects/{project_id}"
    response = await pyfetch(
        path,
        method="GET",
        headers={
            "X-API-Key": api_key,
            "Content-Type": "application/json",
        },
    )
    return await response.json()

def get_headers() -> dict[str, str]:
    return {
        "X-API-Key": api_key,
        "Content-Type": "application/json",
    }

project = await get_project_by_id(project_id)
print(f"Project '{project['title']}' fetched. Data: {json.dumps(project)}")

project["completed"] = True
await update_project_by_id(project_id, project)
print(f"Project '{project['title']}' was completed!")

updated_project = await get_project_by_id(project_id)
print(
    f"Project '{updated_project['title']}' fetched. Data: {json.dumps(updated_project)}"
)
```
# Parsing JSON
The `json.loads()` function in python takes a JSON string as input & constructs a Python object from the string. This allows us to work with the JSON as native Python objects.
```py
import json

json_string = '{"title": "Avengers Endgame", "rating": 4.7, "in_theaters": false}'
obj: dict[str, str | float | bool] = json.loads(json_string)

print(obj["title"])
# Avengers Endgame
```
## Assignment
It's common for devs to write local tests using mock data. Let's ensure that the JSON format the backend devs handed us is valid JSON.

Complete the `parse_object` function
  1. Use a `try/except` around `json.loads(project_string)`
  2. If parsing succeeds, call `print_project_obj` with the parsed object
  3. If an exception is raised, print `invalid json string`
```py
import json
from typing import TypedDict

class Project(TypedDict):
    completed: bool
    id: str
    title: str
    assignees: int

def parse_project(project_string: str) -> None:
    try:
        parsed = json.loads(project_string)
        print_project_obj(parsed)
    except json.JSONDecodeError:
        print("invalid json string")

# don't touch below this line

def print_project_obj(parsed: Project) -> None:
    print(f"id: {parsed['id']}")
    print(f"completed: {parsed['completed']}")
    print(f"title: {parsed['title']}")
    print(f"assignees: {parsed['assignees']}")

parse_project(
    """
{
  "completed": false,
  "id": "0194fdc2-fa2f-4cc0-81d3-ff12045b73c8",
  "title": "Unfidget the widget",
  "assignees": 14
}
"""
)

print("---")

parse_project(
    """
{
  "completed":true,
  "id":"2f8282cb-e2f9-496f-b144-c0aa4ced56db",
  "title":"Re-spaghettify the codebase - things broke",
  "assignees": 2
}
"""
)

print("---")

parse_project(
    """
{
  "completed": false,
  "id":"0f12951e-0a74-4846-a1e0-10b33b13112f"
  "title":"Report quarterly earnings",
  "assignees": 1
}
"""
)
```
# XML
We can't talk about JSON without mentioning [XML](https://en.wikipedia.org/wiki/XML#:~:text=Extensible%20Markup%20Language%20(XML)%20is,%2Dreadable%20and%20machine%2Dreadable.) `XML` or "Extensible Markup Language" is a text-based format for representing structured information, like JSON - but different (and more verbose)

### XML Syntax
XML is a markup language like HTML, but it's more generalized in that it does _not_ use predefined tags. Just like how in a JSON object keys can be called anything, XML tags can also have any name.
```xml
<root>
  <id>1</id>
  <genre>Action</genre>
  <title>Iron Man</title>
  <director>Jon Favreau</director>
</root>
```
The same data in JSON
```json
{
  "id": "1",
  "genre": "Action",
  "title": "Iron Man",
  "director": "Jon Favreau"
}
```
# Why use XML?
XML & JSON both accomplish similar tasks, so which should you use?

XML used to be used for the same things that today JSON is primarily used for. Config files, HTTP bodies, & other data-transfer can work with either JSON or XML. If JSON works, use it over XML.

JSON is:
  * Lighter-weight
  * Easier to read
  * Has better support in most programming languages

There are cases where XML might still be better, or maybe even _necessary_, but that tends to be the exception rather than the rule.
