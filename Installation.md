### Contents

* **[Dependencies](#dependencies)**
* **[Standard](#standard)**
* **[Install from Zip](#install-from-zip)**
* **[Install from Git](#install-from-git)**
* **[Install from Nightly Build](#install-from-nightly-build)**
* **[Optional Features](#optional-features)**

## Dependencies

> *GSConnect **DOES NOT** depend on the KDE Connect desktop application and **WILL NOT WORK** with it installed.*

GSConnect has very few dependencies, other than GNOME Shell itself:

1. The latest, stable release of GNOME Shell
2. The `openssl` binary for certificate generation

At least on Ubuntu, the GSConnect browser extension requires `gnome-shell-extension-gsconnect-browsers` to be installed.


## Standard

1. **Install GSConnect from the [GNOME Shell Extensions website][ego-install]**

   ![GSConnect on the Extensions Website][ego-screenshot]

2. **Enable the Extension on Linux side**

      You need to enable it on GNOME "Extension Manager": Press the Command key and type `Extensions`. A window appears with a list of System Extensions. Enable the GSConnect. This step is necessary after installing it on GNOME (Ubuntu, etc). Although installed in step 1, it may be not enabled.

3. **Install [KDE Connect][kdeconnect] Android from [Google Play][google-play] or [F-Droid][f-droid]**

   [<img alt='Get it on Google Play' src='https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png' height='80'/>][google-play][<img src="https://f-droid.org/badge/get-it-on.png"
      alt="Get it on F-Droid"
      height="80">][f-droid]

4. **Open the App and tap <kbd>**⊕ Pair new device**</kbd> in the sidebar. Your two devices must be connected to the same network.**

   <img src="https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/kdeconnect-android/main-sidebar.png" width="300" />

5. **Swipe down to refresh and you should see your device**

   ![GSConnect & KDE Connect Android][gsconnect-android]

If you see *Waiting for service...* instead of a list of devices, check the [Help](Help#waiting-for-service) page.  
If you don't see your device in the list, check the [Help page for firewall configuration](Help#firewall-configuration).
   
6. **Tap on <kbd>**GSConnect**</kbd> and then tap <kbd>**REQUEST PAIRING**</kbd>**

   <img src="https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/kdeconnect-android/device-request-pairing.png" width="300" />
   
7. **Click <kbd>**Accept**</kbd> in the notification**

   ![Pair Request][pair-notification]

If you are having trouble connecting a device, please see the **[Help](Help)** page.

## Install from Zip

> ***ATTENTION:** GSConnect only supports the latest stable release of GNOME. For older versions, download at [extensions.gnome.org][ego-install].*

1. **Download the [Latest Release][latest-release]**

   You may also use a ZIP file provided by a developer. For instructions on installing the the upcoming release of GSConnect, see [Install from Nightly Build](#install-from-nightly-build).)

2. **Install the extension**
    
   ```sh
   gnome-extensions install --force gsconnect@andyholmes.github.io.zip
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
meson setup _build .
ninja -C _build install-zip
```

Please see the [Packaging](Packaging) page if you are interested in packaging GSConnect for a distribution.


## Install from Nightly Build

> ***ATTENTION:** GSConnect only supports the latest stable release of GNOME. For older versions, download at [extensions.gnome.org][ego-install].*

1. **Download the [Latest Nightly][latest-nightly]**

   These builds only receive limited automated testing. For instructions on installing a stable release, see [Install from Zip](#install-from-zip).

2. **Install the extension**
    
   ```sh
   $ gnome-extensions install --force gsconnect@andyholmes.github.io.zip
   ```

3. **Restart Gnome Shell**

   * **X11/Xorg:** <kbd>Alt</kbd> + <kbd>F2</kbd> then `restart`
   * **Wayland:** Log out and log in.

<h2 id="dependencies">Optional Features</h2>

Some desktop integration features require additional software not included with GSConnect. These are **not required** to use features in GSConnect.

<h3 id="nautilus">Files Integration (Nautilus & Nemo)</h3>

[Nautilus Extensions][nautilus] is ***REQUIRED*** to share files from **Nautilus**.

  
  | Distribution  | Required Package(s)                                    |
  |---------------|--------------------------------------------------------|
  | Arch          | `python-nautilus`                                      |
  | Debian/Ubuntu | `python3-nautilus`, `gir1.2-nautilus-4.0`               |
  | Fedora        | `nautilus-python`, `nautilus-extensions`               |
  | Gentoo        | `nautilus-python`                                      |
  | openSUSE      | `python-nautilus`                                      |

`nemo-python` is ***REQUIRED*** to share files from **Nemo**.

  | Distribution  | Required Package(s)               |
  |---------------|-----------------------------------|
  | Debian/Ubuntu | `nemo-python`, `gir1.2-nemo-3.0`  |
  | Fedora        | `nemo-python`                     |

### Desktop Contacts

[Evolution Data Server][eds] is ***REQUIRED*** to access contacts in GNOME Online Accounts, Evolution or the local address book.
  
  | Distribution  | Required Packages                                                                       |
  |---------------|-----------------------------------------------------------------------------------------|
  | Arch          | `evolution-data-server`                                                                 |
  | Debian/Ubuntu | `gir1.2-ebook-1.2`, `gir1.2-ebookcontacts-1.2`, `gir1.2-edataserver-1.2`                |
  | Fedora        | `evolution-data-server`                                                                 |
  | Gentoo        | `evolution-data-server`                                                                 |
  | openSUSE      | `typelib-1_0-EBook-1_2`, `typelib-1_0-EBookContacts-1_2`, `typelib-1_0-EDataServer-1_2` |


[ego-install]: https://extensions.gnome.org/extension/1319/gsconnect/
[ego-screenshot]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/ego.png
[gsconnect-android]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/gsconnect-android.png
[pair-notification]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/pair-notification.png

[kdeconnect]: https://community.kde.org/KDEConnect
[google-play]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[f-droid]: https://f-droid.org/en/packages/org.kde.kdeconnect_tp

[pair-new-device]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/kdeconnect-android/pair-new-device.png

[latest-release]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases/latest
[latest-nightly]: https://nightly.link/GSConnect/gnome-shell-extension-gsconnect/workflows/main/main/gsconnect@andyholmes.github.io.zip
[releases]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases

[eds]: https://wiki.gnome.org/Apps/Evolution
[nautilus]: https://wiki.gnome.org/Projects/NautilusPython
[libcanberra]: http://0pointer.de/lennart/projects/libcanberra/
[gsound]: https://wiki.gnome.org/Projects/GSound
