# simple-node-proxy

A one-route Express service that relays a single upstream stream URL to a browser.

Some streaming panels answer only clients that look like VLC and that send the panel's
own `Referer`. A browser cannot set either header, so this proxy fetches the stream with
those headers attached and pipes the response back with `Access-Control-Allow-Origin: *`
so a web player can play it.

## Endpoint

```
GET /proxy?url=<encoded stream url>
```

- `400 Missing URL` when the `url` parameter is absent.
- `500 Stream relay error` when the upstream request fails.
- Otherwise the upstream body is streamed back with the upstream `Content-Type`.

## Stack

- Node.js
- Express 4
- node-fetch 2

## Run

```bash
npm install
npm start          # listens on PORT, default 3000
```

Then point a player at:

```
http://localhost:3000/proxy?url=<encoded stream url>
```

## Notes

- The `User-Agent`, `Referer` and `Origin` headers are hardcoded for one panel
  (`mvo25.in`); change them for a different source.
- The endpoint is open: anyone who can reach it can relay through it. Keep it on a
  private host or put a token check in front of it before exposing it.
- No caching, no range-request handling, no retry logic; it is a thin relay.
