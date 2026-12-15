# URL Shortener (Go + Redis)

A small URL shortener written in Go. It exposes two HTTP endpoints, stores mappings in Redis, and redirects short links to the original website.

This is a learning project. It exists to practise:

1. **Go concurrency**: goroutines, `sync` primitives, and handling many requests at once safely.
2. **`net/http`**: routing, handlers, query parameters, status codes, and redirects, using only the standard library.
3. **Redis as in-memory storage**: keeping short-code lookups in RAM so reads are fast, instead of hitting a slower disk-backed database on every redirect.

---

## How it works

```
 /set?url=https://example.com      ──►  returns  sUrl8701b
 /get?url=sUrl8701b                ──►  returns  https://example.com
 /sUrl8701b  (browser)             ──►  302 redirect to https://example.com
```

| Endpoint | Method | Input | Output |
|---|---|---|---|
| `/set` | GET | `url` query param: the original link (URL-encoded) | `200`, plain text short code, e.g. `sUrl8701b` |
| `/get` | GET | `url` query param: the short code | `200`, plain text original link |
| `/{code}` | GET | short code in the path | `302` redirect to the original link |

The `/{code}` route is what makes pasting a short link into the browser redirect immediately. The browser requests the short code, the Go server looks it up in Redis, and replies with a redirect. No frontend code is needed for that.

### Validation rules for `/set`
- `url` must be present.
- It must parse as an absolute URL.
- Scheme must be `http` or `https`.
- Host must not be empty.
- Otherwise respond `400 Bad Request`.

### Short code format
- Prefix `sUrl` followed by 5 random characters from `a-z0-9`, e.g. `sUrl8701b`.
- Random characters come from `crypto/rand`.
- If a code already exists in Redis, generate a new one (`SETNX` makes this check atomic).

---

## Tech stack

| Part | Choice | Why |
|---|---|---|
| Language | Go 1.26 | Concurrency is built in |
| HTTP | `net/http` (standard library) | Learn the basics before using a framework |
| Storage | Redis (`github.com/redis/go-redis/v9`) | Fast in-memory key-value lookups |
| Frontend (later) | React + `react-router-dom` | Optional UI for creating short links |

---

## Project layout

```
UrlShortner/
├── README.md
├── learning.md
└── server/
    ├── go.mod
    ├── main.go          # server setup, handlers, code generation
    ├── store.go         # Store interface, in-memory and Redis implementations
    └── main_test.go     # httptest-based tests
```

## Build stages

Storage sits behind a small `Store` interface (`Set` only if the code is free, and `Get`), so the handlers never change when the backend does.

1. **In-memory**: `map` guarded by `sync.RWMutex`. Build `/set` and `/get`, check with `go run -race .`.
2. **Redis**: second implementation using `go-redis` (`SETNX` / `GET`). Swap it in `main()`.
3. **Redirect**: add `GET /{code}` with a `302`.

Note: `GET /{code}` is a wildcard, so it would also match `/set` and `/get`. Go's `ServeMux` picks the more specific pattern (`GET /set` wins), so those still work.

---

## Running it

### Running Redis locally

```bash
docker run -d --name redis -p 6379:6379 redis
```

### Running the server

```bash
cd server
go mod init urlshortener
go get github.com/redis/go-redis/v9
go run .
```

### Trying it

```bash
# 1. Create a short code
curl "http://localhost:8080/set?url=https%3A%2F%2Fexample.com"
# -> sUrl8701b

# 2. Look it up
curl "http://localhost:8080/get?url=sUrl8701b"
# -> https://example.com

# 3. Open it in a browser
#    http://localhost:8080/sUrl8701b  -> redirects to https://example.com
```

---

## Learning goals and what to look at

### Concurrency
- The `net/http` server runs each request in its own goroutine. Handlers must be safe to run in parallel.
- Redis handles the shared state, so the Go code has no shared map and needs no mutex.
- Next steps to try: a goroutine that increments a click counter in the background, or a worker pool that writes click events to Redis.

### net/http
- `ServeMux` routing with method and path patterns (`GET /set`, `GET /{code}`).
- Reading query params with `r.URL.Query()`.
- Choosing status codes: `400`, `404`, `500`, `302`.
- `http.Redirect` for the browser redirect.

### Redis
- Keys are stored as `url:<code>` with the original URL as the value.
- `SETNX` prevents two requests from creating the same code.
- `GET` returns `redis.Nil` when the key is missing. Check for it explicitly.
- A TTL can be added later (`SetNX(..., 24*time.Hour)`) so old links expire.

---

## Frontend (optional, later)

The `/{code}` redirect works without a frontend. If you still want a React UI:

- A form on `/` calls `/set` and shows the returned short link.
- The React app can use `react-router-dom` to handle a `/:code` route by calling `/get` and then `window.location.replace(link)`.
- This adds an extra request and a brief loading screen, so the Go `/{code}` redirect is the faster option for pasting links directly into the browser.

---

## Limitations (intentional for a learning project)
- No authentication or rate limiting.
- No check that the target website is safe or exists.
- Codes are random, not guaranteed unique without the `SETNX` retry loop.
- Redis data lives in memory. Without persistence enabled, it is lost on restart.
