## Desktop Integration

### Desktop Contacts

* GNOME Contacts (libfolks/GNOME Online Accounts)

### Laptop Battery

UPower for laptop batteries and UPS devices.

### Media Players

Not yet supported. In future remote Media Players will be integrated into the desktop environment.

### Notifications

* Notification Forwarding

* Repliable Notifications

### URI Handlers

* `file:` URI's
* `sms:` URI's
* `tel:` URI's

## Device Features

### Battery

Allows you to monitor the battery level and charging state of a remote device, as well as report local power statistics. A low battery notification will be shown if the device requests it, which may have a button allowing you to ring the device.

### Contacts

Allows you to use the remote device as a source for contacts. Desktop contacts (libfolks) will only be used as a source for this device if this plugin is disabled.

### Clipboard

Allows you to sync the desktop and remote device clipboard content (**text** only). You can choose the direction of automatic sync and assign keyboard shortcuts to "push" and "pull" the current clipboard content.

### Find My Phone

Allows you to make a remote device ring to help quickly locate it. It also allows remote devices to do the same.

### Mousepad

Allows a remote device to control the desktop mouse and keyboard. This plugin is also used by the Presentation Remote.

This plugin is **disabled on Wayland** ([Accessibility + Wayland](https://wiki.gnome.org/Accessibility/Wayland)).

### MPRIS

The Media Player Control plugin allows remote devices to control local MPRIS2 capable media players on your desktop.

### Notification

Allows you to sync notifications between two devices, with options for what notifications to forward. Some Android apps allow you to "quick reply", such as Telegram and most SMS apps.

![Notifications Settings][settings-device-notifications]

### Ping

Allows you to send and receive pings to/from remote devices, with an optional message. Currently there is no user interface for sending pings.

### Run Commands

Allows you define local commands that can be executed by remote devices and execute remote commands defined by remote devices. The commands are run with `/bin/sh -c`.

![Commands Settings][settings-device-commands]

### SFTP

Allows you to mount device filesystems and browse the files. Usually the filesystem will delay connecting until the directory is accessed. It can be mounted using the menu action otherwise.

There are a number of known issues with SFTP/SSHFS on Android; See the [bugs posted on the KDE Connect bug tracker](https://bugs.kde.org/buglist.cgi?quicksearch=kdeconnect%20sftp) before opening an issue.

### Share

The Share Plugin allows you send and receive files or links. Received files will be saved in Downloads.

![Share Dialog](https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/share-window.png)

If you have Nautilus Integration enabled, you may also send files (but not directories) from the file browser context menu.

### SMS

Allows you to send and receive SMS messages using the Messaging window. This will only work for Android apps which use the standard database for storing messages. Both Signal and Samsung Messages are known *not* to work with this plugin.

![Messaging - Contacts List][messaging-contacts]

![Messaging - Conversation][messaging-conversation]

### Telephony

Notifies you of incoming and in progress phone calls. Notifications for incoming calls will allow you to mute the ringer. You can choose to automatically adjust the system volume and pause playing media when the phone is ringing or answered.

![Telephony Settings][settings-device-telephony]

## Application Extensions

### Files Extension (Nautilus)
    
If supported, a list of devices that can receive files will be added to the Files (Nautilus) context menu. Clicking on a device will send the currently selected files to that device.

![Files Integration][files-integration]

### WebExtension (Chrome & Firefox)

The WebExtension allows you to either open links directly in your device's browser or share with a contact by SMS.

[<img alt="Available in the Chrome Web Store" src="https://developer.chrome.com/webstore/images/ChromeWebStore_BadgeWBorder_v2_206x58.png" align="middle" hspace="12"/>][chrome] [<img src="https://addons.cdn.mozilla.net/static/img/addons-buttons/AMO-button_1.png" alt="Get the Add-On" align="middle">][firefox]

---

![Web Browser Integration][webextension-screenshot]

[settings-device-sharing]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/gsconnect/settings-device-sharing.png
[settings-device-commands]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/gsconnect/settings-device-commands.png
[settings-device-notifications]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/gsconnect/settings-device-notifications.png
[settings-device-telephony]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/gsconnect/settings-device-telephony.png
[settings-device-keyboard-shortcuts]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/gsconnect/settings-device-keyboard-shortcuts.png
[settings-device-advanced]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/gsconnect/settings-device-advanced.png

[messaging-contacts]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/gsconnect/messaging-contacts.png
[messaging-conversation]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/gsconnect/messaging-conversation.png

[files-integration]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/nautilus-integration.png

[chrome]: https://chrome.google.com/webstore/detail/gsconnect/jfnifeihccihocjbfcfhicmmgpjicaec
[firefox]: https://addons.mozilla.org/en-US/firefox/addon/gsconnect/
[webextension-screenshot]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/webextension-screenshot.png