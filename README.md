# mojo-serve

A tiny pure-Mojo static-file HTTP server. Feels like the npm `serve`
package: point it at a directory, get an HTTP server. Single binary,
no runtime dependencies, no config file.

```
./serve              # serves the current directory on :8000
./serve --port 3000  # picks a different port
./serve --port 3000 ./public
./serve --no-listing # 403 instead of HTML listing for index-less dirs
```

Under the hood it's a Flask/FastAPI-shaped routing core
(`Request` / `parse_request` / response builder) on top of the same
pure-Mojo raw POSIX socket primitives that
[`mojo-http`](https://github.com/lightofbaldr/mojo-http)
demonstrates. v0.1 exposes the static-file CLI; the routing surface
becomes the public Mojo API in v0.2.

## Build

Tested on Mojo `1.0.0b2` (`linux-aarch64`).

```bash
pixi run build
# → build/serve   (~170 KB)
```

## What v0.1 covers

| Feature | Status |
|---|---|
| `GET` / `HEAD` of regular files with correct `Content-Type` and `Content-Length` | ✅ |
| HTML5 directory listing when there's no `index.html` (and `--listing`, the default) | ✅ |
| Auto-serve `index.html` when a directory has one | ✅ |
| URL `%XX` decoding for paths with spaces / unicode | ✅ |
| Path-traversal protection (`../` never escapes the served root) | ✅ |
| Per-request stderr access log (`[serve] GET /foo`) | ✅ |
| MIME type map for HTML / CSS / JS / JSON / images / fonts / wasm / pdf / video | ✅ |
| `--no-listing` mode for refusing dir enumeration without `index.html` | ✅ |
| `HTTP/1.1` headers with `Connection: close` (no keep-alive yet) | ✅ |
| Single-connection-at-a-time accept loop (no threading yet) | ✅ |

## What's queued for v0.2

- Range requests (so big files / video work in browsers without buffering the whole thing).
- `If-None-Match` / `ETag` for cheap caching.
- gzip on text content-types.
- A real `App` object: decorators (`@app.get("/path")`), `Response` with
  custom headers, middleware chain. The internal `Request` /
  `parse_request` / response builders are already shaped to support this
  — they just aren't surfaced as a public Mojo API yet.
- Keep-alive (HTTP/1.1 persistent connections).
- A trivial worker-pool so we accept more than one connection at a time.

## Example session

```bash
$ mkdir demo
$ echo '<h1>hi</h1>' > demo/index.html
$ echo 'body { color: navy; }' > demo/style.css
$ ./build/serve --port 8765 demo
┌──────────────────────────────────────────────────┐
│  mojo-serve v0.1.0 · Apache-2.0                  │
└──────────────────────────────────────────────────┘
[serve] root = demo  · port = 8765  · listing = on
[serve] listening on http://0.0.0.0:8765/

# in another terminal:
$ curl -i http://localhost:8765/
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 12
Server: mojo-serve/0.1.0
Connection: close

<h1>hi</h1>
$ curl -i http://localhost:8765/style.css
HTTP/1.1 200 OK
Content-Type: text/css; charset=utf-8
Content-Length: 22
Server: mojo-serve/0.1.0
Connection: close

body { color: navy; }
```

## Why a Mojo static server?

Mostly because **the simple things should be quick** in a new systems
language, and they ought to compile down to one self-contained binary
the way Go's `net/http` does. `serve .` is the smallest possible
test of "can I host a thing." When that works, the bigger framework
surface (decorators, middleware, an `App` object) is easy to add on top.

This is also part of a small fleet of pure-Mojo OSS projects from
Light of Baldr targeting the
[Modular OSS grant](https://www.modular.com/) program — sibling repos
include `mojo-http` (the lower-level server primitive) and
`mojo-cudart-shim` (an `LD_PRELOAD` interceptor in pure Mojo).

## License

Apache-2.0. See `LICENSE`.
