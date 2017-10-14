***THIS PAGE IS NOT COMPLETE***

Keyboard shortcuts can be assigned to extension capabilities (such as *Discover Devices*) as well as device capabilities (such as *Send SMS*) on a device-by-device basis.

In an attempt to avoid shortcut conflicts:

* All keyboard shortcuts are unset by default
* A keyboard shortcut will be rejected if it already registered for another extension or device function
* A keyboard shortcut will be rejected if it already registered by a native Gnome application

***However***

* A keyboard shortcut set in Gnome Control Center *will* override an extension shortcut **without warning**
* A keyboard shortcut set in the extension *will* override a shortcut in non-native applications **without warning** (eg. Google Chrome) 

### Extension Shortcuts
* **Open extension menu** - Open the *Mobile Devices* submenu in the Shell User Menu
* **Discover Devices** - Same as in the *Mobile Devices* menu
* **Mobile Settings** - Same as in the *Mobile Devices* menu

### Device Shortcuts
  * **Open Menu** - Open the indicator menu if [Device Indicators](Settings#device-indicators) is enabled, otherwise open the *Mobile Devices* submenu
  * **Send SMS** - Open a new SMS window
  * **Locate Device** - Locate the device by causing it to ring
  * **Browse Files** - Open the device menu, mount the device and expand the directory list
  * **Share File/URL** - Open a File Chooser Dialog for sharing file or links with the device