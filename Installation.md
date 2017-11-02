The extension is not yet available on the official extension website. The ***latest stable release*** can be found in the [releases page][releases].

## Building from Git
The master branch of this repository is usually fairly stable, but may contain some features still in development or unpolished user interface elements. If that's okay, you can build and install from git with [Meson](http://mesonbuild.com):

    git clone https://github.com/andyholmes/gnome-shell-extension-gsconnect.git
    meson gnome-shell-extension-gsconnect/ build
    cd build
    ninja install-zip

## Dependencies

This extension does not depend on an external program such as KDE Connect, MConnect or GConnect.

* Gnome Shell 3.24+

  While this extension may work on some older versions of Gnome Shell, they are [not supported](Frequently-Asked-Questions#can-you-support-gnome-shell-version-x).

* OpenSSL

  It's very likely you have this installed, but it's worth mentioning because of how central it is to the KDE Connect protocol.

* SSHFS

  Like KDE Connect, this extension uses SSHFS to mount remote device filesystems. Users of Arch-based distributions in particular, have reported that `sshfs` is not generally installed by default and must be installed manually.

* [Nautilus Integration](Preferences#nautilus-integration)
  * Fedora: `nautilus-python`, `nautilus-extensions`
  * Ubuntu: `python-nautilus`, `gir1.2-nautilus-3.0`

* [SMS Contact Auto-Completion](SMS#contact-auto-completion)

  Either [Folks][folks] which supports Evolution and Gnome Online Accounts (eg. Google Contacts, NextCloud):
    * Fedora: `folks`,
    * Ubuntu: `libfolks-dev`, `libfolks-eds`

  Or Google Contacts via [Gnome Online Accounts][goa]
    * Fedora: `gnome-online-accounts`, `libgdata`
    * Ubuntu: `gir1.2-goa-1.0`, `gir1.2-gdata-0.0`

[releases]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases
[folks]: https://wiki.gnome.org/Projects/Folks
[goa]: https://help.gnome.org/users/gnome-help/stable/accounts.html