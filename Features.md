This page contains an extensive list of features available in GSConnect. However, this content and screenshots are not guaranteed to be up to date, not all features are available for all devices or desktop sessions and some features are dependant on the remote device supporting them.

### Contents

* **[Device Features](#device-features)**
  * [Battery](#battery)
  * [Clipboard](#clipboard)
  * [Contacts](#contacts)
  * [Find My Phone](#findy-my-phone)
  * [Mousepad](#mousepad)
  * [MPRIS](#mpris)
  * [Notification](#notification)
  * [Photo](#photo)
  * [Ping](#ping)
  * [Presenter](#presenter)
  * [Run Commands](#run-commands)
  * [SFTP](#sftp)
  * [Share](#share)
  * [SMS](#sms)
    * [SMS Input](#sms-input)
  * [Telephony](#telephony)
* **[Desktop Integration](#desktop-integration)**
  * [Desktop Contacts](#desktop-contacts)
  * [System Battery](#system-battery)
  * [URI Handlers](#uri-handlers)
* **[Extensions](#extensions)**
  * [Files Extension (Nautilus/Nemo)](#files-extension)
  * [WebExtension (Chrome & Firefox)](#webextension-chrome---firefox)

## Device Features

### Battery

Allows you to monitor the battery level and charging state of a remote device, as well as report local power statistics. A low battery notification will be shown if the device requests it, which may have a button allowing you to ring the device.

### Clipboard

Allows you to sync the desktop and remote device clipboard content (**text** only). You can choose the direction of automatic sync and assign keyboard shortcuts to "push" and "pull" the current clipboard content.

### Contacts

Supporting devices (currently only KDE Connect Android) can provide contacts in [VCard 2.1 format](https://tools.ietf.org/html/rfc6350), which are cached by GSConnect in JSON format in the file `$XDG_CACHE_HOME/gsconnect/<device-id>/contacts.json`.

Contacts are used by the [Telephony](#telephony) plugin when receiving calls and the [SMS](#sms) plugin when using the messaging app. Phone numbers are used exactly as reported by the device, which may not be in a locale appropriate format (See [#342](../issues/342) and [#380](../issues/380)).

![Messaging - Contacts List][messaging-contacts]

If a device has the [Contacts](#contacts) plugin enabled it will take precedence over [Desktop Contacts](#desktop-contacts). Therefore this plugin should be disabled if you wish to use contacts from GNOME Online Accounts or Evolution.

### Find My Phone

Allows you to make a remote device ring to help quickly locate it. It also allows remote devices to do the same.

### Mousepad

Allows a remote device to control the desktop mouse and keyboard. This plugin is also used by the Presentation Remote.

This plugin is **disabled on Wayland** ([Accessibility + Wayland](https://wiki.gnome.org/Accessibility/Wayland)).

### MPRIS

The Media Player Control plugin allows remote devices to control local MPRIS2 capable media players on your desktop.

### Notification

Allows you to sync notifications between two devices, with options for what notifications to forward. Notification setting in GNOME Control Center will take precedence when deciding whether to forward notifications.

![Notifications Settings][settings-device-notifications]

Supporting devices may send notifications that allow replying, such as Telegram and most SMS apps. These notifications will have a <kbd>Reply</kbd> button:

![Notification - Repliable][notification-repliable]

Clicking on the <kbd>Reply</kbd> button will allow you to type a response directly in the notification:

![Notification - Quick Reply][notification-repliable-quickreply]

Clicking on the body of the notification will open a simple dialog you can use to type a response:

![Notification - Dialog][notification-repliable-dialog]

Since kdeconnect-android-1.10.1 some users have reported repliable notifications are currently not working (See [#410](../issues/410)).

### Photo

Allows you to send a request to open the default camera application on the remote device. If a photo is taken and accepted it will be transferred to the local device.

Received photos are saved in `$XDG_PICTURES_DIR`, which is `~/Pictures` by default.

### Ping

Allows you to send and receive pings to/from remote devices, with an optional message. Currently there is no user interface for sending pings.

### Presenter

Allows you to use a supporting remote device as a "laser pointer" for the local device, usually with the rotation sensors. Currently, GSConnect uses this to move the mouse on the desktop.

### Run Commands

Allows you define local commands that can be executed by remote devices and execute remote commands defined by remote devices. The commands are run with `/bin/sh -c`. See also [CLI Scripting](CLI-Scripting).

![Commands Settings][settings-device-commands]

### SFTP

Supporting devices (currently only KDE Connect Android) can expose their file systems for access over SFTP. As of v19 GSConnect supports mounting file systems with either `sshfs` or GVFS (experimental). `sshfs` will first be checked and if not available GSConnect will fall back to using GVFS.

GSConnect will attempt to mount remote file systems automatically if the [SFTP](#sftp) plugin is enabled and the remote device supports it. It can be mounted using the menu action otherwise.

![Device - User Menu][shell-user-menu-device]

There are a number of known issues with SFTP/SSHFS on Android; See the [bugs posted on the KDE Connect bug tracker](https://bugs.kde.org/buglist.cgi?quicksearch=kdeconnect%20sftp) before opening an issue.

### Share

The Share Plugin allows you send and receive files or links. Received files will be saved in Downloads.

![Share Dialog][share-chooser-dialog]

If you have support for the [Files Extension](#files-extension) (Nautilus or Nemo), you may also send files (but not directories) from the file browser context menu.

### SMS

If the [SMS](#sms) plugin is enabled you will be to send and receive SMS messages from supporting devices using the Messaging window.

![Messaging - Conversation][messaging-conversation]

The Messaging window may use contacts from either the [Contacts](#contacts) plugin or [Desktop Contacts](#desktop-contacts) for avatars, names and phone numbers:

![Messaging - Contacts List][messaging-contacts]

#### SMS Input

When composing SMS messages, the input field supports the following text entry features:
* Type <kbd>Enter</kbd> to send your message, or click the send icon in the input field.
* Insert newline characters by typing <kbd>Shift</kbd>+<kbd>Enter</kbd> (displays as **⮠**)
* Insert Emoji (👍️💯️🍇️☃️🐶️) characters using any of the following...
  1. Right-click on the input field and select "Insert Emoji"
  1. Type the Emoji name between `:` characters: <code>:<var>name</var>:</code>
     (e.g. `:dog:` becomes 🐶️)
  1. Type `:` followed by a few letters of the name, to see a list of possible matches.

#### SMS Legacy

For users with [devices that still don't support SMS history](../issues/320), there is an experimental legacy-mode available:

![Messaging - Contacts (Legacy)][messaging-legacy-contacts] ![Messaging - Conversation (Legacy)][messaging-legacy-conversation]

The legacy interface can be enabled in a paired device's Advanced settings, in the Experimental section at the end of the list:

![Settings - SMS Legacy][settings-device-advanced-experimental]

### Telephony

Notifies you of incoming and in progress phone calls. Notifications for incoming calls will allow you to mute the ringer. You can choose to automatically adjust the system volume and pause playing media when the phone is ringing or answered.

![Telephony Settings][settings-device-telephony]

## Desktop Integration

### Desktop Contacts

> ***NOTE:** Prior to v31 GSConnect used libfolks as contact provider*

GSConnect can use Evolution Data Server (GNOME Online Account, local address book, etc) as a source for contacts if the required libraries are installed. To use desktop contacts instead of the remote device, you must disable the *Contacts* plugin in the *Advanced* device settings.

For most distributions the required libraries will be installed with the `evolution-data-server` package. Please see the [required dependencies table](Installation#desktop-contacts) for your distribution.

### Media Players

Not yet supported.

### Notifications

* Notification Forwarding
* Repliable Notifications

### System Battery

UPower for laptop batteries and UPS devices.

### URI Handlers

GSConnect can serve as a handler to open several types of URIs. The behaviour is dependent on both the URI type and the target device.

* `file:` URIs

  `file://` URIs for local files are accepted as an indication the file is to be shared and present a dialog for choosing a target device.
* `sms:` URIs

   `sms:` URIs are accepted in the form `sms:555-555-5555`, optionally with a message body in the form `sms:555-555-5555?body=A message`.
* `tel:` URIs

  `tel:` URIs are accepted in the form `tel:555-555-5555` as an indication that a call will be placed on the device. KDE Connect Android will open the default dialer and fill the phone number entry, but will not dial.

## Extensions

### Files Extension
    
If supported, a list of devices that can receive files will be added to the context menu in Files (Nautilus) or Nemo. Clicking on a device will send the currently selected files to that device.

![Files Integration][files-integration]

In order for the extension to work, you must have [the Python extension for your file manager](Installation#files-integration-nautilus--nemo-) (`nautilus-python` or `nemo-python`) installed.

### WebExtension (Chrome & Firefox)

The WebExtension allows you to either open links directly in your device's browser or share with a contact by SMS.

[<img alt="Available in the Chrome Web Store" src="https://developer.chrome.com/webstore/images/ChromeWebStore_BadgeWBorder_v2_206x58.png" align="middle" hspace="12"/>][chrome] [<img src="https://addons.cdn.mozilla.net/static/img/addons-buttons/AMO-button_1.png" alt="Get the Add-On" align="middle">][firefox]

---

![Web Browser Integration][webextension-screenshot]

[settings-device-sharing]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-sharing.png
[settings-device-commands]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-commands.png
[settings-device-notifications]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-notifications.png
[settings-device-telephony]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-telephony.png
[settings-device-keyboard-shortcuts]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-keyboard-shortcuts.png
[settings-device-advanced]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-advanced.png

[shell-user-menu-device]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/shell-user-menu-device.png

[messaging-contacts]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/messaging-contacts.png
[messaging-conversation]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/messaging-conversation.png
[messaging-legacy-contacts]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/messaging-legacy-contacts.png
[messaging-legacy-conversation]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/messaging-legacy-conversation.png
[settings-device-advanced-experimental]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-advanced-experimental.png

[notification-repliable]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/notification-repliable.png
[notification-repliable-dialog]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/notification-repliable-dialog.png
[notification-repliable-quickreply]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/notification-repliable-quickreply.png

[share-chooser-dialog]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/share-chooser-dialog.png

[files-integration]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/extensions/nautilus-screenshot.png

[chrome]: https://chrome.google.com/webstore/detail/gsconnect/jfnifeihccihocjbfcfhicmmgpjicaec
[firefox]: https://addons.mozilla.org/en-US/firefox/addon/gsconnect/
[webextension-screenshot]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/extensions/webextension-screenshot.png
