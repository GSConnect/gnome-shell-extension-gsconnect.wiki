[![Build Status](https://travis-ci.com/andyholmes/gnome-shell-extension-gsconnect.svg?branch=master)](https://travis-ci.com/andyholmes/gnome-shell-extension-gsconnect) [![GitHub issues](https://img.shields.io/github/issues/andyholmes/gnome-shell-extension-gsconnect.svg)](https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues) [![GitHub license](https://img.shields.io/github/license/andyholmes/gnome-shell-extension-gsconnect.svg)](https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/LICENSE) [![Crowdin](https://d322cqt584bo4o.cloudfront.net/gsconnect/localized.svg)](https://crowdin.com/project/gsconnect) [![matrix](https://img.shields.io/badge/matrix-join%20chat-54b191.svg)](https://matrix.to/#/#gsconnect:matrix.org) [![matrix](https://img.shields.io/badge/irc-join%20chat-54b191.svg)](irc://irc.gimp.org/#gsconnect)

![Extension Screenshot][screenshot]

## Overview

**[KDE Connect][kdeconnect]** allows devices to securely share content like notifications or files and other features like SMS messaging and remote control. The KDE Connect team has applications for Linux, BSD, Android, Sailfish, Windows and probably even a [Pizza Box][pizza-box].

**[GSConnect][ego]** is a complete implementation of KDE Connect especially for GNOME Shell with Nautilus, Chrome and Firefox integration. It does not rely on the KDE Connect desktop application and will not work with it installed.

**[KDE Connect Indicator][indicator-kdeconnect]** is available for Gtk desktops other than GNOME Shell.

### Latest News

* **2019-03-14 -** [**v21-rc2**](../releases/tag/v21-rc2) been released for testing purposes.

  Changes since v20 include the new *Photo* plugin, memory and CPU usage fixes, several changes affecting Wayland (including the removal of Clipboard support), remote keyboard input, remote filesystems, LAN connections and more. More details in the [release notes](../releases).

  ***Please Note:***

  Support for GNOME 3.32 is largely untested and not considered officially supported yet. Please be patient and report any bugs while we work towards v21.

* **2019-01-09 -** [**v20**](../releases/tag/v20) has been released and submitted for review on extensions.gnome.org

  This includes many improvments and fixes for issues from v19 such as *Messaging* in Ubuntu 18.04, Contacts sync, Presentation Remote, *Legacy SMS Support*, Repliable Notifications and more. More details in the [release notes](../releases).

  ***Reminder:***

  Translations can now be submitted using [Crowdin (https://crwd.in/gsconnect)](https://crwd.in/gsconnect). Please request to have your language added in the [Translation Thread](../issues/1) or on Crowdin.

### Getting Started

New users may want to follow the **[Installation Instructions][install]** in the Wiki. There are browser extensions available for both Chrome/Chromium and Firefox:

   [<img src="https://raw.githubusercontent.com/andyholmes/gnome-shell-extensions-badge/master/get-it-on-ego.svg?sanitize=true" alt="Get it on GNOME Extensions" height="100" align="middle">][ego] [<img src="images/other/chrome-extension.png" align="middle" hspace="12"/>][chrome] [<img src="images/other/firefox-addon.png" align="middle">][firefox]

**[KDE Connect][kdeconnect]** develops the apps for Android and [Sailfish (OpenRepos.net)][open-repos].

   [<img src="images/other/google-play-store.png" height="80">][google-play][<img src="images/other/fdroid-store.png" height="80">][f-droid]

### Getting Help

Please see the **[Help][help]** page before opening a [New Issue][issue]. There is also a IRC/Matrix channel available:

* **Matrix:** https://matrix.to/#/#gsconnect:matrix.org
* **IRC:** <a href="irc://irc.gimp.org/#gsconnect">irc://irc.gimp.org/#gsconnect</a>

**[KDE Connect][kdeconnect]** has GitLab repositories where you can report bugs and get involved as a contributor:

* **[Android App](https://invent.kde.org/kde/kdeconnect-android)**
* **[Multi-platform app](https://invent.kde.org/kde/kdeconnect-kde)**


[screenshot]: images/screenshot.png

[kdeconnect]: https://community.kde.org/KDEConnect
[google-play]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[f-droid]: https://f-droid.org/packages/org.kde.kdeconnect_tp/
[open-repos]: https://openrepos.net/content/piggz/kde-connect
[pizza-box]: https://wikipedia.org/wiki/Pizza_box_form_factor
[indicator-kdeconnect]: https://github.com/Bajoja/indicator-kdeconnect

[ego]: https://extensions.gnome.org/extension/1319/gsconnect/
[releases]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases
[help]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/Help
[install]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/Installation#standard
[install-zip]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/Installation#install-from-zip
[issue]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/
[chrome]: https://chrome.google.com/webstore/detail/gsconnect/jfnifeihccihocjbfcfhicmmgpjicaec
[firefox]: https://addons.mozilla.org/firefox/addon/gsconnect/
