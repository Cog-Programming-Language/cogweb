# cogweb

A small HTTP/1.1 framework written in Cog: a bounded request parser, response
helpers, a method/path router, CORS policies, security headers, and
allowlisted static files. It depends only on the Cog standard library.

Each connection carries one request and one response. There is no TLS, chunked
encoding, or keep-alive; put a reverse proxy in front of anything that is exposed
to a network you do not control.

## Requirements

A Cog compiler with nullable type checking and the `<<`/`>>` shift operators
(array elements are added with `.append`). This release was checked with
`cog 0.1.0-beta.1`. The package format has no minimum-compiler field, and older
builds that report the same version string may not work.

## Install

```sh
cog install --git Cog-Programming-Language/cogweb --rev v0.6.0
```

Or, from a local checkout of this repository:

```sh
cog install --path .
```

Installed releases are immutable: if a different build of `cogweb` 0.6.0 is
already in your store (`~/.cog`, or `$COG_HOME`), installation is rejected.

## Quick start

Create a project next to your other work:

```sh
cog init hello-cogweb
```

Add the installed library to `hello-cogweb/dependencies.kdl`:

```kdl
cogweb package="cogweb" version="0.6.0"
```

Replace `hello-cogweb/src/main.cog` with:

```cog
@!include("std")
@!include("cogweb")

use async::net;
use err::Error;
use http;
use io;
use router;
use security;

@async fn handle(socket, routes: router::Router) -> nil {
    defer { io::close(socket)!!; }
    const incoming = await http::read_request(socket, 16 * 1024);
    when incoming is Error {
        await http::write_response(socket, http::text_response(400, "Bad request")!!)!!;
    } else {
        const request = incoming;
        const matched = routes.resolve_match(request.method, request.path);
        var response = http::not_found_response()!!;
        if matched != nil {
            const name = matched.param("name") ?? "world";
            response = http::text_response(200, "Hello, " + name + "!")!!;
        }
        const hardened = security::apply_defaults(response)!!;
        await http::write_response_for(socket, request, hardened)!!;
    }
}

@async fn main() -> nil {
    var routes = router::Router::new();
    routes.get("/hello/:name", "hello");
    const listener = await net::listen("127.0.0.1", 8080)!!;
    io::println("http://127.0.0.1:8080/hello/Cog")!!;
    while true {
        const accepted = await net::accept(listener, 300000, 10000);
        when accepted is Error::Timeout {} else { await handle(accepted!!, routes)!!; }
    }
}
```

```sh
cog run hello-cogweb
```

In another terminal, `curl http://127.0.0.1:8080/hello/Cog` prints `Hello, Cog!`.
Press Ctrl+C to stop the server. This loop handles one connection at a time.

To depend on a checkout instead of an installed release, use
`cogweb path="../cogweb"` (relative to `dependencies.kdl`).

## Modules

| Module | Contents |
| --- | --- |
| `http` | Request parser and helpers, cookies, responses, writers |
| `router` | Exact, parameter, wildcard, and prefix routes |
| `cors` | Explicit-origin CORS and preflight policy |
| `security` | Response security-header defaults, CSP, `no_store` |
| `static_files` | Root- and extension-allowlisted files |

The snippets below are fragments: they assume the surrounding program imports the
modules they name and that `socket`, `request`, `response`, `routes`, or
`opaque_id` come from the application.

## HTTP API

Each connection carries one HTTP/1.1 request and one response, then closes.
The parser accepts `Content-Length`, normalizes header names to lowercase,
rejects duplicate headers and `Transfer-Encoding`, and enforces a 16 KiB header
limit plus the caller's request-body limit. `Request` exposes case-insensitive
headers, normalized media type, decoded query/form fields, the raw `body_bytes`,
and the standard JSON parse result. `body` is the UTF-8 text view; it is empty
when the raw body is not valid UTF-8, and `body_text()` returns `nil` in that
case. The parser does not implement TLS, chunked encoding, or keep-alive.

```cog
const request = await http::read_request(socket, 96 * 1024)!!;
const route_id = routes.resolve(request.method, request.path);
const response = http::json_response(200, { ready: true });
await http::write_response(socket, response)!!;
```

