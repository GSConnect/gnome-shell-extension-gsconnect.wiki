***THIS PAGE IS INCOMPLETE***

### Functionality
The Telephony Plugin allows you to be notified of incoming calls, in progress calls and missed calls. If you have the [Media Player Control](Media-Player-Control-Plugin) plugin enabled, it can also be configured pause (and later resume) MPRIS2 media players when an incoming or in progress call is detected.

The Telephony plugin also allows you to both send and receive SMS messages. The [SMS page](SMS) has more information about the SMS Application used send and receive messages.

![Telephony Plugin as seen in the Device Menu][device-menu-sms]

### Settings
![Telephony Plugin Settings][plugin-settings-telephony]

#### Phone Calls
* **Missed Call Notification**

  If a call is missed a notification will shown.
* **Incoming Call Notification**

  When the device begins ringing a notification will be shown with a button titled "Mute" that allows you to silence the incoming call (without rejecting the call).
* **Call In Progress Notification**

  When an incoming call is answered a notification will be shown.
* **Pause Music**

  If the [Media Player Control](Media-Player-Control-Plugin) plugin is enabled, you can choose to have playing media paused when a call is incoming or answered. The media will resume once the phone has stopped ringing or the call has been ended.

#### SMS
* **SMS Notification**

  When an SMS message is received a notification will be shown with a button titled "Reply" that will open a new SMS window with the sender's name (or phone number) and the message populated. If a conversation is in progress in an open SMS window, the message will be added to that window and it will be presented.
* **Autoreply to SMS**

  When an SMS message is received an SMS window will automatically be opened with the sender's name (or phone number) and the message populated. If a conversation is in progress in an open SMS window, the message will be added to that window and it will be presented.

### Known Issues
* Missed call notifications don't indicate the time of the call
* Sometimes SMS sender name matching doesn't work and more than one window is opened for the same contact

### Planned Features
* Possibly add the option to mute the system volume, for users that use non-MPRIS2 enabled players (eg. Google Music) or are watching videos on YouTube, etc.

[device-menu-sms]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-menu-sms.png
[plugin-settings-telephony]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/plugin-settings-telephony.png