![Extension Preferences][settings-menu]

## Shell

### Extension Menu

The main GSConnect options are always found in the GNOME Shell User Menu. This is the menu on the far right of the panel where Session Controls, Wi-Fi, Location and other services are found.

![GSConnect User Menu][gsconnect-user-menu]

If no devices are connected, or Display Mode is set to *Panel* (see below), this menu will be labeled *Mobile Devices*. It will always contain the main extension controls: The *Do Not Disturb* switch, and the *Mobile Settings* option to launch the extension's preferences window.

### Display Mode

If set to *Panel*, each device will be given an indicator with an icon that represents the device type (smartphone, tablet or laptop). Controls for the device will be in popup menu available by clicking on the icon.

![Device Indicator Menu][device-indicator-menu]
     
If set to *User Menu*, the *Mobile Devices* section of the User Menu will be extended with a text-only version of the same menu for each device. 

![Device User Menu Entry][device-user-menu-menu]

## Files Integration
    
If supported, a list of devices that can receive files will be added to the Files (Nautilus) context menu. Clicking on a device will send the currently selected files to that device.

![Files Integration][files-integration]

## Web Browser Integration

The WebExtension allows you to either open links directly in your device's browser or share with a contact by SMS.

[<img alt="Available in the Chrome Web Store" src="https://developer.chrome.com/webstore/images/ChromeWebStore_BadgeWBorder_v2_206x58.png" align="middle" hspace="12"/>][chrome] [<img src="https://addons.cdn.mozilla.net/static/img/addons-buttons/AMO-button_1.png" alt="Get the Add-On" align="middle">][firefox]

**Preview**

![Web Browser Integration][webextension-screenshot]

[settings-menu]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/gsconnect/settings-menu.png
[gsconnect-user-menu]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/gsconnect-user-menu.png
[device-indicator-menu]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-indicator-menu.png
[device-user-menu-menu]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-user-menu-menu.png

[files-integration]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/nautilus-integration.png

[chrome]: https://chrome.google.com/webstore/detail/gsconnect/jfnifeihccihocjbfcfhicmmgpjicaec
[firefox]: https://addons.mozilla.org/en-US/firefox/addon/gsconnect/
[webextension-screenshot]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/webextension-screenshot.png
