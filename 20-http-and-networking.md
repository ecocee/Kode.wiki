<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# HTTP and networking

## In this article

- [HTTP client](#http-client)
- [Web server](#web-server)
- [Router](#router)
  - [TLS](#tls)

Kode has an HTTP client, a multi-threaded HTTP/1.1 server, a router, and TLS
support. There is no external web framework to install.

## HTTP client

```
r = http_get("http://localhost:8080/hello")
print(r.status, r.headers["content-type"], r.body)

r = http_post("http://localhost:8080/users", "{\"name\":\"Asha\"}", "application/json")
r = http_request("DELETE", "http://localhost:8080/users/1", {}, "")
```

`HttpResponse` has `status: int`, `body: string` and `headers: {string: string}`
(names lowercased). Responses with `Content-Length` or chunked transfer encoding
are supported. The client sends `Connection: close`, waits up to 30 seconds,
limits a body to 64 MiB, and does not follow redirects. `https://` is supported:
the certificate is verified against the webpki root store and the host name, and a
failed handshake raises an error naming the host.

Not yet: redirects, custom CAs and client certificates.

## Web server

```
fn handle(method: string, path: string, body: string) -> string {
    if path == "/hello" { return "Hello from Kode" }
    throw Error(message: "not found", code: 404)
}

serve(8080, handle)
```

`serve(port, handler)` runs an HTTP/1.1 server with keep-alive on a pool of
threads. The handler receives the method, the path (with the query) and the body,
and returns the response text (JSON is detected when it starts with `{` or `[`).
An error with a `code` from 400 to 599 becomes that status; any other error is a
500. Try it: `kode run tests/http/server.kode -- 8080` and
`curl localhost:8080/hello`.

## Router

For an API, `Router()` with `Request` and `Response` reads like Express or
FastAPI:

```
fn get_user(req: Request) -> Response {
    user = json_obj()
    user["id"] = json_int(req.params["id"].to_int())
    user["name"] = json_string("Asha")
    return Response.json(json_map(user))
}

fn create_user(req: Request) -> Response {
    doc = req.json()
    return Response(status: 201, body: doc.encode(), content_type: "application/json")
}

routes = Router()
routes.get("/users/:id", get_user)
routes.post("/users", create_user)
serve(8080, routes)
```

`routes.get`, `post`, `put`, `patch` and `delete` take a path and the name of a
function `fn name(req: Request) -> Response`. A pattern matches one segment with
`:name` and the rest with `*name`; captured values are in `req.params`. `Request`
has `method`, `path`, `params`, `query`, `headers` (names lowercased) and `body`,
plus `req.json()`, which parses the body and raises a catchable error when it is
not JSON.

### TLS

```
serve_tls(8443, "server.der", "server-key.der", routes)
```

`serve_tls(port, certificate, private_key, handler)` is `serve` over HTTPS; the
last argument is a handler function or a `Router`, exactly as above. Both files
are **DER, not PEM**:

```
openssl x509 -in server.crt -outform der -out server.der
openssl pkcs8 -topk8 -nocrypt -in server.key -outform der -out server-key.der
```

The server uses rustls, like the client. A TLS server runs one thread per
connection (the handshake runs there, with a 5-second timeout) instead of the
epoll loop that plaintext `serve` uses, so memory grows with open connections.
Certificates are read once at startup, so rotating one means restarting the
server. See ADR 0034.

`Response` has `status`, `body` and `content_type`. Build one with
`Response.json(value)`, `Response.text(text)`, `response(status, body, content_type)`
or `Response(status: ..., body: ..., content_type: ...)`; an empty content type
is inferred from the body. Unknown paths answer 404, and a known path with the
wrong method answers 405. An uncaught error answers with its `code` (400 to 599)
or 500, as with the plain handler. `json_obj()` returns an empty `{string: Json}`
to fill key by key. Query and captured path values are not percent-decoded yet.

Try it: `kode run examples/api.kode -- 8080`, then `curl localhost:8080/users/7`.
