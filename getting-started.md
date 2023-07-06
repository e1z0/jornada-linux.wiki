# Getting Started With Freshly Installed Linux

## User information

```
Username: user
Password: u$er
root password: r00t
```

## Other notes

My rootfs includes a few pre installed packages: ssh, fluxbox, apmd, wireless-tools, netsurf, lynx, ftp, hostap-utils, xinput, pcmanfm, wpasupplicant, leafpad, xinput-calibrator.

There are 2 virtual consoles, you can switch with **Alt**+Internet Explorer key(**F1**) and **Alt**+Mail key(**F2**)

You can start the X server / fluxbox with:
```
startx
```

Notes about fluxbox: I forgot to edit the keys file in the directory ~/.fluxbox

For example with vi: `vi ~/.fluxbox/keys`

The first 3 config lines have to be edited like this:
```
# click on the desktop to get menus
OnDesktop Mouse1 :HideMenus
OnDesktop Mouse2 :WorkspaceMenu
OnDesktop Mod1 Mouse1 :RootMenu
```
Then you can open the RootMenu with **Alt** + **Tap** on the screen! And let it disappear with a single tap on the screen somewhere else.

**Mod1** is the key **Alt** on your keyboard. You can open the console (xterm) with **Alt+F1** (which is the Internet Explorer button) and fbrun (like the “run” window in the Windows world) with **Alt+F2** (the mail button).

You can also use **Alt + Click** and hold on the screen to grab and move a window. So you can access the maximise button for the application being displayed.

**Ctrl+Alt+del** quits fluxbox and brings you back to the shell.

Right click I currently try to get a tool working that emulates a [right click](https://web.archive.org/web/20211128142308/https://github.com/PeterCxy/evdev-right-click-emulation).

You can display the battery status with:
```
apm
```
You can adjust display brightness and contrast with a value between 0 and 255
```
echo 255 > /sys/class/backlight/s1d13xxxfb/brightness
echo 115 > /sys/devices/platform/jornada_lcd/lcd/s1d13xxxfb/contrast 
```
You can turn the backlight off with:
```
echo 4 > /sys/devices/platform/jornada_lcd/lcd/s1d13xxxfb/bl_power
```
On:
```
echo 0 > /sys/devices/platform/jornada_lcd/lcd/s1d13xxxfb/bl_power
```