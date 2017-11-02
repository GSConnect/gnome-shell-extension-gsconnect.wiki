![Extension Preferences][preferences-preferences-page]

## Appearance
### Show Indicators
**Display devices as Indicators instead of in the User Menu**

If enabled, each device will be given an indicator with an icon that represents the device type (smartphone, tablet or laptop) with an indication of its current state (this may be a colour or an emblem, depending on the icon theme). Controls for the device will be in popup menu available by clicking on the icon.

![Device Indicator Menu][device-indicator-menu]
     
If disabled, the same menu found in the indicator popup will instead appear in the *Mobile Devices* submenu found in the Gnome Shell User Menu. This is the menu on the far right of the panel where Session Controls, Wi-Fi, Location and other services are found.

![Device User Menu Entry][device-user-menu-menu]
    
### Show Offline
**Display devices even if offline**

If disabled, devices will be hidden in Gnome Shell when they are disconnected, but will still be visible and available for configuration in the [Devices Page](Devices) of the extension preferences.
    
### Show Unpaired
**Display devices even if unpaired**

If disabled, devices will be hidden in Gnome Shell when they are unpaired, but will still be available for pairing in the [Devices Page](Devices) of the extension preferences as long as they are connected.

## Desktop
### Nautilus Integration
**Send files from the file browser context menu**
    
If enabled, a submenu will be added to the Nautilus context menu, listing the names of devices that are online, paired and have the "Share and receive" plugin enabled. Clicking on a device will send the currently selected files to that device. More information is available in the [Nautilus Integration](Nautilus-Integration) page.

![Nautilus Integration][nautilus-integration]

[preferences-preferences-page]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/preferences-preferences-page.png
[device-indicator-menu]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-indicator-menu.png
[device-user-menu-menu]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-user-menu-menu.png
[nautilus-integration]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/nautilus-integration.png
