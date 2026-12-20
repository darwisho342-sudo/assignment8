# Assignment 8 — Study Programme Information Server

A Node.js and Express 5 information server for the BSc in Applied Web Systems. The browser page lets visitors try the programme API.

## Install and run

Install Node.js LTS with npm, then clone and install the locked dependencies.

```sh
git clone https://github.com/darwisho342-sudo/assignment8.git
cd assignment8
npm ci
npm start
```

Open http://localhost:3000. Use `npm run dev` to restart automatically when files change. Set the `PORT` environment variable to use a different port.

## File organization

- `server.js` contains the routes, programme data and middleware.
- `public/index.html` contains the programme page and route buttons.
- `public/styles.css` styles the page.
- `public/app.js` sends requests and displays responses.
- `package.json` defines scripts and dependencies.
- `package-lock.json` records dependency versions.
- `.gitignore` excludes installed packages and environment files.

## Routes

| Method | Path | Response |
| --- | --- | --- |
| GET | / | Programme page |
| GET | /hello | Greeting as text |
| GET | /robots.txt | Plain text |
| GET | /old-page | 302 redirect to /hello |
| GET | /api/courses | Course list |
| GET | /api/status | Process status, Node version and uptime |
| GET | /api/headers | Request User-Agent and Accept values |
| POST | /api/subscribe | 201 with subscription confirmation |
| GET | /api/admin | 403 with an error |
| GET | /api/stats | Request count |

Unknown API paths return a 404 JSON response. Other unknown paths return a 404 text response.


## Testing evidence

Captured with `curl --include` on port 51283. The commands below use that port.

```text
$ curl --include http://localhost:51283/api/courses
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 212
ETag: W/"d4-7wpPUTPr6WjGh54GniNz4U136PU"
Date: Sun, 20 Dec 2026 18:48:11 GMT
Connection: keep-alive
Keep-Alive: timeout=5

[{"id":"WEB101","title":"Foundations of HTTP & HTML","credits":6},{"id":"JS202","title":"Asynchronous JavaScript & ES Modules","credits":6},{"id":"SRV303","title":"Backend Architecture with Node.js","credits":9}]

$ curl --include -X POST http://localhost:51283/api/subscribe
HTTP/1.1 201 Created
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 19
ETag: W/"13-oWAPIqDXuocNexKhPYW9ayyk98c"
Date: Sun, 20 Dec 2026 18:48:11 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"subscribed":true}

$ curl --include http://localhost:51283/api/admin
HTTP/1.1 403 Forbidden
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 21
ETag: W/"15-TLNzmZqKxaTuFdX/dVWWPBu44/c"
Date: Sun, 20 Dec 2026 18:48:11 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Forbidden"}

$ curl --include http://localhost:51283/old-page
HTTP/1.1 302 Found
X-Powered-By: Express
Location: /hello
Vary: Accept
Content-Type: text/plain; charset=utf-8
Content-Length: 28
Date: Sun, 20 Dec 2026 18:48:11 GMT
Connection: keep-alive
Keep-Alive: timeout=5

Found. Redirecting to /hello

$ curl --include http://localhost:51283/api/missing
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 21
ETag: W/"15-bm7tJgu8FHlq5QU+Y6gDxOGPfRc"
Date: Sun, 20 Dec 2026 18:48:11 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Not found"}

$ curl --include http://localhost:51283/missing
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Type: text/plain; charset=utf-8
Content-Length: 20
ETag: W/"14-uqvetqrE8oeY4r2Xn8/CTahXnYE"
Date: Sun, 20 Dec 2026 18:48:11 GMT
Connection: keep-alive
Keep-Alive: timeout=5

404 - Page not found
```

## Middleware and counting

The logger runs first so every arrival gets a timestamp, method and URL in the console. The counter runs next, before static files and routes, so it includes page requests, assets, redirects, errors and the stats request itself. Both call `next()` to pass control onward. The count resets when the process restarts.

## Reasoning questions

### 1. Route order

I moved the fallback before the route handlers in a temporary copy and requested `/hello` and `/api/courses`. Both returned 404 even though the routes existed. The fallback sent a response before Express reached the matching handlers, so I restored it to the end.

### 2. Middleware

I removed `next()` from the logger in a temporary copy and opened the page in headless Edge. The browser produced an empty document, and curl timed out without receiving a response. The server printed a log line for each request, but the handlers never ran because the logger neither responded nor passed control onward.

### 3. Status codes

The subscribe route uses 201 to indicate the simulated subscription was created. A missing page gets 404 so clients can tell that the requested resource was not found. Returning 200 would describe the request as successful even when the page is absent.

### 4. Configuration

The environment variable lets the host choose a port without editing the code. The fallback makes local development convenient when no port is supplied.

### 5. Dependencies

The installed packages can be recreated from the lockfile and would add many generated files to Git. After cloning, a teammate runs `npm ci` in the project directory and then `npm start`.

### 6. Same origin

Opening the HTML file directly gives it a file URL, so the root-relative API paths no longer resolve to the running server. Browsers also apply the same-origin policy to requests between origins. Serving the page and API from the same address makes the relative requests resolve correctly.

## Self-study notes

The [Node process documentation](https://nodejs.org/api/process.html) describes `process.version` and `process.uptime()`. The status route uses them for the running Node version and elapsed seconds.

The [Express 5 documentation](https://expressjs.com/en/5x/api/) describes response methods and static file serving. I used `res.type("text/plain")` for robots.txt and `express.static` for the page assets.

The [JSON.stringify documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) explains its indentation argument. The browser uses two spaces to make JSON responses readable.

## Challenges faced

The stylesheet and browser script were originally in nested folders, so their URLs did not match their locations. Moving them into `public/` fixed the paths. I also checked that the server could serve the page when started from another working directory.
