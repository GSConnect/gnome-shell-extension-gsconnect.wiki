[![Build Status](https://travis-ci.com/andyholmes/gnome-shell-extension-gsconnect.svg?branch=master)](https://travis-ci.com/andyholmes/gnome-shell-extension-gsconnect) [![GitHub issues](https://img.shields.io/github/issues/andyholmes/gnome-shell-extension-gsconnect.svg)](https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues) [![GitHub license](https://img.shields.io/github/license/andyholmes/gnome-shell-extension-gsconnect.svg)](https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/LICENSE) [![Crowdin](https://d322cqt584bo4o.cloudfront.net/gsconnect/localized.svg)](https://crowdin.com/project/gsconnect) [![matrix](https://img.shields.io/badge/matrix-join%20chat-54b191.svg)](https://matrix.to/#/#gsconnect:matrix.org) [![matrix](https://img.shields.io/badge/irc-join%20chat-54b191.svg)](irc://irc.gimp.org/#gsconnect)

![Extension Screenshot][screenshot]

## Overview

**[KDE Connect][kdeconnect]** allows devices to securely share content like notifications or files and other features like SMS messaging and remote control. The KDE Connect team has applications for Linux, BSD, Android, Sailfish, Windows and probably even a [Pizza Box][pizza-box].

**[GSConnect][ego]** is a complete implementation of KDE Connect especially for GNOME Shell with Nautilus, Chrome and Firefox integration. It does not rely on the KDE Connect desktop application and will not work with it installed.

**[KDE Connect Indicator][indicator-kdeconnect]** is available for Gtk desktops other than GNOME Shell.

### Latest News

* **2018-12-26 -** [**v19**](../releases/tag/v19) has been released and submitted for review on [extensions.gnome.org][ego].

  Translations can now be submitted using [Crowdin (https://crwd.in/gsconnect)](https://crwd.in/gsconnect). Please request to have your language added in the [Translation Thread](../issues/1).

  For users with [devices that still don't support SMS history](../issues/320), there is an experimental legacy-mode available that must be enabled manually:
  
  ```
  # List device id's
  dconf read /org/gnome/shell/extensions/gsconnect/devices

  # Enable legacy mode
  dconf write /org/gnome/shell/extensions/gsconnect/device/<device-id>/plugin/sms/legacy true
  ```

* **2018-11-26 -** [**v17**](../releases/tag/v17) has been reviewed and is available on [extensions.gnome.org][ego].

  This release includes the new Messaging UI, fixes for several hard to track bugs and removes PackageKit support. See the release notes for more details.

  *REMINDER:* Users have reported Signal and Samsung Messages can not support SMS history. More details in [#320](../issues/320).

### Getting Started

New users may want to follow the **[Installation Instructions][install]** in the Wiki. There are browser extensions available for both Chrome/Chromium and Firefox:

   [<img src="https://raw.githubusercontent.com/andyholmes/gnome-shell-extensions-badge/master/get-it-on-ego.svg?sanitize=true" alt="Get it on GNOME Extensions" height="100" align="middle">][ego] [<img alt="Available in the Chrome Web Store" src="https://developer.chrome.com/webstore/images/ChromeWebStore_BadgeWBorder_v2_206x58.png" align="middle" hspace="12"/>][chrome] [<img src="https://addons.cdn.mozilla.net/static/img/addons-buttons/AMO-button_1.png" alt="Get the Add-On" align="middle">][firefox]

**[KDE Connect][kdeconnect]** develops the apps for Android and [Sailfish (OpenRepos.net)][open-repos].

   [<img alt='Get it on Google Play' src='https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png' height='80'/>][google-play][<img src="https://f-droid.org/badge/get-it-on.png"
      alt="Get it on F-Droid"
      height="80">][f-droid]

### Getting Help

Please see the **[Help][help]** page before opening a [New Issue][issue]. There is also a IRC/Matrix channel available:

* **Matrix:** https://matrix.to/#/#gsconnect:matrix.org
* **IRC:** <a href="irc://irc.gimp.org/#gsconnect">irc://irc.gimp.org/#gsconnect</a>

**[KDE Connect][kdeconnect]** has a project on [Phabricator](https://phabricator.kde.org/project/view/159/) where you can report bugs and get involved as a contributor.


[screenshot]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/screenshot.png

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
