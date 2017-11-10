### Functionality
The Telephony Plugin allows you to be notified of incoming calls, in progress calls and missed calls. The plugin can be configured to adjust the system volume and microphone for incoming and answered calls. If you have the [Media Player Control](Media-Player-Control-Plugin) plugin enabled, it can also be configured pause (and later resume) MPRIS2 media players when an incoming or in progress call is detected.

The Telephony plugin will also notify you of incoming SMS messages and allow you to reply to and send messages. The [SMS page](SMS) has more information about the SMS Application used send and receive messages.

![Telephony Plugin as seen in the Device Menu][device-menu-sms]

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