[![Build Status](https://github.com/andyholmes/gnome-shell-extension-gsconnect/workflows/CI/badge.svg)](https://github.com/andyholmes/gnome-shell-extension-gsconnect/actions?query=workflow%3ACI) [![GitHub issues](https://img.shields.io/github/issues/andyholmes/gnome-shell-extension-gsconnect.svg)](https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues) [![GitHub license](https://img.shields.io/github/license/andyholmes/gnome-shell-extension-gsconnect.svg)](https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/LICENSE) [![Crowdin](https://d322cqt584bo4o.cloudfront.net/gsconnect/localized.svg)](https://crowdin.com/project/gsconnect) [![matrix](https://img.shields.io/badge/matrix-join%20chat-54b191.svg)](https://matrix.to/#/#gsconnect:matrix.org) [![matrix](https://img.shields.io/badge/irc-join%20chat-54b191.svg)](irc://irc.gimp.org/#gsconnect)

![Extension Screenshot][screenshot]

## Overview

**[KDE Connect][kdeconnect]** allows devices to securely share content like notifications or files and other features like SMS messaging and remote control. The KDE Connect team has applications for Linux, BSD, Android, Sailfish, macOS and Windows.

**[GSConnect][ego]** is a complete implementation of KDE Connect especially for GNOME Shell with Nautilus, Chrome and Firefox integration. It does not rely on the KDE Connect desktop application and will not work with it installed.

### Latest News

GSConnect is now under the GitHub organisation GSConnect. Get in touch if you want to be involved!

* **2020-10-27 -** [**v44**](../releases/tag/v44) has been reviewed and is available on [extensions.gnome.org][ego]

  Notable changes since v43 include:
  * Fix pairing notification
  * Fix messaging window
  * Fix `--share-uri` CLI option

* **2020-09-21 -** [**v43**](../releases/tag/v43) has been reviewed and is available on [extensions.gnome.org][ego]

  **NOTE:** **v43** is the last release supporting GNOME 3.36

  Notable changes since v42 include:
  * Fixes for GNOME 3.38
  * Fix for SFTP mounting
  * Fix for menu location when used with other extensions

* **2020-03-04 -** [**v33**](../releases/tag/v33) has been reviewed and is available on [extensions.gnome.org][ego]

  **NOTE:** **v33** is the last release supporting GNOME 3.34

  Notable changes since v31 include:

  * Fixes for Shell UI & animations
  * Fixes for some contact names causing breakages
  * Fix some quirks for remote media players
  * Improve some UX in preferences and dialogs

More details in the [release notes](../releases).

### Getting Started

New users may want to follow the **[Installation Instructions][install]** in the Wiki. There are browser extensions available for both Chrome/Chromium and Firefox:

   [<img src="https://raw.githubusercontent.com/andyholmes/gnome-shell-extensions-badge/master/get-it-on-ego.svg?sanitize=true" alt="Get it on GNOME Extensions" height="100" align="middle">][ego] [<img src="https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/other/chrome-extension.png" align="middle" hspace="12"/>][chrome] [<img src="https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/other/firefox-addon.png" align="middle">][firefox]

**[KDE Connect][kdeconnect]** develops the apps for Android, iOS, and [Sailfish (OpenRepos.net)][open-repos].

   [<img src="https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/other/google-play-store.png" height="80">][google-play][<img src="https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/other/fdroid-store.png" height="80">][f-droid][<img src="https://i.ibb.co/7tNCmJT/app-store-ios.png" height="80">][appstore-ios]
### Getting Help

Please see the **[Help][help]** page before opening a [New Issue][issue]. There is also a IRC/Matrix channel available:

* **Matrix:** https://matrix.to/#/#gsconnect:matrix.org
* **IRC:** <a href="irc://irc.gimp.org/#gsconnect">irc://irc.gimp.org/#gsconnect</a>

**[KDE Connect][kdeconnect]** has a tracker where you can report bugs in the Android app at [bugs.kde.org](https://bugs.kde.org/buglist.cgi?product=kdeconnect).


[screenshot]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/data/metainfo/image-01.png

[kdeconnect]: https://userbase.kde.org/KDEConnect
[google-play]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[f-droid]: https://f-droid.org/packages/org.kde.kdeconnect_tp/
[open-repos]: https://openrepos.net/content/piggz/kde-connect
[appstore-ios]: https://apps.apple.com/us/app/kde-connect/id1580245991

[ego]: https://extensions.gnome.org/extension/1319/gsconnect/
[releases]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases
[help]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/Help
[install]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/Installation#standard
[install-zip]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/Installation#install-from-zip
[issue]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/
[chrome]: https://chrome.google.com/webstore/detail/gsconnect/jfnifeihccihocjbfcfhicmmgpjicaec
[firefox]: https://addons.mozilla.org/firefox/addon/gsconnect/
