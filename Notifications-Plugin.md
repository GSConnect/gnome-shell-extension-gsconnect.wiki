### Functionality
The Notifications Plugin allows you to sync notifications between two devices.

#### Receiving Notifications
When a **remote** notification is shown, it can be cleared locally by clicking the **x** button in the top-right corner, or cleared on both sides by clicking the body of the notification.

If the [Telephony](Telephony) plugin is enabled, duplicated notifications will be associated with their corresponding events and either silenced or marked as read accordingly. If the notification has no corresponding event, the notification will emulate the functionality of a Telephony notification if the contact is recognized. This requires the contact be cached or [Contact Integration](Telephony#contact-integration) support.

#### Sending Notifications
When a **local** notification is shown, it will be sent to the remote device and added to the list of known notifying applications. You can choose to prevent specific application notifications from being sent by disabling them in the [Settings](#settings) dialog.

### Settings
![Notifications Plugin Settings][plugin-settings-notifications]

* **Receive Notifications**

  Disable this to prevent remote notifications from being shown locally.
* **Send Notifications**

  Disable this to prevent any notifications from being sent to remote devices.
* **Sync Icons**

  Disable this to prevent uploading and downloading notification icons.

* **Applications**

  Disable or Enable applications on a case-by-case basis to prevent their notifications from being sent to remote devices.

### Known Issues
* It's not possible to clear local notifications from the remote device.
* There is new functionality in the protocol allowing replies to even non-SMS messages that isn't yet supported

[plugin-settings-notifications]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/plugin-settings-notifications.png