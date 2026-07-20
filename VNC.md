Many different choices exist for VNC servers and clients.  Both are used as part
of this system.

We have a built-in Javascript VNC client (noVNC) on BigBlueButton
that connects to VNC servers, but we don't use the standard
VNC authentication.  Instead, the BigBlueButton server provides
a session token
that identifies the BigBlueButton user.

We also need VNC clients running on the server to create the "teacher
mode" view where you can see all of the student desktops.  There are
authentication issues there too, because the teacher needs
permission to view and work on student desktops.  We also use the same
feature to screenshare a student or teacher desktop to all of the
students.  There's another authentication issue there.
In addition to needing permission to view the shared desktop, we also
need permission to put windows (i.e, the screenshare) onto
student desktops.

I currently use `tigervnc` to create the student desktops, since it
supports UNIX domain sockets, which lets us give permission
to anybody in the `bigbluebutton` group to access other desktops.
These sockets are created in the `/run/vnc` directory.

We also set permissions on the student's `.Xauthority` files to allow
the `bigbluebutton` group to open windows on the desktops.

I currently use the `ssvnc` viewer to create the screenshares and
to "connect" teachers to individual student desktops (i.e, by
putting a fullscreen ssvnc viewer on the teacher desktop, connected
to the student desktop).

In short,

1. `noVNC` viewer embedded into BigBlueButton
1. `tigervnc` server to create the desktops
1. `ssvnc` viewer to project one desktop onto another

## The `tigervncserver` wrapper (a vendored fork)

The `tigervnc` servers above are **not** started with the stock
`/usr/bin/tigervncserver`.  We ship a vendored, forked copy of the older
TigerVNC/Debian `vncserver` perl wrapper at
`vnc_collaborate/tigervncserver.pl`, installed as package data of
`python3-vnc-collaborate` and invoked as
`python3 -m vnc_collaborate tigervncserver`.

It is used in **two** places, both from `vnc_collaborate/websockify.py`:

- **Per-connection overlays** — a fresh Xvnc launched by `socat` on each
  browser websocket, running `student_desktop` or `teacher_desktop` as its
  xstartup.  These speak the RFB protocol over **stdin/stdout** (`-inetd`).
- **Persistent desktops** — the long-lived Xvnc that runs the user's GNOME
  session on `/run/vnc/USER`, started via `machinectl shell USER@.host`
  (which gives GNOME a proper logind session) with `-rfbunixpath`.

We fork the wrapper because the stock script assumes a TCP-listening Xvnc:
it waits for a 5900+n port to come up and probes that range for
availability.  Our servers listen only on **UNIX domain sockets** (or on
stdio in `-inetd` mode — see [Development](Development)), so those
waits/probes had to be removed, and a `-quiet` mode was needed so the
script's normal chatter doesn't corrupt the RFB stream on stdin.  The
modern 2021+ `/usr/bin/tigervncserver` rewrite still has the
`-rfbunixpath`-vs-TCP-wait bug, which is why we keep our own copy.

**The authoritative list of local modifications lives in the source, not
here** — see the `LOCAL MODIFICATIONS` block at the top of
`vnc_collaborate/tigervncserver.pl`, and `git log --
vnc_collaborate/tigervncserver.pl` for the full rationale and diffs.  In
summary, the fork:

- runs Xvnc in `-inetd` mode without waiting for a TCP socket, and adds a
  `-quiet` switch so startup messages don't corrupt RFB-over-stdin;
- skips the TCP-port availability probes (5900+n), since we use UNIX sockets;
- doesn't wait for a TCP listen port when `-rfbunixpath` is given (the stock
  wrapper's failure to do this is the reason we fork);
- works around `xauth` resetting `.Xauthority` permissions, so the
  `bigbluebutton` group can still open windows on student desktops;
- drops `vncconfig` from the default xstartup, and the removed `-rfbwait`
  option (gone in tigervnc 1.12+);
- allows X display numbers 100–199 (hosts with 50+ virtual desktops);
- adds a no-argument **`-blank-name`** option that forces an empty RFB
  desktop name.  This is passed on the **overlay** spawn only, to stop the
  moderator user-list "which desktop are you viewing" label from briefly
  flashing tigervncserver's default name (`HOST:display (user)`) each time a
  user connects.  A no-argument flag is required because the overlay command
  is word-split by `socat`'s `EXEC:` address, which cannot carry an empty
  `-name ""` token.

**Reference list of known VNC software**

- **TightVNC**

  Hosted at https://tightvnc.com

- **Enhanced TightVNC Viewer**

  Home page: http://www.karlrunge.com/x11vnc/ssvnc.html

  Available in Ubuntu repository as package `ssvnc`.

  Adds a `-scale` option (critical for the "teacher mode" view) that isn't available in the TightVNC viewer.

  It also allows connections to be made to UNIX domain sockets or the stdin of arbitrary programs.

- **TurboVNC**

  Adds authentication options to the server that might be of use to us.

  The client is Java-based and I currently can't see how to set its X11 tookit options (geometry and title),
  which are required when creating the "teacher mode" view.

- **TigerVNC**

  What we now use for all of the desktops (see above), via a vendored fork of
  its `vncserver` wrapper.  It supports UNIX domain sockets directly
  (`-rfbunixpath`), so the persistent desktops listen only on `/run/vnc/USER`
  with no TCP port, and we don't need an access-list entry to keep clients off
  the VNC TCP ports.

  It does **not** remove the need for `socat`, though: `websockify` can't drive
  a program over a pipe (inetd-style), so `socat` still bridges each browser
  websocket's UNIX socket to the per-connection Xvnc's stdin/stdout.

  Has support for a `-pam_service` option (unused — we authenticate with the
  BigBlueButton session token, not PAM).

- **noVNC**

  JavaScript VNC client, embedded into BigBlueButton.

  Its current version only supports authentication types 1 (no auth),
  2 (VNC auth), 16 TightVNC (only sub-types NOAUTH and VNCAUTH), and
  22 XVP (little information; might be a variant of type 2 VNC auth).

  see https://vncdotool.readthedocs.io/en/0.8.0/rfbproto.html#tight-security-type

  In particular, it does not support the UNIX Login TightVNC sub-type, which is what the TurboVNC server
  requires (or VeNCrypt Plain (type 19)) for PAM authentication.
