### Functionality
The Locate Device plugin allows you to make a remote device ring to help quickly locate it. It also allows remote devices to do the same.

![Locate Device plugin as seen in the Device Menu][device-menu-locate]

### Dependencies

In order for remote devices to make the local device audibly ring you must have either [GSound][gsound]
  * Fedora: `gsound`
  * Ubuntu: `gir1.2-gsound-1.0`

Or the [libcanberra][libcanberra] tool `canberra-gtk-play`
  * Fedora: `libcanberra-gtk3`
  * Ubuntu: `gnome-session-canberra`

[device-menu-locate]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-menu-locate.png
[gsound]: https://wiki.gnome.org/Projects/GSound
[libcanberra]: http://0pointer.de/lennart/projects/libcanberra/