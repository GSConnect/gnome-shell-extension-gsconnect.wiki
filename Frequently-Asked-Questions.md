**Please see [Troubleshooting](Troubleshooting) for help Connecting devices.**

Below is a list of common questions about GSConnect itself.

* [What is GSConnect?](#what-is-gsconnect)
* [Requests](#requests)
  * [Can you implement X?](#can-you-implement-x)
  * [Can you support Gnome Shell version X?](#can-you-support-gnome-shell-version-x)
  * [Can you support Cinnamon?](#can-you-support-cinnamon)
* [Networking](#networking)
  * [What ports do I need to open?](#what-ports-do-i-need-to-open)
  * [Can I connect devices over the Internet?](#can-i-connect-devices-over-the-internet)
* [Plugins](#plugins)
  * [Why do SFTP directories open in the wrong application?](#why-do-sftp-directories-open-in-the-wrong-application)
* [File Locations](#file-locations)
  * [Where are the cached files stored?](#where-are-cached-files-stored)
  * [Where are the settings stored?](#where-are-settings-stored)
  * [How can I reset all settings?](#how-can-i-reset-settings)
  
## What is GSConnect?

The KDE Connect project allows devices to securely share content such as notifications and files as well as interactive features such as SMS messaging and remote input. The KDE Connect team maintains cross-desktop, Android and Sailfish applications as well as an interface for KDE Plasma.

GSConnect is a complete implementation of KDE Connect especially for Gnome Shell with Nautilus, Chrome and Firefox integration. It is does not rely on the KDE Connect desktop application and will not work with it installed.

## Requests
### Can you implement X?
There are a few things to keep in mind when making feature requests:

1. **Protocol Features**
  
   Some features require changes or additions to the KDE Connect protocol and must be supported by both devices. GSConnect will not break or extend the KDE Connect protocol and these features must be requested with the KDE Connect team.

2. **Interface Features**

   GSConnect follows the [Gnome Shell Design Principles][design] and [Gnome Human Interface Guidelines][hig] and tries to integrate devices transparently with as little setup as possible. Requests for advanced settings and UI options will probably be refused, but you can still ask!
  
3. Features already implemented by KDE Connect

   All efforts are made to achieve feature parity with KDE Connect, and if possible are implemented parallel to upstream development. Requests to implement features from KDE Connect will always be accepted, but may take some time to implement.

### Can you support Gnome Shell version X?

As of v13 Gnome Shell 3.28+ is required. JavaScript and API features are required that are not available in older versions.

### Can you support Cinnamon?

Sorry, there are no plans to support Cinnamon. If you are interested in maintaining an upstream branch for Cinnamon, please open a [New Issue][new-issue] with a proposal.

## Connecting Devices
### Why can't I see my device?

The default port for discovering and connecting to devices is port 1716. If you have KDE Connect installed or running when GSConnect starts it will end up running on port 1717. Although the protocol allows using this port, the Android app will have trouble discovering devices and the `host:port` must be added manually.

![Manually adding a device](https://user-images.githubusercontent.com/1265208/37671023-009fca7a-2c28-11e8-9d14-3fe9f1831982.png)

If you have recently uninstalled KDE Connect, the service (`kdeconnectd`) may still be running and you will have to stop it and restart the GSConnect service. The easiest way to do that is by logging out and logging in again.

If you have a VPN running on your device (phone), that may block communications. Try turning the VPN off and see if communication is enabled.

### What ports do I need to open?

GSConnect uses ports between 1716 and 1764 over both TCP and UDP to connect and communicate with devices. See [Network Service Failed](Troubleshooting#network-service-failed).

### Can I connect devices over the Internet?

Devices are usually discovered by broadcasting a UDP packet to the LAN then receiving incoming TCP connections in response, or receiving a UDP packet from the LAN and responding by opening a TCP connection. There is nothing preventing connecting to devices over the Internet (WAN), so long as the IP address and port are reachable, but there is no support in the extension for initiating such connections.

### Why don't I see the "Mobile Devices" menu in the Gnome System menu?

Make sure the Gnome extension has not been disabled using the "Gnome Tweak Tool" or at https://extensions.gnome.org/local/.


## Plugins
There is an overview for each plugin on [Device](Devices#plugins) page.

### Why do SFTP directories open in the wrong application?

Sometimes an application will incorrectly register as the default handler for the `inode/directory` mime-type. This has been reported to occur with at least Disk Usage Analyzer (baobab) and Quod Libet. You can set the correct handler by running the following command in a terminal as a regular user:

    $ xdg-mime default org.gnome.Nautilus.desktop inode/directory

`org.gnome.Nautilus.desktop` can be replaced with another file manager or application if desired.

## File Locations

### Where are the cached files stored?

Cached files are stored in the user cache directory under gsconnect. Each device has it's own sub-directory, while the remaining files and folders are cached by the service:

    ~/.cache/gsconnect/2a3937ff8d7bcb8b/battery.json
    ~/.cache/gsconnect/folks/contacts.json
    ~/.cache/gsconnect/7b2c8d552e9043232d1466e28af55367.png

### Where are the settings stored?

Settings are stored in dconf using GSettings. You can access the settings using [dconf-editor][dconf-editor] at the path:

    /org/gnome/shell/extensions/gsconnect/

### How can I reset all settings?

There is currently no GUI element for resetting preferences to their default. You can reset all settings (including pairing certificates) for GSConnect from the command-line using:

    dconf reset -f /org/gnome/shell/extensions/gsconnect/

For all devices or just one device (including pairing certificates) with the command:

    dconf reset -f /org/gnome/shell/extensions/gsconnect/device/[<device-id>]

And for all of a device's plugins or just one device plugin with the command:

    dconf reset -f /org/gnome/shell/extensions/gsconnect/device/<device-id>/plugin/[<plugin-name>]


[new-issue]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/new
[design]: https://wiki.gnome.org/Projects/GnomeShell/Design/Principles
[hig]: https://developer.gnome.org/hig/stable/
[dconf-editor]: https://wiki.gnome.org/Projects/dconf#GUI_editor