If the [Telephony](Telephony-Plugin) plugin is enabled, you can use the built-in SMS Application to send and reply to SMS messages.

![SMS Application Window][sms-window]

The SMS application offers a number of features including:

* multi-recipient, [two-way conversations](#two-way-conversations)
* [contact auto-completion](#contact-auto-completion).
* contact avatars, colored message bubbles and clickable links

Unfortunately, the KDE Connect protocol only supports sending and receiving text messages, so you can't send MMS messages or sync your contacts directly with your phone.

### Contact Auto-Completion
Contact Auto-Completion allows you to search and select recipients from the entry in the header bar of the SMS Application. The extension will automatically cache contact information whenever possible, but better integration requires an [external provider](Telephony#contacts-integration).

![SMS Application Window showing Contacts Auto-Completion][sms-contact-auto-complete]

### Two-Way Conversations
Two-way conversations support multiple recipients, contact avatars and message bubbles with randomly selected colors.

![SMS Application Window showing Two-Way Conversation][sms-two-way-conversation]

Once you select a contact, the message view will be revealed and the people included in the conversation will be listed in the title bar of the window, with the phone number visible if there is only one. To remove people from the conversation or add more you can use the button on the left of the title bar.

If you haven't installed the dependencies to [integrate contacts](Telephony#contacts-integration) an avatar will only be visible once a person sends you a message. If an avatar is not available a default avatar will be used.

Each person in the conversation will be randomly assigned a unique color for their messages (and default avatar), which will appear on the left side of the message view.

### Known Issues
* Sometimes incoming contact names/phone numbers aren't matched correctly to open windows.

### Planned Features
* Multi-line message input

[sms-window]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-window.png
[sms-contact-auto-complete]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-contact-auto-complete.png
[new-issue]: ../../issues/new
[sms-two-way-conversation]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/sms-two-way-conversation.png