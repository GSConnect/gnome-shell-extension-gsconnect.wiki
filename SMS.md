If the [Telephony](Telephony-Plugin) plugin is enabled, you can use the built-in SMS Application to send and reply to SMS messages. It offers multi-recipient, [two-way conversations](#two-way-conversations) with avatars, colored message bubbles and optional [contact auto-completion](#contact-auto-completion).

![SMS Application Window][sms-window]

Unfortunately, the KDE Connect protocol only supports sending and receiving text messages, so you can't send MMS messages or sync your contacts directly with your phone.

### Contact Auto-Completion
Contact Auto-Completion allows you to search and select recipients for SMS messaging from the entry in the header bar of the SMS Application. Below is a screenshot of auto-completion in action.

![SMS Application Window showing Contacts Auto-Completion][sms-contact-auto-complete]

#### Dependancies
Below are the two ways to integrate your contacts into the SMS Application, with their requirements:

1. [Folks][folks] which supports Evolution and [Gnome Online Accounts][goa] (eg. Google Contacts, NextCloud):
    * Folks GIR (Fedora: `folks`, Ubuntu: `gir1.2-folks-0.6`)
    * GLib Development files (Fedora: `glib2-devel`, Ubuntu: `glib2.0-dev`)
2. Google Contacts via [Gnome Online Accounts][goa]
    * Gnome Online Accounts GIR (Fedora: `gnome-online-accounts`, Ubuntu: `gir1.2-goa-1.0`)
    * GData GIR (Fedora: `libgdata`, Ubuntu: `gir1.2-gdata-0.0`)

If you encounter problems or accounts that seem unsupported, please [open a new issue][new-issue].

### Two-Way Conversations
Two-way conversations support multiple recipients, contact avatars and message bubbles with randomly selected colors.

![SMS Application Window showing Two-Way Conversation][sms-two-way-conversation]

Once you select a contact, the message view will be revealed and the people included in the conversation will be listed in the title bar of the window, with the phone number visible if there is only one. To remove people from the conversation or add more you can use the button on the left of the title bar.

Full integration of contacts is still a work in progress, so an avatar will only be visible once a person sends you a message. If a person hasn't sent you a message yet or doesn't have an avatar a default avatar will be used.

Each person in the conversation will be randomly assigned a unique color for their messages (and default avatar), which will appear on the left side of the message view.

Two-Way conversations are a supported feature, but still a work in progress and may contain some quirks. If you encounter problems, please [open a new issue][new-issue].

### Known Issues
* Incoming SMS messages currently display two notifications; one for the event of receiving a message and one for notification that there is an unread message on your phone (since you aren't holding it).
* Sometimes incoming contact names/phone numbers aren't matched correctly to open windows.

### Planned Features
* Automatically selected, coloured message bubbles (currently only orange is used) that work well with dark/light themes
* Multi-line message input

[sms-window]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-window.png
[sms-contact-auto-complete]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-contact-auto-complete.png
[folks]: https://wiki.gnome.org/Projects/Folks
[goa]: https://help.gnome.org/users/gnome-help/stable/accounts.html
[new-issue]: ../../issues/new
[sms-two-way-conversation]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-two-way-conversation.png