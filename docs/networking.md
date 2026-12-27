# Networking

Checked 2026-12-27 against [Networking](https://hub.evenrealities.com/docs/build/networking) and SDK 0.0.16. Verify hardware-specific behaviour on G2.

Apps use the network like any web page – `fetch()`, `XMLHttpRequest`, WebSockets – from the WebView on the phone. Every request must pass **two independent checks**:

1. **Even whitelist.** The destination origin must be in the `network` permission's `whitelist` in `app.json`. The Even Realities App blocks anything else before it leaves the WebView.
2. **Browser CORS.** The WebView (Chromium on Android, WKWebView on iOS) enforces normal CORS. The server must return the right `Access-Control-Allow-*` headers.

**The whitelist does not bypass CORS.** "Works on localhost, fails in the WebView" is almost always a CORS problem on the remote server.

## Declaring the whitelist

```json
"permissions": [
  {
    "name": "network",
    "desc": "Fetches weather data and stores preferences in the cloud.",
    "whitelist": ["https://api.weather.com", "https://prefs.example.com"]
  }
]
```

- One entry per origin, written in full (`https://api.example.com`). No bare hostnames, no wildcards.
- HTTPS in production; plain `http://` is only useful against a LAN dev server.
- Changing the whitelist requires re-packing and re-uploading.

## Server-side CORS

Minimum response header:

```
Access-Control-Allow-Origin: *
```

For JSON bodies, custom headers or methods other than GET/POST, also answer the preflight:

```
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 86400
```

If you can't change a third-party API's CORS, proxy it through a server you control (this also keeps API keys out of the `.ehpk`) and whitelist the proxy's origin.

## Debugging checklist

1. Is the origin in `whitelist`? Re-pack and re-upload after changing it.
2. Does the response carry `Access-Control-Allow-Origin`?
3. Does the `OPTIONS` preflight return 2xx with the right `Allow-Methods` / `Allow-Headers`?
4. Does the same request work with `curl`? A successful curl request checks reachability. Compare browser preflight, credentials, HTTP status, origin and response headers separately.

## Limits

- Do not depend on network delivery during suspension. Requests may stall. WebSockets usually drop on Android. Reconnect on resume (see [background lifecycle](background-lifecycle.md)).
- [Widget notifications](packaging.md#widgets-and-notifications) use host polling, separate from WebView networking.
- No `window.open(url, '_system')` equivalent to open the system browser (yet).
