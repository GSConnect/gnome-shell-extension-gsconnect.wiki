### Functionality
The Telephony Plugin notifies you of phone calls and messages and allows you to send and receive SMS messages.

The plugin can be configured to adjust the system volume and microphone during incoming and answered calls and, if you have the [Media Player Control](Media-Player-Control-Plugin) plugin enabled, it can also be configured pause (and later resume) MPRIS2 media players.

When an incoming call is detected, the notification shown will include a button allowing you to silence the ringing (without rejecting the call), while a missed call notification will include a button allowing you to reply by SMS.

When an SMS message is received, you can reply to it by clicking the body of the notification. A new SMS window can always be opened using the button in the device menu.

![Telephony Plugin as seen in the Device Menu][device-menu-sms]

The [SMS page](SMS) has more information about messaging and the application used send and receive messages.

#### Contacts Integration
The extension will automatically cache contact information whenever possible, but better integration requires an external provider. [Folks][folks] can retrieve contacts from the local address book, Evolution, and any [Gnome Online Accounts][goa] (eg. Google Contacts, NextCloud) or [GData][gdata] can retrieve contacts for Google accounts authorized in [Gnome Online Accounts][goa].

[Folks][folks] requires:
  * Fedora: `folks`
  * Ubuntu: `libfolks-dev`, `libfolks-eds25`

[GData][gdata] requires:
  * Fedora: `gnome-online-accounts`, `libgdata`
  * Ubuntu: `gir1.2-goa-1.0`, `gir1.2-gdata-0.0`

### Settings
![Telephony Plugin Settings][plugin-settings-telephony]

#### Incoming Calls
* **System Volume**

  When an incoming call is detected, you can choose to have the system volume lowered, muted or left as is.
* **Pause Music**

  If the [Media Player Control](Media-Player-Control-Plugin) plugin is enabled, you can choose to have playing media paused when an incoming call has been detected. The media will resume once the phone has stopped ringing, the call has been rejected or the phone call has concluded.

#### In Progress Calls
* **System Volume**

  When a call is answered, you can choose to have the system volume lowered, muted or left as is.
* **Mute Microphone**

  When a call is answered, you can choose to have the microphone muted for the duration of the call.
* **Pause Music**

  If the [Media Player Control](Media-Player-Control-Plugin) plugin is enabled, you can choose to have playing media paused when an incoming call is answered. The media will resume once the phone call has concluded.

### Known Issues
* Missed call notifications don't indicate the time of the call
* Sometimes SMS sender name matching doesn't work and more than one window is opened for the same contact

[device-menu-sms]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-menu-sms.png
[plugin-settings-telephony]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/plugin-settings-telephony.png
[folks]: https://wiki.gnome.org/Projects/Folks
[goa]: https://help.gnome.org/users/gnome-help/stable/accounts.html
[gdata]: https://wiki.gnome.org/Projects/libgdata