### Device Preferences

Each device has a menu with items for pairing, connecting and device actions if connected. The Sharing page contains the most commonly configured options, determining what information and actions the remote device can access.

![Device Settings - Sharing][settings-device-sharing]

### Plugins

All supported plugins are enabled by default and can be disabled in the **Advanced** page, even if unpaired. This allows you to restrict a device's permissions before giving it access.

![Device Settings - Plugins][settings-device-advanced-plugins]

Below is a brief overview of each plugin's purpose.

#### Battery

Allows you to monitor the battery level and charging state of a remote device, as well as report local power statistics. A low battery notification will be shown if the device requests it, which may have a button allowing you to ring the device.

#### Contacts

Allows you to use the remote device as a source for contacts. Desktop contacts (libfolks) will only be used as a source for this device if this plugin is disabled.

#### Clipboard

Allows you to sync the desktop and remote device clipboard content (**text** only). You can choose the direction of automatic sync and assign keyboard shortcuts to "push" and "pull" the current clipboard content.

#### Find My Phone

Allows you to make a remote device ring to help quickly locate it. It also allows remote devices to do the same.

#### Mousepad

Allows a remote device to control the desktop mouse and keyboard. This plugin is also used by the Presentation Remote.

This plugin is only available in X11 and Wayland sessions with [Pipewire][pipewire] support.

#### MPRIS

The Media Player Control plugin allows sharing control of media players between devices.

MPRISv2 media players on your desktop may be exported for remote devices to control. They will be exposed as the remote device sees fit, such as an Android media notification or the KDE Connect Android media player remote.

Remote players will be exported as local MPRISv2 players, and will be available as GNOME Shell media player notifications. Other applications may also use the MPRISv2 interface to control remote media players.

#### Notification

Allows you to sync notifications between two devices, with options for what notifications to forward. Some Android apps allow you to "quick reply", such as Telegram and most SMS apps.

#### Ping

Allows you to send and receive pings to/from remote devices, with an optional message. Currently there is no user interface for sending pings.

#### Presenter

Allows you to use the specialized presentation remote in KDE Connect Android to control pressntations and slides.

This plugin is only available in X11 and Wayland sessions with [Pipewire][pipewire] support.

#### Run Commands

Allows you define local commands that can be executed by remote devices and execute remote commands defined by remote devices.

* The commands are run with `/bin/sh -c`.
* If a device becomes unpaired, all launched processes will be killed.

#### SFTP

Allows you to mount device filesystems and browse the files. Usually the filesystem will delay connecting until the directory is accessed. It can be mounted using the menu action otherwise.

There are a number of known issues with SFTP/SSHFS on Android; See the [bugs posted on the KDE Connect bug tracker](https://bugs.kde.org/buglist.cgi?quicksearch=kdeconnect%20sftp) before opening an issue.

#### Share

The Share Plugin allows you send and receive files or links. Received files will be saved in Downloads.

![Share Dialog][share-chooser-dialog]

If you have Nautilus Integration enabled, you may also send files (but not directories) from the file browser context menu.

#### SMS

Allows you to send and receive SMS messages using the Messaging window. This will only work for Android apps which use the standard database for storing messages. Both Signal and Samsung Messages are known *not* to work with this plugin.

#### Telephony

Notifies you of incoming and in progress phone calls. Notifications for incoming calls will allow you to mute the ringer. You can choose to automatically adjust the system volume and pause playing media when the phone is ringing or answered.

### Keyboard Shortcuts

The extension allows you to assign keyboard shortcuts to device actions.

* Extension shortcuts will be rejected if already registered for another device function or by the GNOME Settings
* A keyboard shortcut set in GNOME Settings will override an extension shortcut **without warning**
* Extension shortcuts are bound to the *global* GNOME Shell area and will override *local* window shortcuts **without warning**

[pipewire]: https://pipewire.org/

[settings-device-advanced-plugins]: images/gsconnect/settings-device-advanced-plugins.png
[settings-device-sharing]: images/gsconnect/settings-device-sharing.png

[share-chooser-dialog]: images/gsconnect/share-chooser-dialog.png
