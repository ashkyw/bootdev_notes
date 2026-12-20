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
