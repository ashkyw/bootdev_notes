# HTTPS
Hypertext Transfer Protocol _Secure_ or [HTTPS](https://developer.mozilla.org/en-US/docs/Glossary/https) is an extension of the HTTP protocol. HTTPS secure the data transfer between the client & server by encrypting all of the communication.

HTTPs allows a client to safely share sensitive information with the server through an HTTP request, such as credit card information, passwords, or bank account numbers.

# Security & Encryption
HTTPS requires that the client use [SSL]() or [TLS]() to protect requests & traffic by encrypting the information in the request. HTTPS is just HTTP with extra security!

![HTTPS](https://github.com/ashkyw/bootdev_notes/blob/main/pictures/https.png)

### HTTPS keeps your messages private, but not your identity
We won't cover _how_ encryption works in this course, but we will in later courses. For now, it's important to note that while HTTPS encrypts _what you are saying_, it doesn't necessarily protect _who you are_. Tools like [VPNs](https://nordvpn.com/what-is-a-vpn/) are needed for added privacy

### HTTPS enrsures that you're talking to the Right person (or server)
In addition to encrypting the information within a request, HTTPS uses [digital signatures](https://en.wikipedia.org/wiki/Digital_signature) to prove that you're communicating with the server that you think you are. If a hacker were to intercept an HTTPS request by tapping into a network cable, they wouldn't be able to successfully pretend they are your bank's web server.
