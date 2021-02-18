**bbb-wss-proxy**

1. Usage

   From a Big Blue Button session, "share remote desktop" and use the URL `wss://BBB_SERVER/proxy/{jwt}`.
   Replace `BBB_SERVER` with the DNS name of your Big Blue Button server,
   but type the string `{jwt}` into the URL just like it appears - those five characters.

   See [(`{jwt}` - why is this needed?`)](JWT)

   Use whatever password is required for your VNC desktop, which (by default) should be listening
   on port 5900 on the Big Blue Button server.

   To change that default, edit `/etc/default/bbb-wss-proxy` and set `DEFAULT_TARGET`.

   If the `ALLOWED_TARGETS` option is set in that file, users can specify the target they wish
   to connect to using a URL of the form `wss://BBB_SERVER/proxy/{jwt}?target=HOST:PORT`

   Default is to prohibit target overrides.
