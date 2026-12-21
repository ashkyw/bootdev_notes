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
import random
from typing import TypedDict

from pyodide.http import pyfetch

class UserProfile(TypedDict):
    name: str

class User(TypedDict):
    role: str
    experience: int
    remote: bool
    user: UserProfile

async def get_users(url: str, api_key: str) -> list[User]:
    response = await pyfetch(
        url,
        method="GET",
        headers={
            "X-API-Key": api_key,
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

def log_users(users: list[User]) -> None:
    for user in users:
        print(
            f"User name: {user['user']['name']}, Role: {user['role']}, "
            f"experience: {user['experience']}, Remote: {user['remote']}"
        )

generated_key = generate_key()
url = "https://api.boot.dev/v1/courses_rest_api/learn-http/users"
users = await get_users(url, generated_key)
log_users(users)
```
# Why Use HTTP Methods?
The primary purpose of HTTP methods is to indicate to the server what we want to do with the resource we're trying to interact with. At the end of the day, an HTTP method is just a string, like `GET`, `POST`, `PUT`, or `DELETE`, but by _convention_, backend devs write their server code so that the methods correspond with different "CRUD" actions.

The "CRUD" actions are:
 * Create
 * Read
 * Update
 * Delete

The bulk of the logic in most web applications is "CRUD" logic. Even a complex social medic site is _mostly_ just CRUD. Users create, read, upload, & delete their accounts. Same with posts. _It's CRUD all the way down!_

The 4 most common HTTP methods map nicely to the CRUD actions
| HTTP Method | CRUD Action |
|-|-|
| POST | Create |
| GET | Read |
| PUT | Update |
| DELETE | Delete |

>[!NOTE]
>These mappings follow convention, not law. Some APIs may use `POST` for updating & creating, some might just skip `DELETE`


