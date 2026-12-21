# Synchronous vs. Asynchronous
Most of the Python we've written so far is **synchronous** - each line runs only after the one above finishes.
```py
print("I print first")
print("I print second")
print("I print third")
```
In asynchronous or [`async`](https://docs.python.org/3/glossary.html#term-asynchronous) code, long-running operations (e.g. HTTP requests, timers) can pause _one_ task while the program keeps doing something else. Python ships the [`asyncio`](https://docs.python.org/3/library/asyncio.html) library for this:
```py
import asyncio

async def delay_print(ms: int, text: str) -> None:
    await asyncio.sleep(ms / 1_000)
    print(text)

async def main() -> None:
    print("I print first")
    asyncio.create_task(delay_print(100, "I print third after 100 ms"))
    print("I print second")
    await asyncio.sleep(0.2)  # keep the loop alive briefly

await main()  # Pyodide already has a running event loop
# asyncio.run(main()) - how you'd normally do it
```
>[!INFO]
>Top-level awaits aren't normally allowed in Python. [Pyodide](https://pyodide.org/en/stable/) - our WASM Python runner - uses the browser's event loop which is already running, so you can `await` at the top level instead of calling [`asyncio.run`](https://docs.python.org/3/library/asyncio-runner.html#asyncio.run)

## Assignment
Update the waiting durations so that text is printed in the following order:
  1. Starting project initialization...
  2. Creating project repository...
  3. Setting up continuous integration...
  4. Configuring project boards...
  5. Project setup complete!
```py
import asyncio

project_complete_wait = 8
ci_wait = 4
repo_creation_wait = 2
board_config_wait = 6

# don't touch below this line

async def announce(message: str, delay: float) -> None:
    await asyncio.sleep(delay)
    print(message)

print("Starting project initialization...")

tasks = [
    announce("Project setup complete!", project_complete_wait),
    announce("Setting up continuous integration...", ci_wait),
    announce("Creating project repository...", repo_creation_wait),
    announce("Configuring project boards...", board_config_wait),
]
await asyncio.gather(*tasks)
```
# Why do we want Async Code?
We try to keep most of our code synchronous because it's easier to understand, & therefore often has fewer bugs. However, sometimes we _need_ our code to be asynchronous. For example, whenever you update your user settings on a website, your browser will need to communicate those new settings to the server. The time it takes your HTTP request to physically travel across all the wiring of the internet is usually around 100 milliseconds. It would be a very poor experience if your webpage were to freeze while waiting for the network request to finish. You wouldn't even be able to move the mouse while waiting!

By making network requests _asynchronously_, we let the webpage execute other code while waiting for the HTTP response to come back. This keeps the user experience snappy & user-friendly.

As a general rule, we should only use async code when we need to for performance reasons. Synchronous code is simpler.

# Coroutines & the Event Loop
Python's solution to `async` is the [coroutine](https://docs.python.org/3/glossary.html#term-coroutine). A coroutine function (declared with [`async def`](https://docs.python.org/3/reference/compound_stmts.html#async-def)) doesn't _run_ when you call it - it hands you a **coroutine object**, a task the [event loop](https://docs.python.org/3/library/asyncio-eventloop.html) can schedule later. While one coroutine is paused (e.g. waiting for I/O timer), the loop can give CPU time to something else, so your program never has to _freeze_.

### Declaring a Coroutine
```py
import asyncio
import random


async def dice_roll() -> str:
    await asyncio.sleep(1)  # pretend we're waiting on I/O
    if random.random() < 0.5:
        return "success!"
    raise Exception("failure!")
```
Calling `dice_roll()` returns a _coroutine object_ immediately.

### Awaiting a Coroutine
```py
async def main() -> None:
    try:
        msg = await dice_roll()  # the event loop runs dice_roll() here
        print(msg)
    except Exception as err:
        print(f"oops: {err}")
```
`await` pauses `main()` & hands control back to the event loop until `dice_roll()` completes.

## Assignment
Complete the `update_task_status` coroutine. It takes the following arguments:
* `task_id`: a string - the task ID
* `current_status`: a string - e.g. "In Progress"
* `is_completed`: a boolean - whether the task is marked as completed

Return based on the following rules:
  1. If `current_status` is "In Progress" **and** `is_completed` is `True` return:
     ```
      Task TASKID has been completed successfully.
     ```
  2. If `current_status` is "In Progress" **and** `is_completed` is `False`, return:
     ```
      Task TASKID is still in progress and cannot be completed.
     ```
  3. Otherwise return:
     ```
      Task TASKID status updated to CURRENT_STATUS.
     ```
```py
async def update_task_status(
    task_id: str, current_status: str, is_completed: bool
) -> str:
    if current_status == "In Progress":
        if is_completed:
            return f"Task {task_id} has been completed successfully."
        return f"Task {task_id} is still in progress and cannot be completed."
    return f"Task {task_id} status updated to {current_status}."
```
# Why are Coroutines Useful?
Coroutines are Python's answer to **slow I/O**. When a coroutine hits a wall - network, disk, database - the **event loop** can switch to something else, so the rest of your code keeps running.

Typical I/O you'll `await`:
    * HTTP calls (`pyfetch`)
    * File or database reads/writes
    * External devices or browser APIs.
```py
from pyodide.http import pyfetch

resp = await pyfetch("/api/boards")
data = await resp.json()
```
Coroutines help us perform I/O without forcing our entire program to freeze up while we wait for a response.

# Using Coroutines
We've used the `await` keyword a few times in this course. Now it's time to understand what's happening under the hood.

`await` pauses the _current_ coroutine until the awaited coroutine (or other awaitable) finishes & _returns a value_. It lets Python switch to other work instead of blocking.

### When to Use await
You can only use the `await` keyword:
    1. Inside an `async def` function.
    2. At top-level in Pyodide (the browser's event loop is already running)

## Assignment
Call `update_task_status` with inputs:
    * `task_id` = `T123`
    * `current_status` = `In Progress`
    * `is_completed` = `True`

Then `await` the returned coroutine & save the returned value in a variable called `message` which will be logged to the console.
```py
from tasks import update_task_status

async def main() -> None:
    coroutine = update_task_status("T123", "In Progress", True)
    message = await coroutine
    
    # Don't touch below this line
    
    print(message)

await main()
```
# Creating Coroutines
While the `await` keyword is used to _wait_ for a coroutine to complete, the `async` keyword is used to _create_ a coroutine function. When we call an async function, it returns a coroutine object that can later be awaited.

```py
async def get_issue_data() -> list[issue]:
    resp = await pyfetch(
        "https://api.boot.dev/v1/courses_rest_api/learn-http/issues",
        headers = get_headers(),
    )
    return await resp.json()

coroutine = get_issue_data() # returns immediately - nothing has executed yet
result = await coroutine # now the coroutine runs & yields the data
```
1. `async def` **always** returns a coroutine object, even if there's no `await` inside
2. The `await` keyword can only be used inside an `async` function or at top level in Pyodide
3. A coroutine doesn't run until you `await` it or schedule it, e.g. with `asyncio.run()`

## Assignment
Fix the error with `get_issue_data` - it can't await the `pyfetch` call
```py
from typing import TypedDict

from pyodide.http import pyfetch

class Issue(TypedDict):
    title: str

async def get_issue_data() -> list[Issue]:
    response = await pyfetch(
        "https://api.boot.dev/v1/courses_rest_api/learn-http/issues",
        method="GET",
        headers=get_headers(),
    )
    return await response.json()

# don't touch below this line

async def main() -> None:
    issues = await get_issue_data()
    log_issues(issues)

def get_headers() -> dict[str, str]:
    return {"X-API-Key": "Testing", "Content-Type": "application/json"}

def log_issues(issues: list[Issue]) -> None:
    for issue in issues:
        print(issue["title"])

await main()
```
