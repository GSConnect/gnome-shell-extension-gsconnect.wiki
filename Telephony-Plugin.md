### Functionality
The Telephony Plugin allows you to be notified of incoming calls, in progress calls and missed calls. If you have the [Media Player Control](Media-Player-Control-Plugin) plugin enabled, it can also be configured pause (and later resume) MPRIS2 media players when an incoming or in progress call is detected.

The Telephony plugin also allows you to both send and receive SMS messages. The [SMS page](SMS) has more information about the SMS Application used send and receive messages.

![Telephony Plugin as seen in the Device Menu][device-menu-sms]

### Settings
![Telephony Plugin Settings][plugin-settings-telephony]

#### Phone Calls
* **Pause Music**

  If the [Media Player Control](Media-Player-Control-Plugin) plugin is enabled, you can choose to have playing media paused when a call is incoming or answered. The media will resume once the phone has stopped ringing or the call has been ended.

### Known Issues
* Missed call notifications don't indicate the time of the call
* Sometimes SMS sender name matching doesn't work and more than one window is opened for the same contact

### Planned Features
* Possibly add the option to mute the system volume, for users that use non-MPRIS2 enabled players (eg. Google Music) or are watching videos on YouTube, etc.

[device-menu-sms]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-menu-sms.png
[plugin-settings-telephony]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/plugin-settings-telephony.png