`Request.query_param(name)` and `Request.form_param(name)` return the first
matching `application/x-www-form-urlencoded` field, decoding `%HH` and `+`.
`query_params` and `form_params` return all repeated values in wire order.
The form helpers raise `Error::ParseFailure("http", "request body UTF-8")`
when the raw body is not valid UTF-8. `request.json()` returns that same Error
value for invalid UTF-8, and otherwise preserves the JSON parser's result.
`request.is_json()` accepts `application/json` and `+json` media types;
`is_form_urlencoded()` checks form content.
`request.accepts(media_type)` understands exact Accept types, `type/*`, `*/*`,
and quality values, with more-specific ranges taking precedence. `cookie(name)`
returns the first cookie value without URL decoding (balanced outer quotes are
removed), and `bearer_token()` extracts a well-formed Bearer credential.
`html_escape` is for untrusted text/quoted attributes; `html_document` and
`html_page_response` accept trusted markup for their content argument.
Use `write_response_for(socket, request, response)` or
`write_bytes_response_for` when the request is available: they suppress the body
for HEAD while retaining the representation's Content-Length. The writer also
suppresses bodies for 204, 205, and 304; 204 omits Content-Length and 205 writes
Content-Length: 0.

`http::Cookie::new(name, value)` creates a cookie with `Path=/`, `HttpOnly`,
and `SameSite=Lax`. Configure it with `set_path`, `set_domain`, `set_max_age`,
`set_secure`, `set_http_only`, and `set_same_site`, then add it to a response.
Responses retain multiple `Set-Cookie` headers. Cookie values use strict ASCII
cookie-octets; SameSite=None requires Secure. This does not sign, encrypt, or
persist sessions.

```cog
var session = http::Cookie::new("session", opaque_id);
session.set_path("/app");
session.set_max_age(3600);
session.set_secure(true); // use on HTTPS deployments
var response = http::json_response(200, { ready: true });
response.add_cookie(session);
```

`Request.body_bytes` preserves every request-body byte, including invalid UTF-8,
and `content_length` continues to report its byte length. For text-oriented
handlers, `Request.body` is a UTF-8 string and `body_text()` provides an
optional text view (`nil` for invalid UTF-8). `read_request` checks the declared `Content-Length` against its caller-supplied limit before reading
the body. Responses can be text or JSON; callers with a byte buffer can use
`http::write_bytes_response(socket, response, body)`.

```cog
use bytes;
use http;
use io;

const request = await http::read_request(socket, 96 * 1024)!!;
io::println(bytes::len(request.body_bytes)!!)!!;
const response = http::binary_response(200, "application/octet-stream")!!;
await http::write_bytes_response_for(socket, request, response,
    request.body_bytes)!!;
```

## CORS and response security

`cors::Policy` takes explicit origin, method, and request-header allowlists.
`cors::apply(response, request, policy)` adds CORS headers to allowed origins;
`cors::preflight_response(request, policy)` returns a 204 or 403 for preflight
requests and `nil` for ordinary requests. Explicit-origin policies vary on
Origin, and wildcard origins cannot be combined with credentials. CORS controls
browser access; it does not authenticate users.

`security::apply_defaults(response)` adds nosniff, referrer, frame, and
permissions-policy headers without replacing values the application already
set. `security::with_content_security_policy` adds an explicit CSP; there is no default
CSP because applications have different script and style requirements. Add
these helpers in the response path so error and static responses receive the
same policy.

```cog
const policy = cors::Policy(
    origins: ["https://app.example"],
    methods: ["GET", "POST"],
    headers: ["content-type"],
);
const cors_response = cors::apply(response, request, policy)!!;
const hardened = security::apply_defaults(cors_response)!!;
```

Common 4xx/5xx text responses and `redirect_status_response` are available for
route dispatch. The redirect helper only accepts 301, 302, 303, 307, and 308;
`unauthorized_response(realm)` includes a Bearer challenge, and
`not_acceptable_response(message)` pairs with Accept negotiation.

## Routing

