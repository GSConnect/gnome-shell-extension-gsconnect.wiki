These are some frequently asked questions and answers to help newcomers out.

* [Requests](#requests)
  * [Can you implement X?](#can-you-implement-x)
  * [Can you support Gnome Shell version X?](#can-you-support-gnome-shell-version-x)
  * [Can you support Cinnamon?](#can-you-support-cinnamon)
  * [What is the difference to "usual" KDE Connect/Mconnect?](#what-is-the-difference-to-usual-kde-connect-mconnect)
* [Connecting Devices](#connecting-devices)
  * [Why can't I see my device?](#why-cant-i-see-my-device)
  * [What ports do I need to open?](#what-ports-do-i-need-to-open)
  * [Can I connect devices over the Internet?](#can-i-connect-devices-over-the-internet)
  * [Why don't I see the "Mobile Devices" menu in the Gnome System menu?](#why-dont-i-see-the-mobile-devices-menu-in-the-gnome-system-menu)
* [Plugins](#plugins)
  * [Why can't I use Remote Input in Wayland?](#why-cant-i-use-remote-input-in-wayland)
  * [Why do SFTP directories open in the wrong application?](#why-do-sftp-directories-open-in-the-wrong-application)
* [SMS](#sms)
  * [Can I send messages to multiple people?](#can-i-send-messages-multiple-people)
  * [Can I send MMS messages or attach images and files?](#can-i-send-mms-messages-or-attach-images-and-files)
  * [Can I reply to incoming SMS messages like in KDE?](#can-i-reply-to-incoming-sms-messages-like-in-kde)
* [Preferences](#preferences)
  * [Where are the settings stored?](#where-are-settings-stored)
  * [How can I reset all settings?](#how-can-i-reset-settings)

## Requests
### Can you implement X?
There are two things to keep in mind when making feature requests:

1. The limitations of the KDE Connect protocol
  
    In order for a protocol-based feature to be implemented, it must be implemented on _both_ devices which are communicating with each other. For example, you can not request a list of contacts directly from an Android device because the KDE Connect Android app does not support this, therefore the extension cannot implement this feature.

2. This extension follows the [Gnome Shell Design Principles][design] and [Gnome Human Interface Guidelines][hig]

     The goal of this extension is to integrate your devices into Gnome Shell as transparently as possible, rather than being a program you use. When possible, the extension will try to draw from Gnome settings and re-use established interface patterns, rather than re-implement or re-invent them. Additionally, requests for UI elements or settings that few will use will probably be refused.

### Can you support Gnome Shell version X?

Only Gnome Shell 3.24 (GJS 1.48) and 3.26 (GJS 1.50) are supported. Most users running older versions of Gnome Shell are doing so because they are running distributions such as an Ubuntu Long-Term Service (LTS) release or something similar. This means not only supporting older versions of Gnome Shell but also Javascript and many other libraries which makes debugging a difficult and long process.

### Can you support Cinnamon?

Sorry, there are currently no plans to support Cinnamon. The most reasonable approach would be for someone familiar with Cinnamon extensions to maintain a fork kept in sync with master.

### What is the difference to "usual" KDE Connect/Mconnect?

In contrast to the [MConnect shell extension](https://github.com/andyholmes/gnome-shell-extension-mconnect) this GNOME extension does *not* require the KDE Connect or [Mconnect](https://github.com/bboozzoo/mconnect) server application to be installed. In fact, if you have them installed, you are urged to uninstall them when using this extension, because this GNOME extension has these things built-in.

## Connecting Devices
### Why can't I see my device?

The default port for discovering and connecting to devices is port 1716. If you have KDE Connect installed or running when GSConnect starts it will end up running on port 1717. Although the protocol allows using this port, the Android app will have trouble discovering devices and the `host:port` must be added manually.

![Manually adding a device](https://user-images.githubusercontent.com/1265208/37671023-009fca7a-2c28-11e8-9d14-3fe9f1831982.png)

If you have recently uninstalled KDE Connect, the service (`kdeconnectd`) may still be running and you will have to stop it and restart the GSConnect service. The easiest way to do that is by logging out and logging in again.

If you have a VPN running on your device (phone), that may block communications. Try turning the VPN off and see if communication is enabled.

### What ports do I need to open?

The KDE Connect protocol uses ports between 1716 and 1764 over both TCP and UDP to connect and communicate with devices.

For discovering and connecting to devices, the server will attempt to bind to port 1716 with TCP/UDP and if unavailable will start counting up to 1764 until it finds an open port. In principle, it *may* only be necessary to open port 1716 with TCP/UDP for device connections.

For file transfers, sftp, and syncing notification icons, the protocol uses ports between 1739 and 1764 over TCP, counting up from 1739 to 1764 until it finds an open port. In principle, it *may* only be necessary to open as many ports as concurrent transfers you expect to perform.

### Can I connect devices over the Internet?

Devices are usually discovered by broadcasting a UDP packet to the LAN then receiving incoming TCP connections in response, or receiving a UDP packet from the LAN and responding by opening a TCP connection. There is nothing preventing connecting to devices over the Internet (WAN), so long as the IP address and port are reachable, but there is no support in the extension for initiating such connections.

### Why don't I see the "Mobile Devices" menu in the Gnome System menu?

Make sure the Gnome extension has not been disabled using the "Gnome Tweak Tool" or at https://extensions.gnome.org/local/.


## Plugins
There is more information for each plugin on their dedicated Wiki pages, including known issues.
### Why can't I use **Remote Input** in Wayland?

The Remote Input plugin uses AT-SPI to synthesize mouse and keyboard events, which is not functional in Wayland. See the [Remote Input](Remote-Input-Plugin#known-issues) plugin page for more information.

### Why do SFTP directories open in the wrong application?

Sometimes an application will incorrectly register as the default handler for the `inode/directory` mime-type. This has been reported to occur with at least Disk Usage Analyzer (baobab) and Quod Libet. You can set the correct handler by running the following command in a terminal as a regular user:

    $ xdg-mime default org.gnome.Nautilus.desktop inode/directory

`org.gnome.Nautilus.desktop` can be replaced with another file manager or application if desired.

## SMS Messaging
There is more detailed information about SMS support in the [SMS Page](SMS) of the Wiki.
### Can I send messages to multiple people?

Yes, you can add people to a conversation using the button in the top-left of the SMS application. Any messages received from the people currently in a conversation will be logged in that window.

### Can I send MMS messages or attach images and files?

No, this is not supported by the KDE Connect protocol. Your best option is to send links to any multimedia that you wish to share.

### Can I reply to incoming SMS messages?

Yes, clicking the body of the notification will open a new window, log the message and add the sender as a recipient. If a conversation is in progress with the sender, the message will already be logged in that window and clicking the notification will present the window.

## Preferences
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


[design]: https://wiki.gnome.org/Projects/GnomeShell/Design/Principles
[hig]: https://developer.gnome.org/hig/stable/
[dconf-editor]: https://wiki.gnome.org/Projects/dconf#GUI_editor