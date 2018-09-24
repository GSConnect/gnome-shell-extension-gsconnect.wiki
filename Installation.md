Most users should install GSConnect from the [GNOME Shell Extensions website][ego-install] and will want to start by connecting an Android Device. The following steps will guide you through that process.

1. Install GSConnect from the [GNOME Shell Extensions website][ego-install], and the service icon will appear when it has started.
   ![ego][ego]

2. Install the [KDE Connect][kdeconnect] Android App.

   [<img alt='Get it on Google Play' src='https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png' height='80'/>][google-play][<img src="https://f-droid.org/badge/get-it-on.png"
      alt="Get it on F-Droid"
      height="80">][f-droid]

3. Open the App and tap <kbd>**⊕ Pair new device**</kbd> in the sidebar.

   <img src="https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/kdeconnect-android/main-sidebar.png" width="300" />

4. You should see a device named **GSConnect** under *Available Devices*. If not, ensure both devices are connected to the same local network and swipe down to refresh.

   ![GSConnect & KDE Connect Android][gsconnect-android]
   
5. Tap on <kbd>**GSConnect**</kbd> and then tap <kbd>**REQUEST PAIRING**</kbd>.

   <img src="https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/kdeconnect-android/device-request-pairing.png" width="300" />
   
6. A desktop notification will be shown giving you 30 seconds to complete the pairing process by clicking <kbd>**Accept**</kbd>.

   ![Pair Request][pair-notification]

Your Android device is now paired to your desktop and you can now [configure](Preferences) your device and plugins.

If you are having trouble connecting a device, please see [Troubleshooting](../Troubleshooting) before opening a [New Issue](../issues/new).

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

```sh
$ git clone https://github.com/andyholmes/gnome-shell-extension-gsconnect.git
$ meson gnome-shell-extension-gsconnect/ _build
$ mkdir -p ~/.local/share/gnome-shell/extensions
$ ninja -C _build install-zip
```

If you are interested in packaging GSConnect for your distribution, please see the [Packaging](Packaging) page. It can be built for system installation using the default `install` target:

```sh
meson --prefix /usr --libdir lib/ gnome-shell-extension-gsconnect/ _build
ninja -C _build install
```

## Dependencies

**This extension does not depend on the KDE Connect desktop application**

**v12** requires `gnome-shell 3.24-3.28`, while v13 will require `gnome-shell >= 3.28`. Some plugin features require additional software to be installed. As of v13, GSConnect can install dependencies using PackageKit:

* <img src="https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-software.png">


* **Remote Filesystems** require [sshfs][sshfs] to be mounted and accessed. This is required by the *SFTP* plugin.
  
  | Distribution  | Required Packages |
  |---------------|-------------------|
  | Arch          | `sshfs`           |
  | Debian/Ubuntu | `sshfs`           |
  | Fedora        | `fuse-sshfs`      |
  | Gentoo        | `sshfs`           |
  | openSUSE      | `sshfs`           |

* **Sound Effects** require [libcanberra][libcanberra] and [GSound][gsound] can be used if available. This is required by the *Find My Phone* plugin.
  
  | Distribution  | Required Packages        | Optional Packages            |
  |---------------|--------------------------|------------------------------|
  | Arch          | `libcanberra`            | `gsound`                     |
  | Debian/Ubuntu | `gnome-session-canberra` | `gir1.2-gsound-1.0`          |
  | Fedora        | `libcanberra-gtk3`       | `gsound`                     |
  | Gentoo        | `libcanberra`            | `gsound`                     |
  | openSUSE      | `canberra-gtk-play`      | `typelib-1_0-GSound`         |

* **Contacts Integration** requires [Folks][folks] to access desktop contacts (Gnome Online Accounts, Evolution, local address book). This can be used by the *Telephony* and *Notifications* plugins.
  
  | Distribution  | Required Packages                                      |
  |---------------|--------------------------------------------------------|
  | Arch          | `folks`                                                |
  | Debian/Ubuntu | `libglib2.0-dev`, `gir1.2-folks-0.6`, `libfolks-eds25` |
  | Fedora        | `folks`                                                |
  | Gentoo        | `folks`                                                |
  | openSUSE      | `typelib-1_0-FolksEds-0_6`                             |

* **Files Integration** requires [Nautilus Extensions][nautilus] to modify the context menu. This can be used to share files from Nautilus.
  
  | Distribution  | Required Packages                                      |
  |---------------|--------------------------------------------------------|
  | Arch          | `python-nautilus`                                      |
  | Debian/Ubuntu | `python-nautilus`, `gir1.2-nautilus-3.0`               |
  | Fedora        | `nautilus-python`, `nautilus-extensions`               |
  | Gentoo        | `nautilus-python`                                      |
  | openSUSE      | `python-nautilus`                                      |


[ego-install]: https://extensions.gnome.org/extension/1319/gsconnect/
[ego]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/ego-service-icon.png
[gsconnect-android]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/gsconnect-android.png
[pair-notification]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/pair-notification.png

[kdeconnect]: https://community.kde.org/KDEConnect
[google-play]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[f-droid]: https://f-droid.org/packages/org.kde.kdeconnect_tp/

[pair-new-device]: ../extra/kdeconnect-android/pair-new-device.png

[latest-release]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases/latest

[folks]: https://wiki.gnome.org/Projects/Folks
[nautilus]: https://wiki.gnome.org/Projects/NautilusPython
[sshfs]: https://github.com/libfuse/sshfs
[libcanberra]: http://0pointer.de/lennart/projects/libcanberra/
[gsound]: https://wiki.gnome.org/Projects/GSound