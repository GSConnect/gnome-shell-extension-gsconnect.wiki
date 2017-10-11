These are some frequently asked questions, and a few pre-emptive answers to help new-comers out. Feel free to direct people here, but try to be polite - we've all been new somewhere!

* [Features](#features)
  * [Can you implement X?](#can-you-implement-x)
* [SMS](#sms)
  * [Can I send messages to multiple people?](#can-i-send-messages-multiple-people)
  * [Can I send MMS messages or attach images and files?](#can-i-send-mms-messages-or-attach-images-and-files)
  * [Can I reply to incoming SMS messages like in KDE?](#can-i-reply-to-incoming-sms-messages-like-in-kde)

## Features
A full list of available features with links to information on specific topics is available on the [Features](Features) page of the Wiki.
### Can you implement X?

There are two things to keep in mind when making feature requests:

1. The limitations of the KDE Connect protocol
  
    In order for a protocol-based feature to implemented, it must be implemented on both devices which are communicating with each other. For example, you can not request a list of contacts directly from an Android device because the KDE Connect Android app does not support this, therefore the extension can not implement this feature.

2. This extension (generally) conforms to the [Gnome Shell Design Principles][design] and [Gnome Human Interface Guidelines][hig]

     In short, the goal here is to have a simple, self-teaching interface that integrates Gnome Shell with your devices as transparently as possible. Requests for UI elements that few will use will not be implemented because they clutter the user experience for all but the few that use them. Settings and options to cover situations that few will ever encounter will not be implemented because they confuse users and needlessly complicate the internals of the extension.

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