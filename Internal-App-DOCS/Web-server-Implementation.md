# Web server Implementation
>refer [Python Web Server DOCS](https://docs.python.org/3/library/http.server.html)
### In concise:
1. `http.server` (python module or class which is imported):
This module defines classes for implementing HTTP servers (Web servers).
2. Classes in http.server:
- class `http.server.HTTPServer(server_address, RequestHandlerClass)` : implements the server i.e. its a server instance
- class `http.server.BaseHTTPRequestHandler(request, client_address, server)`:
This class is used to handle the HTTP requests that arrive at the server. By itself, it cannot respond to any actual HTTP requests; it must be subclassed to handle each request method (e.g. `GET` or `POST`). `BaseHTTPRequestHandler` provides a number of class and instance variables, and methods for use by subclasses. 
For more info about the variables and functions of this class, go [HERE](https://docs.python.org/3/library/http.server.html#http.server.BaseHTTPRequestHandler)
> this is the class that we inherit as part of Our custom `WebServer` class and then implement the `GET` and `POST` functions using custom funcs (`do_GET()` and `do_POST()`)