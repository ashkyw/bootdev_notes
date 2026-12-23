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
# POST Requests
An [HTTP POST request](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST) _sends_ data to a server, typically to _create_ a new resource.

### Adding a Body
The `body` of the request is the _payload_ sent to the server. The special `Content-type` header is used to tell the server the format of the body: `application/json` for JSON data in our case. `POST` requests are generally _not_ safe methods to call multiple times because that would create duplicate records. For example, you wouldn't want to accidentally send a tweet twice.
```py
await pyfetch(
    url,
    method="POST",
    headers={
        "Content-Type": "application/json",
    },
    body=json.dumps(data),
)
```
## Assignment
Create the `create_user` function. It should:
 1. Take `api_key`, `url`, & the `data` body as parameters
 2. Call `pyfetch`:
    1. Use the `POST` method
    2. Set `X-API-Key` header = `api-key`
    3. Set `Content-type` header = `application/json`
    4. Set `body` = `json.dumps(data)`
 3. Return the response's JSON body
```py
import json
import random
from typing import TypedDict

from pyodide.http import pyfetch

class UserProfile(TypedDict):
    name: str
    location: str
    age: int

class User(TypedDict):
    role: str
    experience: int
    remote: bool
    user: UserProfile

async def create_user(api_key: str, url: str, data: User) -> User:
    response = await pyfetch(
        url,
        method="POST",
        headers={
            "X-API-Key": api_key,
            "Content-Type": "application/json",
        },
        body=json.dumps(data),
    )
    return await response.json()

# Don't touch below this line

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

user_to_create: User = {
    "role": "Junior Developer",
    "experience": 2,
    "remote": True,
    "user": {
        "name": "Dan",
        "location": "NOR",
        "age": 29,
    },
}

generated_key = generate_key()
url = "https://api.boot.dev/v1/courses_rest_api/learn-http/users"

async def get_users(url: str, api_key: str) -> list[User]:
    response = await pyfetch(
        url,
        method="GET",
        headers={
            "X-API-Key": api_key,
        },
    )
    return await response.json()

def log_users(users: list[User]) -> None:
    for user in users:
        print(
            f"User name: {user['user']['name']}, Role: {user['role']}, "
            f"experience: {user['experience']}, Remote: {user['remote']}"
        )

print("Retrieving user data...")
user_data_first = await get_users(url, generated_key)
log_users(user_data_first)
print("---")

print("Creating new user account...")
creation_response = await create_user(generated_key, url, user_to_create)
print(f"Creation response body: {json.dumps(creation_response)}")
print("---")

print("Retrieving user data...")
user_data_second = await get_users(url, generated_key)
log_users(user_data_second)
print("---")
```
# Status Codes
The `Status Code` of an HTTP _response_ tells the client whether or not the server was able to fulfill the request. Status code are 3-digit numbers that are grouped into categories:
 * `100-199`: Informational Responses. These are very rare.
 * `200-299`: Successful responses.
 * `300-399`: Redirection messages. These are typically invisible because the browser or HTTP client will automatically do the redirect
 * `400-499`: Client errors. You'll see these often. Especially when trying to debug a client application
 * `500-599`: Server errors. You'll see these sometimes, usually only if there is a bug on the server.

### Don't Memorize.
It's good to know the basics like "2XX is good", "4XX is a client error", & "5XX is a server error". But don't memorize all the status codes, they're easy to [look up](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
