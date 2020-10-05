Many different choices exist for VNC servers and clients.  Both are used as part
of this system.

We have a built-in Javascript VNC client (noVNC) on Big Blue Button
that connects to VNC servers, but we don't use the standard
VNC authentication.  Instead, the Big Blue Button server
embeds a JSON Web Token (RFC 7519) in the remote desktop
URL that identifies the Big Blue Button user.

We also need VNC clients running on the server to create the "teacher
mode" view where you can see all of the student desktops.  There are
authentication issues there too, because you want the teacher to have
permission to view and work on student desktops.  We also use the same
feature to screenshare a student or teacher desktop to all of the
students.  Again, there's an authentication issue - we want to
only allow other students to view the shared desktop, but we might
also want to allow all or some of them to work on the desktop.

I currently use `socat` to create UNIX domain sockets allow
teacher in the `bigbluebutton` group to access the student
VNC connections (which view the desktops), and set permissions on the student's
`.Xauthority` files to allow the `bigbluebutton` group
to open windows on the desktops.

I currently use the `ssvnc` viewer and the `tightvnc` server,
as well as the `noVNC` viewer that is embedded into Big Blue Button.

- **TightVNC**

  Hosted at https://tightvnc.com

- **TigerVNC**

  Has support for a `-pam_service` option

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

  Adds direct support for UNIX domain sockets, which would eliminate the need for using `socat` to
  relay UNIX domain connections to TCP sockets, nor would we need to add an access list entry
  preventing access to the VNC TCP ports.  Only available in the repository for Ubuntu 17+,
  so if we don't want to install it custom, would require Big Blue Button 2.3 and Ubuntu 18.

- **noVNC**

  JavaScript VNC client, embedded into Big Blue Button.

  Its current version only supports authentication types 1 (no auth),
  2 (VNC auth), 16 TightVNC (only sub-types NOAUTH and VNCAUTH), and
  22 XVP (little information; might be a variant of type 2 VNC auth).

  see https://vncdotool.readthedocs.io/en/0.8.0/rfbproto.html#tight-security-type

  In particular, it does not support the UNIX Login TightVNC sub-type, which is what the TurboVNC server
  requires (or VeNCrypt Plain (type 19)) for PAM authentication.
