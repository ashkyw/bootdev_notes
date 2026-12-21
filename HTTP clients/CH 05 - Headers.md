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

# Using the browser's Dev Tools
Modern Web browsers offer devs a powerful set of _dev tools_. The [dev tools](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_are_browser_developer_tools) are a front-end web devs best friend. For example, using the dev tools you can:
   * View the page's JavaScript console output
   * Inspect the HTML, CSS, & JavaScript code
   * View network requests & responses, along with their headers.

The method for accessing dev tools varies from browser to browser.
   * Windows: CTRL + SHIFT + I or F12

In most browsers you can just right-click anywhere on a web page & click the "inspect" option. [Follow this link for more info on how to access dev tools.](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Tools_and_setup/What_are_browser_developer_tools#how_to_open_the_devtools_in_your_browser)

### The Network Tab
While all of the tabs within the dev tools are useful, we will focus on the _network tab_ in this chapter so we can play with HTTP headers. The network tab monitors your browser's network activity & records all of the requests & responses the browser is making, including how long each of those requests & responses takes to fully process.

# Why are Headers Useful?
Headers are useful for several reasons from design to security, but most often headers are used for [metadata](https://en.wikipedia.org/wiki/Metadata) _about_ the request or response itself. For example, let's say we wanted to ask for a specific project from the Jello server. We need to send that project's ID to the server so it knows which project to send back the information for. That ID _is my request_, it's not information _about my request_. However, we might include headers in that request to pass along extra information - like _who_ is making the request.

[Authentication](https://auth0.com/intro-to-iam/what-is-authentication/) is a common use case for headers. If I ask Jello to complete a project, I need to provide authentication information that I'm logged in, but that auth info isn't the request itself, it's just _additional information_ about the request.

## Assignment
Update the API key so it's the same across all three requests.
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

async def update_user() -> None:
    generated_api_key = generate_key()
    url = "https://api.boot.dev/v1/courses_rest_api/learn-http/projects/52fdfc07-2182-454f-963f-5f0f9a621d72"
    new_project_data: Project = {
        "completed": False,
        "id": "52fdfc07-2182-454f-963f-5f0f9a621d72",
        "title": "Product Roadmap 2025",
        "assignees": 1,
    }

    old_project = await get_project_response(generated_api_key, url)
    print("Got old project:")
    print(f"- title: {old_project['title']}, assignees: {old_project['assignees']}")
    print("---")

    await put_project(generated_api_key, url, new_project_data)
    print("Project updated!")
    print("---")

    new_project = await get_project_response(generated_api_key, url)
    print("Got new project:")
    print(f"- title: {new_project['title']}, assignees: {new_project['assignees']}")
    print("---")

# don't touch below this line

async def get_project_response(api_key: str, url: str) -> Project:
    response = await pyfetch(
        url,
        method="GET",
        headers={
            "X-API-Key": api_key,
            "Content-Type": "application/json",
        },
    )
    return await response.json()

async def put_project(api_key: str, url: str, data: Project) -> Project:
    response = await pyfetch(
        url,
        method="PUT",
        headers={
            "X-API-Key": api_key,
            "Content-Type": "application/json",
        },
        body=json.dumps(data),
    )
    return await response.json()

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

await update_user()
```
