\# req-echo



`req-echo <path> \[curl options]` sends a request to

`https://httpbin.org/anything/<path>` and prints the request exactly as the

server received it: method, headers, query arguments, and body.



Use it when debugging HTTP client code, to confirm what is actually being

sent before assuming the server is at fault. httpbin.org is a public service:

never send real credentials or customer data to it.

