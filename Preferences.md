![Extension Preferences][settings-menu]

## Shell

### Extension Menu

The main GSConnect options are always found in the GNOME Shell User Menu. This is the menu on the far right of the panel where Session Controls, Wi-Fi, Location and other services are found.

If no devices are connected, or Display Mode is set to *Panel* (see below), this menu will be labeled *Mobile Devices*. It will always contain the main extension controls: The *Do Not Disturb* switch, and the *Mobile Settings* option to launch the extension's preferences window.

### Display Mode

If set to *Panel*, each device will be given an indicator with an icon that represents the device type (smartphone, tablet or laptop). Controls for the device will be in popup menu available by clicking on the icon.

![Device Indicator Menu][shell-panel-device]
     
If set to *User Menu*, the *Mobile Devices* section of the User Menu will be extended with a text-only version of the same menu for each device. 

![Device User Menu Entry][shell-user-menu-device]

### Do Not Disturb

The *Do Not Disturb* feature of GSConnect is a *local feature* only. It **will not** affect the status of the remote device, as this is not supported by the KDE Connect protocol.

[settings-menu]: images/gsconnect/settings-menu.png
[shell-panel-device]: images/gsconnect/shell-panel-device.png
[shell-user-menu-device]: images/gsconnect/shell-user-menu-device.png