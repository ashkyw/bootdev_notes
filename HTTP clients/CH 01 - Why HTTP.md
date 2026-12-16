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
