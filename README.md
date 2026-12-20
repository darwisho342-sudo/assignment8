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
