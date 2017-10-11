The extension is not yet available on the official extension website. The ***latest stable release*** can be found in the [releases page][releases].

The master branch of this repository is usually fairly stable, but may contain some features still in development or unpolished user interface elements. If that's okay, you can build and install from git with [Meson](http://mesonbuild.com):

    git clone https://github.com/andyholmes/gnome-shell-extension-gsconnect.git
    meson gnome-shell-extension-gsconnect/ build
    cd build
    ninja install-zip

## Dependencies

The extension is tested with Gnome Shell 3.24.x and should work on 3.26.x. Other recent versions may also work, but are [not supported](Frequently-Asked-Questions#can-you-support-gnome-shell-version-x). This extension does not depend on an external program such as KDE Connect, MConnect or GConnect and may in fact conflict with running instances of those services.

For dependencies required for ***optional*** features, please see the [Nautilus Integration](Nautilus-Integration) and [SMS](SMS) pages in the Wiki.

### Device Mounting

In order to mount device filesystems, you must have `sshfs` installed on your system. Arch-based distributions in particular, have reported that `sshfs` is not generally installed by default and must be installed manually.

Mounting devices in KDE Connect is known to contain [bugs][sftp-bugs].

[releases]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases
[sftp-bugs]: https://bugs.kde.org/buglist.cgi?quicksearch=kdeconnect%20sftp