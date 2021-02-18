**`{jwt}` - why is this needed?**

The WebSocket protocol allows for Authentication headers, but none of today's web browsers
provide a means to set an Authentication header (or any other header, for that matter)
in a WebSocket connection.

Therefore, the only way to authenticate a WebSocket session is to embed the authentication
information in the URL.

This is less than ideal, for a variety of reasons, but for the moment, we're stuck with it.

The Big Blue Button remote desktop extension recognizes the special five-character string `{jwt}`
in a URL and replaces it with a JSON Web Token identifying the BBB user as its subject,
and signed with the BBB server's API key.

Both of our VNC services ([bbb-wss-proxy](Proxy) and [bbb-vnc-collaborate](Collaborate)) use this method to authenticate
BBB users.
