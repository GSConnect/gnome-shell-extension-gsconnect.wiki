## Main Page
![Devices Page][preferences-devices-page]

### Public Name
**The name visible to other devices**

The public name is the name that will visible to other devices using the KDE Connect protocol.
    
## Device Page

Each connected or paired device will be given its own page for pairing, plugin configuration and keyboard shortcut assignment. The list of devices on the left displays devices that are paired or connected and can be refreshed using the button at the bottom.

When an unpaired device becomes disconnected, it will automatically be removed from the list and its page will become inaccessible.

![Device Page][preferences-devices-device]
    
### Status Area
There is a small status area where summary information and controls for pairing and reconnection (if paired and disconnected) are available. You can unpair or request pairing with a device by clicking the lock icon.

### Plugins
The plugins section will be populated with a list of plugins supported by the device, with controls for enabling, disabling and configuration (if applicable). A full list of plugins and their capabilities supported by GSConnect is available in the sidebar.

### Keyboard Shortcuts
The extension allows you to assign keyboard shortcuts to the device menu and functions for quick access.

* [**Open Menu**](Preferences#show-indicators) - Open the indicator menu if [Device Indicators](Settings#device-indicators) is enabled, otherwise open the *Mobile Devices* submenu
* [**Send SMS**](SMS) - Open a new SMS window
* [**Locate Device**](Locate-Device-Plugin) - Locate the device by causing it to ring
* [**Browse Files**](Browse-Files-Plugin) - Open the device menu, mount the device and expand the directory list
* [**Share File/URL**](Share-Plugin) - Open a File Chooser Dialog for sharing file or links with the device

#### Shortcut Conflicts

* All keyboard shortcuts are unset by default
* Extension shortcuts will be rejected if already registered for another device function or by the Gnome Control Center
* A keyboard shortcut set in Gnome Control Center will override an extension shortcut **without warning**
* Extension shortcuts are bound to the *global* Gnome Shell area and will override *local* window shortcuts **without warning**

[preferences-devices-page]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/preferences-devices-page.png
[preferences-devices-device]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/preferences-devices-device.png
