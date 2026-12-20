# Web Addresses
In the real world, we use physical addresses to help us find where a friend lives, where a business is located, or where a party is being thrown.

In computing, web clients find other computers over the internet using [Internet Protocol](https://en.wikipedia.org/wiki/Internet_Protocol) (IP) addresses. Each device connected to the internet has a **unique IP address**

### Domain Names & IP addresses
When we browse the internet, we type in a human readable domain name. That domain is converted into an IP address. The IP address tells our computer where the server is located on the internet.

An IP address typically looks like a sequence of numbers separated by periods ranging from 0-255.

## Assignment
Cloudflare provides a cool HTTP server that we can use to look up the IP address of any domain.

The provided `fetch_ip_address` function uses `pyfetch` to communicate with Cloudflare.
 1. On line 14 we are printing the entire object received from Cloudflare. Use it to see the structure of the object.
 2. Update the code to return any one of the IP addresses from the response object, & remove the printing.

```py
from pyodide.http import pyfetch

async def fetch_ip_address(domain: str) -> str | None:
    resp = await pyfetch(
        f"https://1.1.1.1/dns-query?name={domain}&type=A",
        method="GET",
        headers={
            "accept": "application/dns-json",
        },
    )
    resp_object = await resp.json()

    for record in resp_object["Answer"]:
        return record["data"]
    return None
```

# DNS
A ["domain name"](https://en.wikipedia.org/wiki/Domain_name) or ["hostname"](https://en.wikipedia.org/wiki/Hostname) is just one portion of a URL.

For example:
`https://homestarrunner.com/toons` has a host name of `homestarrunner.com`. The `https://` and `/toons` portions aren't of the `domain name → IP address` mapping that we've been talking about.

### Parsing a URL in Python
Python provides the `[urlparse](https://docs.python.org/3/library/urllib.parse.html#urllib.parse.urlparse)` function from the `urllib.parse` module that helps parse URLs into their components:
```py
from urllib.parse import urlparse

parsed_url = urlparse("https://homestarrunner.com/toons")
```
And then you can extract just the hostname using the `hostname` attribute:
```py
hostname = parsed_url.hostname
print(hostname) # homstarrunner.com
```
## Assignment
Complete the `get_domain_from_url` function. It should return the domain name.
```py
from urllib.parse import urlparse

def get_domain_name_from_url(url: str) -> str | None:
    parsed_url = urlparse(url)
    return parsed_url.hostname
```

# What is the Domain Name System?
So we've talked about domain names, but we haven't talked about the _system_ that makes them work.

DNS is the phonebook of the internet. Humans type easy-to-read domain names like [Boot.dev](https://boot.dev/). DNS "resolves" those domain names to their associated IP addresses so that web clients can find the server their looking for.
***Domain names are for humans, IP addresses are for computers***.

### How does DNS Work?
Here's a simplified idea: [ICANN](https://www.icann.org/) is a not-for-profit organization that manages DNS for the entire internet.

Whenever your computer attempts to resolve a domain name, it asks a DNS resolver whose address is included in your computer's networking configuration. From there, the resolver works its way down from one of ICANN's ["root nameservers"](https://en.wikipedia.org/wiki/Root_name_server) to gather the domain records for a specific domain name from the distributed DNS database.

If you think of DNS as a phonebook, ICANN is the publisher that keeps the phonebook in print & available.

# Subdomains
We learned about how a domain name resolves to an IP address, which is just a computer on a network - often the internet.

A _subdomain_ prefixes a domain name, allowing a domain to route network traffic to many different servers & resources.

For example, [docs.github.com](https://docs.github.com/) is a subdomain of `github.com` the `docs` subdomain likely routes to a different server than the main `github.com` domain.

## Assignment
Affix the api subdomain
```py
bootdev_api_domain = "api.boot.dev"

# don't touch below this line

import random
from typing import TypedDict

from pyodide.http import pyfetch

class Issue(TypedDict):
    title: str

async def main() -> None:
    issues = await get_issue_data(bootdev_api_domain)
    log_issues(issues)

async def get_issue_data(domain: str) -> list[Issue]:
    api_key = generate_key()
    response = await pyfetch(
        f"https://{domain}/v1/courses_rest_api/learn-http/issues",
        method="GET",
        headers={
            "X-API-Key": api_key,
            "Content-Type": "application/json",
        },
    )
    return await response.json()

def generate_key() -> str:
    characters = "ABCDEF0123456789"
    result = ""
    for _ in range(16):
        result += characters[random.randint(0, len(characters) - 1)]
    return result

def log_issues(issues: list[Issue]) -> None:
    for issue in issues:
        print(issue["title"])

await main()
```
