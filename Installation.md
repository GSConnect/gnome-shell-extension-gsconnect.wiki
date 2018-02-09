This extension has not been reviewed on the official extensions website, but is considered a stable replacement for KDE Connect on Gnome Shell. Stable releases are available for download on the [releases page][releases].

## Installation and Pairing Instructions
The following steps will guide you on how to install GSConnect for Gnome.  This Gnome extension has not yet been published as an extension and requires manual installation.
1) On your Gnome desktop, download the [latest stable release][releases].
2) Follow the [standard install instructions][install_from_zip]. Once installed:

   * Gnome may ask you to restart Nautilus; and
   * In the Gnome system menu you will see a new "Mobile Devices" menu.  

3) On your mobile device, install the KDE Connect app from [Google Play][playstore] or [F-Droid][fdroid].
4) Open the KDE Connect app and you should see your "GSConnect" under "Available Devices".  Tap on this and the tap "Request Pairing".
5) A notification will appear in Gnome and request that you accept the pairing, click "Accept".

Your mobile device and your Gnome desktop are now paired and will remain paired when they are on the same network.  You can now [configure][configure] your device.

If you have any issues see the [Frequently Asked Questions][FAQ]

## Installing from Zip
As of 3.26, Gnome Tweaks can no longer install extensions from Zip files. You can install the zip using the following commands:

```sh
mkdir -p ~/.local/share/gnome-shell/extensions
unzip -o gsconnect.andyholmes.github.io.zip -d ~/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io
```

* Xorg users can restart Gnome Shell using <kbd>Alt</kbd> + <kbd>F2</kbd> then `restart`
* Wayland users must log out and log back in.

## Building from Git
The master branch of this repository is usually fairly stable, but may contain some features still in development or unpolished user interface elements. If that's okay, you can build and install from git with [Meson](http://mesonbuild.com):

    git clone https://github.com/andyholmes/gnome-shell-extension-gsconnect.git
    meson gnome-shell-extension-gsconnect/ build
    cd build
    ninja install-zip

### Dependencies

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
[install_from_zip]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/Installation#installing-from-zip
[playstore]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[fdroid]: https://f-droid.org/packages/org.kde.kdeconnect_tp/
[configure]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/Preferences
[FAQ]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/Frequently-Asked-Questions).