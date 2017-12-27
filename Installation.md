This extension has not been reviewed on the official extensions website, but is considered a stable replacement for KDE Connect on Gnome Shell. Stable releases are available for download on the [releases page][releases].

## Installing from Zip
As of 3.26, Gnome Tweaks can no longer install extensions from Zip files. You can install the zip using the following commands:

    mkdir -p ~/.local/share/gnome-shell/extensions
    unzip -o gsconnect.andyholmes.github.io.zip -d ~/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io

## Building from Git
The master branch of this repository is usually fairly stable, but may contain some features still in development or unpolished user interface elements. If that's okay, you can build and install from git with [Meson](http://mesonbuild.com):

    git clone https://github.com/andyholmes/gnome-shell-extension-gsconnect.git
    meson gnome-shell-extension-gsconnect/ build
    cd build
    ninja install-zip

## Dependencies

This extension does not depend on an external program such as KDE Connect, MConnect or GConnect.

* Gnome Shell >= 3.24 (GJS >= 1.48)

  Versions of Gnome Shell older that 3.24 or GJS older than 1.48 are [not supported](Frequently-Asked-Questions#can-you-support-gnome-shell-version-x).

* [Browse Files](Browse-Files-Plugin)

  `sshfs` is required to mount remote device filesystems and the plugin can not be enabled without it.

* [Contacts Integration](Telephony#contacts-integration)

  Either [Folks][folks] which supports Evolution and Gnome Online Accounts (eg. Google Contacts, NextCloud):
    * Fedora: `folks`,
    * Ubuntu: `libfolks-dev`, `libfolks-eds25`

  Or Google Contacts via [GData][gdata] and [Gnome Online Accounts][goa]
    * Fedora: `gnome-online-accounts`, `libgdata`
    * Ubuntu: `gir1.2-goa-1.0`, `gir1.2-gdata-0.0`

* [Nautilus Integration](Preferences#nautilus-integration)
  * Fedora: `nautilus-python`, `nautilus-extensions`
  * Ubuntu: `python-nautilus`, `gir1.2-nautilus-3.0`

* [Remote Input](Remote-Input-Plugin)

  `xdotool` is required for scrolling and dragging/drag'n'drop due to Atspi limitations and lack of XInput introspection for GJS.

* Themed Sound Effects

  Either [GSound][gsound]
    * Fedora: `gsound`
    * Ubuntu: `gir1.2-gsound-1.0`

  Or the [libcanberra][libcanberra] tool `canberra-gtk-play`
    * Fedora: `libcanberra-gtk3`
    * Ubuntu: `gnome-session-canberra`

[releases]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases
[folks]: https://wiki.gnome.org/Projects/Folks
[gdata]: https://wiki.gnome.org/Projects/libgdata
[goa]: https://help.gnome.org/users/gnome-help/stable/accounts.html
[libcanberra]: http://0pointer.de/lennart/projects/libcanberra/
[gsound]: https://wiki.gnome.org/Projects/GSound