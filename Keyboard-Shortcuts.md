Keyboard shortcuts can be assigned to device capabilities (such as *Send SMS*) on a device-by-device basis.

### Device Shortcuts
  * **Open Menu** - Open the indicator menu if [Device Indicators](Settings#device-indicators) is enabled, otherwise open the *Mobile Devices* submenu
  * **Send SMS** - Open a new SMS window
  * **Locate Device** - Locate the device by causing it to ring
  * **Browse Files** - Open the device menu, mount the device and expand the directory list
  * **Share File/URL** - Open a File Chooser Dialog for sharing file or links with the device

### Shortcut Conflicts

* All keyboard shortcuts are unset by default
* Extension shortcuts will be rejected if already registered for another device function or by the Gnome Control Center
* A keyboard shortcut set in Gnome Control Center will override an extension shortcut **without warning**
* Extension shortcuts are bound to the *global* Gnome Shell area and will override *local* window shortcuts **without warning**