### Functionality
The Remote Input Plugin allows the remote device to control the mouse and send keyboard events to your desktop.

### Known Issues
* This plugin uses the Accessibility Bus which is known to stop or fail to start causing this plugin to fail to load or function. The only known fix is to restart your session.
* This plugin uses AT-SPI to control the mouse and keyboard and may not work well or at all under Wayland.
  * [Accessibility + Wayland](https://wiki.gnome.org/Accessibility/Wayland)
  * [Bug 709999 - Wayland: Mouse event synthesis is not working](https://bugzilla.gnome.org/show_bug.cgi?id=709999)

### Planned Features
While currently not possible, there is support in the Beta Tester's version of the KDE Connect Android app for sending keyboard events from the desktop to an Android device.