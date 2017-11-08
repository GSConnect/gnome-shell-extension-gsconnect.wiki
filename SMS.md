If the [Telephony](Telephony-Plugin) plugin is enabled, you can use the built-in SMS Application to send and reply to SMS messages.

![SMS Application Window][sms-window]

The SMS application offers a number of features including:

* multi-recipient conversations
* [two-way conversations](#two-way-conversations)
* contact avatars
* colored message bubbles with clickable links
* [contact auto-completion](#contact-auto-completion).

Unfortunately, the KDE Connect protocol only supports sending and receiving text messages, so you can't send MMS messages or sync your contacts directly with your phone.

### Contact Auto-Completion
Contact Auto-Completion allows you to search and select recipients for SMS messaging from the entry in the header bar of the SMS Application. The extension will cache incoming contact information as well as it can, but better integration is possible with an external provider.

![SMS Application Window showing Contacts Auto-Completion][sms-contact-auto-complete]

#### Dependencies
Either [Folks][folks] which supports Evolution and Gnome Online Accounts (eg. Google Contacts, NextCloud):
  * Fedora: `folks`
  * Ubuntu: `libfolks-dev`, `libfolks-eds25`

Or Google Contacts via [Gnome Online Accounts][goa]
  * Fedora: `gnome-online-accounts`, `libgdata`
  * Ubuntu: `gir1.2-goa-1.0`, `gir1.2-gdata-0.0`

If you encounter problems or accounts that seem unsupported, please [open a new issue][new-issue].

### Two-Way Conversations
Two-way conversations support multiple recipients, contact avatars and message bubbles with randomly selected colors.

![SMS Application Window showing Two-Way Conversation][sms-two-way-conversation]

Once you select a contact, the message view will be revealed and the people included in the conversation will be listed in the title bar of the window, with the phone number visible if there is only one. To remove people from the conversation or add more you can use the button on the left of the title bar.

If you haven't installed the dependencies to integrate contacts from Folks or Google an avatar will only be visible once a person sends you a message. If an avatar is not available a default avatar will be used.

Each person in the conversation will be randomly assigned a unique color for their messages (and default avatar), which will appear on the left side of the message view.

If you encounter problems with two-way conversations, please [open a new issue][new-issue].

### Known Issues
* Sometimes incoming contact names/phone numbers aren't matched correctly to open windows.

### Planned Features
* Multi-line message input

[sms-window]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-window.png
[sms-contact-auto-complete]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-contact-auto-complete.png
[folks]: https://wiki.gnome.org/Projects/Folks
[goa]: https://help.gnome.org/users/gnome-help/stable/accounts.html
[new-issue]: ../../issues/new
[sms-two-way-conversation]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-two-way-conversation.png