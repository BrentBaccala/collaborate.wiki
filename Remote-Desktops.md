**Remote Desktops from Another Server**

You can display VNC desktops from a remote server (Server B) in the grid view of your BigBlueButton server (Server A).  Remote desktops appear alongside local student desktops in the grid and are fully interactive — clicking on one zooms in and lets you work on it, just like a local desktop.

This uses SSH tunnels to forward VNC UNIX sockets from Server B into `/run/vnc/` on Server A, where `teacher_desktop` picks them up automatically.

For Windows desktops in the grid, see [Windows-Desktops](Windows-Desktops) instead.

## Packages

Two new packages support this feature:

- **`vnc-desktop`** — installed on Server B (the remote server).  Provides a systemd service template that starts VNC desktops using `machinectl shell` for proper GNOME session support.  Does not require BigBlueButton.

- **`vnc-tunnel`** — installed on Server A (the BBB server).  Provides a systemd service template that maintains SSH tunnels to remote VNC sockets, with automatic reconnection on failure.

## Setup: Server B (remote desktop server)

1. Add the freesoft.org apt repository (see [Install](Install) step 4).

1. Install the packages:

   ```
   sudo apt install vnc-desktop freesoft-gnome-desktop
   ```

1. Create user accounts for each desktop:

   ```
   sudo useradd -m -s /bin/bash student1
   ```

1. Start and enable desktops:

   ```
   sudo systemctl start vnc-desktop@student1
   sudo systemctl enable vnc-desktop@student1
   ```

   This starts a VNC desktop for `student1` with a UNIX socket at `/run/vnc/student1`.

## Setup: Server A (BBB server)

1. Install the tunnel package:

   ```
   sudo apt install vnc-tunnel
   ```

1. Create a local user to run the SSH tunnels:

   ```
   sudo useradd -m -s /bin/bash tunneluser
   ```

   Any local account works as `LOCAL_USER` — a dedicated `tunneluser` is one convenient pattern when you're running many tunnels, but you can equally reuse an existing local account (for example, one whose name matches `REMOTE_USER`).  The only requirement is that the account has ssh-key access to the remote user.

1. Set up SSH key authentication.  Generate a key for the tunnel user and copy it to the remote user on Server B:

   ```
   sudo -u tunneluser ssh-keygen -t ed25519 -N ""
   ```

   Add the public key to `~student1/.ssh/authorized_keys` on Server B.

1. Test the SSH connection:

   ```
   sudo -u tunneluser ssh student1@serverB.example.com echo "works"
   ```

   Accept the host key when prompted.

1. Create a tunnel configuration file at `/etc/vnc-tunnel/student1@serverB.conf`:

   ```
   REMOTE_HOST=serverB.example.com
   REMOTE_USER=student1
   REMOTE_SOCKET=/run/vnc/student1
   LOCAL_SOCKET=/run/vnc/student1@serverB
   LOCAL_USER=tunneluser
   ```

1. Start and enable the tunnel:

   ```
   sudo systemctl start vnc-tunnel@student1@serverB
   sudo systemctl enable vnc-tunnel@student1@serverB
   ```

   The remote desktop should now appear in the grid view as `student1@serverB`.

## How it works

```
Server A (BBB)                          Server B (remote)
┌─────────────────┐                    ┌─────────────────┐
│                  │   SSH tunnel       │                  │
│ /run/vnc/        │◄──────────────────│ /run/vnc/        │
│  student1@serverB│   (UNIX socket    │  student1        │
│  (forwarded)     │    forwarding)    │  (VNC server)    │
│                  │                    │                  │
│ teacher_desktop  │                    │ vnc-desktop@     │
│  picks it up     │                    │  student1.service│
│  in the grid     │                    │  (machinectl)    │
│                  │                    │                  │
│ vnc-tunnel@      │                    │                  │
│  student1@serverB│                    │                  │
│  .service        │                    │                  │
└─────────────────┘                    └─────────────────┘
```

- The tunnel service on Server A maintains an SSH connection to Server B, forwarding the remote VNC UNIX socket to a local socket in `/run/vnc/`.
- The socket is named `user@host` to avoid collisions with local desktops.
- `teacher_desktop` scans `/run/vnc/` and includes any valid socket in the grid.
- The tunnel auto-reconnects on failure (e.g., after hibernate/wake cycles on EC2).
- Socket permissions are set to `bigbluebutton` group so the teacher desktop can read them.

## Multiple desktops

To add more remote desktops, create additional config files and services:

```
# /etc/vnc-tunnel/student2@serverB.conf
REMOTE_HOST=serverB.example.com
REMOTE_USER=student2
REMOTE_SOCKET=/run/vnc/student2
LOCAL_SOCKET=/run/vnc/student2@serverB
LOCAL_USER=tunneluser
```

```
sudo systemctl enable --now vnc-tunnel@student2@serverB
```

## Display modes

In `all` display mode (the default), remote desktops appear alongside all local desktops.  In `current_meeting` mode, only desktops belonging to BBB meeting participants are shown — remote desktops will not appear since they are not BBB participants.
