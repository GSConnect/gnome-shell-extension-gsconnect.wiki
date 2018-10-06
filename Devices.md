> ***THIS PAGE IS INCOMPLETE AND/OR OUTDATED***

## Main Page
![Devices Page][preferences-devices-page]

### Public Name
**The name visible to other devices**

The public name is the name that will visible to other devices using the KDE Connect protocol.
    
## Device Page

Each connected or paired device will be given its own page for pairing, plugin configuration and keyboard shortcut assignment. The list of devices on the left displays devices that are paired or connected and can be refreshed using the button at the bottom.

When an unpaired device becomes disconnected, it will automatically be removed from the list and its page will become inaccessible.

![Device Page][preferences-devices-device]
    
### Status Area
There is a small status area where summary information and controls for pairing and reconnection (if paired and disconnected) are available. You can unpair or request pairing with a device by clicking the lock icon.

### Plugins
The plugins section will be populated with a list of plugins supported by the device, with controls for enabling, disabling and configuration (if applicable). A full list of plugins and their capabilities supported by GSConnect is available in the sidebar.

#### Battery

Allows you to monitor the battery level and charging state of a remote device, as well as report local battery statistics. If the battery level of your device reaches the "threshold" level, which is usually defined by the "Battery Saver" feature of Android devices (eg. 15%), a warning notification will be shown which may have a button allowing you to make the device ring to quickly find it.

![Battery plugin as seen in the Device Menu](https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-menu-battery.png)

#### Contacts

Work In Progress

#### Clipboard

Allows you to sync the desktop and remote device clipboard content (**text** only). You can choose the direction of automatic sync and assign keyboard shortcuts to "push" and "pull" the current clipboard content.

#### Find My Phone

Allows you to make a remote device ring to help quickly locate it. It also allows remote devices to do the same.

![Locate Device plugin as seen in the Device Menu][device-menu-locate]

#### Mousepad

Allows a remote device to control the desktop mouse and keyboard. This plugin is disabled on Wayland ([Accessibility + Wayland](https://wiki.gnome.org/Accessibility/Wayland)).

#### MPRIS

The Media Player Control plugin allows remote devices to control local MPRIS2 capable media players on your desktop.

#### Notification

Allows you to sync notifications between two devices, with options for what notifications to forward.

#### Ping

Allows you to send and receive pings to/from remote devices, with an optional message. Currently there is no user interface for sending pings.

#### Run Commands

Allows you define local commands that can be executed by remote devices and execute remote commands defined by remote devices. The commands are run with `/bin/sh -c`.

#### SFTP

Allows you to mount device filesystems and browse the files. Usually the filesystem will delay connecting until the directory is accessed. It can be mounted using the menu action otherwise.

![Browse Files as seen in the Device Menu](https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-menu-browse.png)

There are a number of known issues with SFTP/SSHFS on Android; See the [bugs posted on the KDE Connect bug tracker](https://bugs.kde.org/buglist.cgi?quicksearch=kdeconnect%20sftp) before opening an issue.

#### Share

The Share Plugin allows you send and receive files or links. Received files will be saved in Downloads.

![Share Dialog](https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/share-window.png)

![Share as seen in the Device Menu](https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-menu-share.png)

If you have Nautilus Integration enabled, you can also send files (but not directories) from the file browser context menu.

#### SMS

Work In Progress

#### Telephony

Notifies you of incoming and in progress phone calls. Notifications for incoming calls will allow you to mute the ringer. You can choose to automatically adjust the system volume and pause playing media when the phone is ringing or answered.

### Keyboard Shortcuts
The extension allows you to assign keyboard shortcuts to the device menu and functions for quick access.

* [**Open Menu**](Preferences#show-indicators) - Open the menu determined by the [Show Indicators](Preferences#show-indicators) preference
* [**Send SMS**](SMS) - Open a new SMS window
* [**Locate Device**](Locate-Device-Plugin) - Locate the device by causing it to ring
* [**Browse Files**](Browse-Files-Plugin) - Open the device menu, mount the device and expand the directory list
* [**Share File/URL**](Share-Plugin) - Open a File Chooser Dialog for sharing file or links with the device

#### Shortcut Conflicts

* Extension shortcuts will be rejected if already registered for another device function or by the Gnome Control Center
* A keyboard shortcut set in Gnome Control Center will override an extension shortcut **without warning**
* Extension shortcuts are bound to the *global* Gnome Shell area and will override *local* window shortcuts **without warning**

[preferences-devices-page]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/preferences-devices-page.png
[preferences-devices-device]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/preferences-devices-device.png
