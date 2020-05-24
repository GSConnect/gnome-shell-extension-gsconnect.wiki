### Contents

* **[Dependencies](#dependencies)**
* **[Standard](#standard)**
* **[Install from Zip](#install-from-zip)**
* **[Install from Git](#install-from-git)**
* **[Optional Features](#optional-features)**

## Dependencies

> *GSConnect **DOES NOT** depend on the KDE Connect desktop application and **WILL NOT WORK** with it installed.*

GSConnect has very few dependencies, other than GNOME Shell itself:

1. The latest, stable release of GNOME Shell
2. The `openssl` binary for certificate generation

For other Gtk based desktops, such as XFCE or Budgie, please see [KDE Connect Indicator](https://github.com/Bajoja/indicator-kdeconnect).

## Standard

1. **Install GSConnect from the [GNOME Shell Extensions website][ego-install]**

   ![ego][ego]

2. **Install [KDE Connect][kdeconnect] Android from [Google Play][google-play] or [F-Droid][f-droid]**

   [<img alt='Get it on Google Play' src='https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png' height='80'/>][google-play][<img src="https://f-droid.org/badge/get-it-on.png"
      alt="Get it on F-Droid"
      height="80">][f-droid]

3. **Open the App and tap <kbd>**⊕ Pair new device**</kbd> in the sidebar**

   <img src="images/kdeconnect-android/main-sidebar.png" width="300" />

4. **Swipe down to refresh and you should see your device**

   ![GSConnect & KDE Connect Android][gsconnect-android]

If you see *Waiting for service...* instead of a list of devices, check the [Help](Help#waiting-for-service) page.
   
5. **Tap on <kbd>**GSConnect**</kbd> and then tap <kbd>**REQUEST PAIRING**</kbd>**

   <img src="images/kdeconnect-android/device-request-pairing.png" width="300" />
   
6. **Click <kbd>**Accept**</kbd> in the notification**

   ![Pair Request][pair-notification]

If you are having trouble connecting a device, please see the **[Help](Help)** page.

## Install from Zip

> ***ATTENTION:** GSConnect only supports the latest stable release of GNOME. For older versions, download at [extensions.gnome.org][ego-install].*

1. **Download the [Latest Release][latest-release]**

   The GNOME Extensions website reviews all submissions and often distributes an older version.

2. **Extract the extension**
    
   ```sh
   mkdir -p ~/.local/share/gnome-shell/extensions
   rm -rf ~/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io
   unzip -o gsconnect@andyholmes.github.io.zip -d ~/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io
   ```

3. **Restart Gnome Shell**

   * **X11/Xorg:** <kbd>Alt</kbd> + <kbd>F2</kbd> then `restart`
   * **Wayland:** Log out and log in.

## Install from Git

> ***ATTENTION:** GSConnect from git only supports the latest stable release of GNOME.*

You can build or install from git with [Meson](http://mesonbuild.com). You might need to install `libglib2.0-dev` and `meson` before:

```sh
git clone https://github.com/andyholmes/gnome-shell-extension-gsconnect.git
cd gnome-shell-extension-gsconnect/
meson _build .
ninja -C _build install-zip
```

Please see the [Packaging](Packaging) page if you are interested in packaging GSConnect for a distribution. 

<h2 id="dependencies">Optional Features</h2>

Some *optional* features require additional software that must be installed by users.

<h3 id="nautilus">Files Integration (Nautilus & Nemo) </a>

[Nautilus Extensions][nautilus] is ***REQUIRED*** to share files from **Nautilus**.

This is ***NOT REQUIRED*** to share files or browse remote filesystems.
  
  | Distribution  | Required Package(s)                                    |
  |---------------|--------------------------------------------------------|
  | Arch          | `python-nautilus`                                      |
  | Debian/Ubuntu | `python-nautilus`, `gir1.2-nautilus-3.0`               |
  | Fedora        | `nautilus-python`, `nautilus-extensions`               |
  | Gentoo        | `nautilus-python`                                      |
  | openSUSE      | `python-nautilus`                                      |

`nemo-python` is ***REQUIRED*** to share files from **Nemo**.

  | Distribution  | Required Package(s)               |
  |---------------|-----------------------------------|
  | Debian/Ubuntu | `nemo-python`, `gir1.2-nemo-3.0`  |
  | Fedora        | `nemo-python`                     |

### Desktop Contacts

> ***NOTE:** The following applies to **v31+***

[Evolution Data Server][eds] is ***REQUIRED*** to access contacts in GNOME Online Accounts, Evolution or the local address book.

This is ***NOT REQUIRED*** for the [*Contacts*](Devices#contacts) plugin to sync contacts from Android.
  
  | Distribution  | Required Packages                                                                       |
  |---------------|-----------------------------------------------------------------------------------------|
  | Arch          | `evolution-data-server`                                                                 |
  | Debian/Ubuntu | `gir1.2-ebook-1.2`, `gir1.2-ebookcontacts-1.2`, `gir1.2-edataserver-1.2`                |
  | Fedora        | `evolution-data-server`                                                                 |
  | Gentoo        | `evolution-data-server`                                                                 |
  | openSUSE      | `typelib-1_0-EBook-1_2`, `typelib-1_0-EBookContacts-1_2`, `typelib-1_0-EDataServer-1_2` |

### Desktop Contacts (Legacy)

[Folks][folks] is ***REQUIRED*** to access contacts in GNOME Online Accounts, Evolution or local address book.

This is ***NOT REQUIRED*** for the [*Contacts*](Devices#contacts) plugin to sync contacts from Android.
  
  | Distribution  | Required Packages                                      |
  |---------------|--------------------------------------------------------|
  | Arch          | `folks`                                                |
  | Debian/Ubuntu | `libglib2.0-dev`, `gir1.2-folks-0.6`, `libfolks-eds25` |
  | Fedora        | `folks`                                                |
  | Gentoo        | `folks`                                                |
  | openSUSE      | `typelib-1_0-FolksEds-0_6`                             |


[ego-install]: https://extensions.gnome.org/extension/1319/gsconnect/
[ego]: images/gsconnect/ego.png
[gsconnect-android]: images/gsconnect/gsconnect-android.png
[pair-notification]: images/gsconnect/pair-notification.png

[kdeconnect]: https://community.kde.org/KDEConnect
[google-play]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[f-droid]: https://f-droid.org/packages/org.kde.kdeconnect_tp/

[pair-new-device]: images/kdeconnect-android/pair-new-device.png

[latest-release]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases/latest

[folks]: https://wiki.gnome.org/Projects/Folks
[eds]: https://wiki.gnome.org/Apps/Evolution
[nautilus]: https://wiki.gnome.org/Projects/NautilusPython
[libcanberra]: http://0pointer.de/lennart/projects/libcanberra/
[gsound]: https://wiki.gnome.org/Projects/GSound
