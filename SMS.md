***THIS PAGE IS INCOMPLETE***

![SMS Application Window][sms-window]

Sending SMS messages straight from your desktop is a desirable feature for most people. Unfortunately, the SMS features of the KDE Connect protocol are still rather limited, but the SMS Application does its best to smooth the rough edges and integrate into Gnome Shell. See the [Known Issues](#known-issues) section for information on current state of SMS support and some of the limitations.

### Contacts Auto-Complete

![SMS Application Window showing Contacts Auto-Completion][sms-contact-auto-complete]

Contacts integration and auto-completion is offered as an ***optional*** feature that supports either [Folks][folks] and/or [Gnome Online Accounts][goa] and requires:

* Any account in a service supported by Folks (eg. Gnome Online Accounts, Evolution)
* Folks GIR
  * Fedora: `folks`
  * Ubuntu: `gir1.2-folks-0.6`
* GLib Development files
  * Fedora: `glib2-devel`
  * Ubuntu: `glib2.0-dev`

***OR***

* A Google account authenticated in Gnome Online Accounts
* Gnome Online Accounts GIR
  * Fedora: `gnome-online-accounts`
  * Ubuntu: `gir1.2-goa-1.0`
* GData GIR
  * Fedora: `libgdata`
  * Ubuntu: `gir1.2-gdata-0.0`

Please note, this feature is difficult to test for all possible account types. If you encounter problems or accounts that seem unsupported, please follow the instructions in the [Debugging](Debugging) page of the Wiki and [open a new issue][new-issue].

### Two-Way Conversations

![SMS Application Window showing Two-Way Conversation][sms-two-way-conversation]

Two-Way conversations are considered a supported feature of GSConnect, but is still a work in progress and may contain some bugs. You must have both the *Telephony* plugin enabled for this feature to work.

### Known Issues

Incoming SMS messages currently display two notifications; one for the event of receiving a message and one for notification that there is an unread message on your phone (since you aren't holding it).

[sms-window]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-window.png
[sms-contact-auto-complete]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-contact-auto-complete.png
[folks]: https://wiki.gnome.org/Projects/Folks
[goa]: https://help.gnome.org/users/gnome-help/stable/accounts.html
[new-issue]: ../../issues/new
[sms-two-way-conversation]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-two-way-conversation.png