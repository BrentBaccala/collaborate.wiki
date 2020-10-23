`gnome-shell`, the GNOME3 window manager, doesn't work
with VNC servers because they don't implement the
X keyboard extension, and it errors out like this:

```
BrentBaccala@max:~$ gnome-shell
xkbcommon: ERROR: xkb_x11_keymap_new_from_device: illegal device ID: -1
xkbcommon: ERROR: xkb_x11_state_new_from_device: illegal device ID: -1
Segmentation fault
```

In Ubuntu 16, you can start the `gnome-settings-daemon` by hand
to make the `gsettings` work for setting menu fonts:

```
gsettings set org.gnome.desktop.interface font-name 'Monospace 16'
gsettings set org.gnome.desktop.interface monospace-font-name 'Monospace 16'
```

In Ubuntu 18, `gnome-terminal`'s copy-and-paste features don't work,
probably because they require some kind of support from `gnome-shell`,
so I'm currently using the `tilda` terminal emulator.  I haven't
figure out how to set the menu fonts in Ubuntu 18.

I'm currently using the FVWM2 window manager to manage the
system's virtual desktops.

You need to remove the `gnome-session-bin` package to start the
default window manager (FVWM2 in our case) instead of the GNOME
session manager, which will error out and leave you a useless desktop
with no windows and no window manager.

While FVWM2 is an older window manager, it's heavily customizable,
which suits our purposes well.  Some of its features that I currently
use are its layering ability (to put screenshares on top), its ability
to move windows on and off the screen (to hide windows when doing a
screenshare, or in "teacher mode"), and its ability to execute
arbitrary shell functions while passing in a window's title (to handle
mouse clicks on the miniaturized windows).

"Teacher mode" and screenshares, in particular, are implemented with
heavy support from FVWM2, so while another window manager could be
used, it would take some time to figure how to re-implement these
functions.

Currently, I recommend using the following one-line FVWM config,
and putting this one line in `/etc/skel/.fvwm/config` so that
new user accounts use it by default:

   `PipeRead 'python3 -m vnc_collaborate print fvwm_config'`

When run, this will detect if the current user is in the `bigbluebutton`
group, and present the teacher controls if so.  You need to be in
the `bigbluebutton` group to get access to the VNC desktop sockets
and `.Xauthority` files to 

Otherwise, you get the student controls, which are fairly standard.

The current teacher controls are:

- "Teacher Mode", which shifts the
  desktop into a view showing all of the other desktops

- "Screenshare", which projects the teacher's desktop to all of the
  other desktops.

  A small button appears in the top-right corner during a screenshare.
  Click it to end the screenshare.

- "Undeaf all students", in case they were deafed in "teacher mode".

Once in "Teacher Mode", you can click on any student desktop to connect
to that student desktop.  Press "ALT-SHIFT-Q" to disconnect and return
to teacher mode.

If the student was deafed, they will be
undeafed for the duration of the connection, then re-deafed when
you disconnect.

No students are currently deafed by default, but there is an option
in the menu to "Deaf all students".

You can also screenshare a single student's screen to all of the
students by right-clicking on the student's screen and selecting
the screenshare option.  Like the teacher screenshare, a button
will appear in the top-right corner to end the screenshare
(only visable and usable by the teacher).

Multiple teachers aren't really supported yet.
