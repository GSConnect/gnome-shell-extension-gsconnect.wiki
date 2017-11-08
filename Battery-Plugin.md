### Functionality
The Battery Plugin allows you to monitor the battery level and charging state of a remote device as well as report local battery statistics.

#### Receiving Statistics
You can monitor the battery of the remote device in the indicator menu or User menu entry, depending on your settings.

![Battery plugin as seen in the Device Menu][device-menu-battery]

If the battery level of your device reaches the "threshold" level, which is usually defined by the "Battery Saver" feature of Android devices (eg. 15%), a warning notification will be shown. If you have the [Locate Device](Locate-Device-Plugin) plugin enabled, the notification will have a button allowing you to make the device ring to quickly find it.

#### Sending Statistics
If the device running the extension is a laptop, you can choose to report the battery level and charging state to the remote device. The extension will send a low battery warning if the battery is discharging and reaches the level specified in Gnome Settings (default: 10%).

### Settings
![Battery Plugin Settings][plugin-settings-battery]

* **Receive Statistics**

  Enable to monitor the remote battery level and charging state.
* **Send Statistics**

  Enable to report the local battery level and charging state to the remote device (Laptops only).

[device-menu-battery]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-menu-battery.png
[plugin-settings-battery]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/plugin-settings-battery.png