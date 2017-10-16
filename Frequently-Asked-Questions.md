These are some frequently asked questions, and a few pre-emptive answers to help new-comers out. Feel free to direct people here, but try to be polite - we've all been new somewhere!

* [Requests](#requests)
  * [Can you implement X?](#can-you-implement-x)
  * [Can you support Gnome Shell version X?](#can-you-support-gnome-shell-version-x)
* [Plugins](#plugins)
  * [Why can't I use Remote Input in Wayland?](#why-cant-i-use-remote-input-in-wayland)
* [SMS](#sms)
  * [Can I send messages to multiple people?](#can-i-send-messages-multiple-people)
  * [Can I send MMS messages or attach images and files?](#can-i-send-mms-messages-or-attach-images-and-files)
  * [Can I reply to incoming SMS messages like in KDE?](#can-i-reply-to-incoming-sms-messages-like-in-kde)

## Requests
### Can you implement X?
There are two things to keep in mind when making feature requests:

1. The limitations of the KDE Connect protocol
  
    In order for a protocol-based feature to implemented, it must be implemented on both devices which are communicating with each other. For example, you can not request a list of contacts directly from an Android device because the KDE Connect Android app does not support this, therefore the extension can not implement this feature.

2. This extension follows the [Gnome Shell Design Principles][design] and [Gnome Human Interface Guidelines][hig]

     The goal of this extension is to integrate you devices into Gnome Shell as transparently as possible, rather than being a program you use. When possible, the extension will try to draw from Gnome settings and re-use established interface patterns, rather than re-implement or re-invent them. Additionally, requests for UI elements or settings that few will use will probably be refused.

### Can you support Gnome Shell version X?

Currently, only Gnome Shell 3.24 and 3.26 are officially supported. If you find the extension works with an older version, you may open an issue to have it added to the list of compatible versions, but it will not be officially supported.

Why? Generally, users running older versions of Gnome Shell are doing so because they are running distributions such as an Ubuntu Long-Term Service (LTS) release or something similar. This means not only supporting older versions of Gnome Shell, but also Javascript and many other libraries which makes debugging a difficult and long process.

## Plugins
There is more information for each plugin on their dedicated Wiki pages, including known issues.
### Why can't I use **Remote Input** in Wayland?

The Remote Input plugin uses AT-SPI to synthesize mouse and keyboard events, which is not functional in Wayland. See the [Remote Input](Remote-Input-Plugin#known-issues) plugin page for more information.

## SMS Messaging
There is more detailed information about SMS support in the [SMS Page](SMS) of the Wiki.
### Can I send messages to multiple people?

Yes, separate the contacts and/or phone numbers with a semi-colon (`;`).

### Can I send MMS messages or attach images and files?

No, this is not supported by the KDE Connect protocol. Your best option is to send links to any multimedia that you wish to share.

### Can I reply to incoming SMS messages like in KDE?

Yes, however this feature is still considered experimental.


[design]: https://wiki.gnome.org/Projects/GnomeShell/Design/Principles
[hig]: https://developer.gnome.org/hig/stable/