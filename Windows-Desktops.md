**Windows Desktops in the Grid**

You can put a Windows desktop into the grid view of your BigBlueButton server by replacing a student user's `~/.xsession` with an `xfreerdp` invocation.  The student user gets no Linux desktop at all — instead, their VNC session is a full-screen RDP connection to a Windows host.  The desktop appears in the grid alongside the local Linux student desktops and is fully interactive.

This works with the standard BBB collaborate VNC setup; no new packages or services are required on the BBB server beyond the FreeRDP client.

For VNC desktops served from another *Linux* server, see [Remote-Desktops](Remote-Desktops) instead.

## Setup

1. On the BBB server, install the FreeRDP X11 client:

   ```
   sudo apt install freerdp2-x11
   ```

1. Create a student user account if it doesn't already exist:

   ```
   sudo adduser <STUDENT>
   ```

1. Replace `~<STUDENT>/.xsession` with an RDP launcher:

   ```sh
   #!/bin/sh

   HOST=<windows-host>
   USER=<windows-user>
   PW='<windows-password>'
   WxH=$(xrandr | grep '*' | awk '{print $1}')

   while true; do
       xfreerdp /v:$HOST /u:$USER /p:"$PW" /size:"$WxH" /cert:ignore
       sleep 5
   done
   ```

   Make sure the file is owned by the student user and executable
   (`chmod +x ~<STUDENT>/.xsession`).

   The `while` loop keeps the X session alive across RDP disconnects.  Without it, `xfreerdp` would exit on disconnect (e.g. after an AWS hibernate/wake cycle), the X session would end, and the desktop would vanish from the grid.  With the loop, the desktop stays in the grid and `xfreerdp` reconnects automatically.  By default Windows preserves the user's session across RDP disconnects, so any open applications are still there after reconnection.

The Windows desktop will appear in the grid the next time the student's VNC session is opened.

If you're using [bbb-auth-jwt](https://github.com/BrentBaccala/collaborate/tree/main/bbb-auth-jwt), the simplest way to open the session is to generate a login link for the student user and visit it once:

```
bbb-mklogin -e never <STUDENT>
```

Opening that URL starts the student's VNC desktop, which launches `xfreerdp` and connects to the Windows host.  Because student desktops are persistent, you only need to do this once to bring the desktop up — it will continue to appear in the grid afterwards without needing to revisit the link.

## Getting the Windows Administrator password (AWS)

For Windows Server instances launched on AWS EC2, retrieve the Administrator password using the launch keypair:

```
aws ec2 get-password-data \
  --instance-id <i-xxxxxxxxxxxxxxxxx> \
  --priv-launch-key <path-to-launch-keypair.pem> \
  --query PasswordData --output text
```

The private key must be in PEM format (first line `-----BEGIN RSA PRIVATE KEY-----`).  Newer OpenSSH-format keys (`-----BEGIN OPENSSH PRIVATE KEY-----`) can be converted with `ssh-keygen -p -m PEM -f <copy-of-key>`.

If `PasswordData` is empty, the instance hasn't generated it yet — wait a couple of minutes after launch.

## How it works

When the student's X session starts, it sources `~/.xsession` as usual.  Normally that script would launch a window manager; here it `exec`s `xfreerdp` instead, which opens an RDP connection to the Windows host and renders it full-screen on the X display.  `teacher_desktop` includes the student's VNC socket in the grid the same way it does any other student desktop — it does not know or care that the contents are an RDP session rather than a native Linux desktop.

`xrandr` is used to size the RDP window to the VNC display geometry.  `/cert:ignore` accepts the Windows host's self-signed RDP certificate.

## Multiple Windows desktops

Repeat the setup for additional student users, pointing each `~/.xsession` at a different Windows host (or different Windows user on the same host).
