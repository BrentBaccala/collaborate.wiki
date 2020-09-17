Many different choices exist for VNC servers and clients.  Both are used as part
of this system.

We have a built-in Javascript VNC client on Big Blue Button
that connects to VNC servers, but I want to do some kind of authentication
handshake between them so that Big Blue Button users can authenticate
into UNIX desktops without having to input an extra password.  That's
not working yet.

We also need VNC clients running on the server to create the "teacher
mode" view where you can see all of the student desktops.  There are
authentication issues there too, because you want the teacher to have
permission to view and work on student desktops.  We also use the same
feature to screenshare a student or teacher desktop to all of the
students.  Again, there's an authentication issue - we want to
only allow other students to view the shared desktop, but we might
also want to allow all or some of them to work on the desktop.

Right now, all of these issues are handled in a pretty poor way.
All of the VNC desktops must be configured with the same password,
so all of the students have access to all of the desktops, which
isn't really what we want.

I currently use the `ssvnc` viewer and the `tightvnc` server.

- **TightVNC**

  Hosted at [https://tightvnc.com]

- **TigerVNC**

  Has support for a `-pam_service` option

- **Enhanced TightVNC Viewer**

  Home page: [http://www.karlrunge.com/x11vnc/ssvnc.html]

  Available in Ubuntu repository as package `ssvnc`.

  Adds a `-scale` option (critical for the "teacher mode" view) that isn't available in the TightVNC viewer.

- **TurboVNC**

  Adds authentication options to the server that might be of use to us.

  The client is Java-based and I currently can't see how to set its X11 tookit options (geometry and title),
  which are required when creating the "teacher mode" view.
