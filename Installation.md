Most users should install GSConnect from the [GNOME Shell Extensions website][ego-install] and will want to start by connecting an Android Device. The following steps will guide you through that process.

1) Install GSConnect from the [GNOME Shell Extensions website][ego-install], and once the service has started an icon will appear in the status area.
3) Install the KDE Connect Android App on your device from [Google Play][google-play] or [F-Droid][f-droid].
4) Open the App and tap *Pair new device* in the sidebar.
5) You should see a device named **GSConnect** under *Available Devices*. If not, ensure both devices are connected to the same local network and swipe down to refresh.
6) Tap on **GSConnect** and then tap *Request Pairing*.
5) A notification will appear in Gnome giving you 30 seconds to complete the pairing process by clicking "Accept".

Your Android device is now paired to your desktop and will remain paired when connected to the same local network. You can now [configure](Preferences) your device and plugins.

Please the [FAQ](Frequently-Asked-Questions) in the Wiki for answers to common questions before [opening an issue][git-issue] to report a problem or request a new feature.

## Installing from Zip
As of 3.26, Gnome Tweaks can no longer install extensions from Zip files. You can install the [latest stable release][latest-release] from Zip using the following commands:

```sh
mkdir -p ~/.local/share/gnome-shell/extensions
unzip -o gsconnect.andyholmes.github.io.zip -d ~/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io
```

* Xorg users can restart Gnome Shell using <kbd>Alt</kbd> + <kbd>F2</kbd> then `restart`
* Wayland users must log out and log back in.

## Building from Git
The master branch of this repository is usually fairly stable but may contain some features still in development or unpolished user interface elements. If that's okay, you can build and install from git with [Meson](http://mesonbuild.com):

    git clone https://github.com/andyholmes/gnome-shell-extension-gsconnect.git
    meson gnome-shell-extension-gsconnect/ build
    mkdir -p ~/.local/share/gnome-shell/extensions
    cd build
    ninja install-zip

## Dependencies

This extension does not depend on an external program such as KDE Connect, MConnect or GConnect.

* Gnome Shell >= 3.24 (GJS >= 1.48)

  Versions of Gnome Shell older than 3.24 or GJS older than 1.48 are [not supported](Frequently-Asked-Questions#can-you-support-gnome-shell-version-x).

* [Browse Files](Browse-Files-Plugin)

  `sshfs` is required to mount remote device filesystems and the plugin cannot be enabled without it.

* [Contacts Integration](Telephony-Plugin#contacts-integration)

  Either [Folks][folks] which supports Evolution and Gnome Online Accounts (eg. Google Contacts, NextCloud):
    * Fedora: `folks`,
    * Ubuntu: `libfolks-dev`, `libfolks-eds25`

  Or Google Contacts via [GData][gdata] and [Gnome Online Accounts][goa]
    * Fedora: `gnome-online-accounts`, `libgdata`
    * Ubuntu: `gir1.2-goa-1.0`, `gir1.2-gdata-0.0`

* [Nautilus Integration](Preferences#nautilus-integration)
  * Fedora: `nautilus-python`, `nautilus-extensions`, (F28: `python2-gobject`)
  * Ubuntu: `python-nautilus`, `gir1.2-nautilus-3.0`

* Themed Sound Effects

  Either [GSound][gsound]
    * Fedora: `gsound`
    * Ubuntu: `gir1.2-gsound-1.0`

  Or the [libcanberra][libcanberra] tool `canberra-gtk-play`
    * Fedora: `libcanberra-gtk3`
    * Ubuntu: `gnome-session-canberra`

[ego-install]: https://extensions.gnome.org/extension/1319/gsconnect/
[google-play]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[f-droid]: https://f-droid.org/packages/org.kde.kdeconnect_tp/
[git-issue]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/

[latest-release]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases/latest

[folks]: https://wiki.gnome.org/Projects/Folks
[gdata]: https://wiki.gnome.org/Projects/libgdata
[goa]: https://help.gnome.org/users/gnome-help/stable/accounts.html
[libcanberra]: http://0pointer.de/lennart/projects/libcanberra/
[gsound]: https://wiki.gnome.org/Projects/GSound