The router maps method/path pairs to string route IDs; it does not store handler
functions, so the application dispatches those IDs itself. It supports exact
routes, `:name` parameters, terminal `*name` path wildcards, and method-specific
prefixes, plus GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS helpers.
Method matching is case-sensitive. HEAD resolves an explicit HEAD route first,
then falls back to the matching GET route; `allowed_methods` includes the
implicit HEAD capability for GET paths.

```cog
routes.get("/users/:id", "user");
const matched = routes.resolve_match(request.method, request.path);
if matched != nil {
    const user_id = matched.param("id") ?? "";
}
```

Route parameters match one encoded path segment and are percent-decoded when
read through `RouteMatch.param`. Patterns may end in `*name` to capture the
remaining path, including slashes; the wildcard must be the final segment.
Exact paths win first; patterns use the greatest number of static segments and
then the greatest fixed length; prefixes use the longest registered prefix.
Prefix registrations must end in `/` (except `/`). `allowed_methods`
returns matching methods in registration order, and `method_not_allowed_response`
sets the `Allow` header. `resolve` remains available for ID-only dispatch.

## Static files

`static_files::serve_text(root, url_path, extensions, max_bytes)` provides a
bounded UTF-8 text response with a MIME type inferred from the extension. It
rejects encoded paths, backslashes, dot segments, and extensions outside the
caller-provided allowlist (extension names are case-insensitive and have no
leading dot). Pass a trusted root and a short allowlist; the helper
checks the metadata length before opening, reads exactly that many bytes, and
probes at most one extra byte if the file may have grown. It does not prevent
symlink escapes, so it is not a filesystem sandbox. It does not serve binary
assets.

`static_files::serve_file(socket, request, root, url_path, extensions, max_bytes)`
serves binary assets. It applies the same path rules, allowlist, and size cap as
`serve_text`, but sends the raw bytes with `http::write_bytes_response_for`
and infers the MIME type from the extension, including `application/wasm`,
images, `woff2`, and `mjs`. It answers 404 for rejected or missing files and 413
above the cap. Unlike `serve_text` it writes to the socket itself, so the
caller cannot add headers afterwards. For other byte buffers, build the head with
`http::binary_response(status, content_type)` and send it with
`write_bytes_response(_for)`; the byte body is passed separately and is not part
of `Response`. See `examples/binary_assets`.

## Examples

Both examples depend on this checkout (`cogweb path="../.."`), bind only to
`127.0.0.1`, handle one connection at a time, and run until stopped with Ctrl+C.
Run each from its own directory, because file paths are relative to the working
directory.

### Binary assets

[`examples/binary_assets`](examples/binary_assets) serves port 4176. Files placed
in its `assets/` directory with a `.wasm`, `.mjs`, `.png`, or `.bin` extension are
served under `/assets/`, up to 4 MiB each.

```sh
cd examples/binary_assets
mkdir -p assets
printf 'cogweb' > assets/sample.bin
cog run .
```

In another terminal:

```sh
curl -i http://127.0.0.1:4176/assets/sample.bin
curl -s http://127.0.0.1:4176/blob | od -An -tu1
curl -s --data-binary 'raw bytes' http://127.0.0.1:4176/echo
curl -i --data-binary 'plain text' http://127.0.0.1:4176/text
curl -s --data 'value=hello+cog' http://127.0.0.1:4176/form
curl -s --data '{"ok":true}' http://127.0.0.1:4176/json
```

`POST /echo` returns the request body byte for byte. `POST /text` echoes valid
UTF-8 and answers 415 otherwise. The request body limit is 16 KiB.

### WebAssembly server

[`examples/wasm_server`](examples/wasm_server/README.md) serves port 4177,
compiles the programs in `programs/` to `wasm32-wasip1` on request, and runs them
in the browser. It needs the Rust target
(`rustup target add wasm32-wasip1`).

```sh
cd examples/wasm_server
cog run .
```

Open `http://127.0.0.1:4177/`. The server uses `cog` from `PATH` unless `COG_BIN`
names another compiler.

## Development

From the repository root:

```sh
cog check .
cog check examples/binary_assets
cog check examples/wasm_server
cog package build .
```

`cog package build` writes `target/package-cogweb.cogpkg`. The archive holds the
library sources, the manifests, and `LICENSE`; examples and the other documents
are not included.

## License

[0BSD](LICENSE).
