***THIS PAGE IS INCOMPLETE***

**Welcome to the Extension Wiki!**

This extension is a [KDE Connect][kde-connect] protocol implementation written
in (almost) pure [GJS][gjs] that integrates with Gnome Shell and Nautilus.

To connect an Android device, you must first install the KDE Connect Android
app, either from the [Google Play Store][google-play] or [F-Droid][f-droid].

### Installation

This extension has not yet been reviewed on the official extensions website, but is considered generally stable. There is still much work to be done, however, it is quite possible to use this as replacement for KDE Connect.

Stable releases are available on the [releases page][releases] and instructions for building from Git can be found in the [Wiki](Installation). Please read the [FAQ](Frequently-Asked-Questions) before opening an issue.

### Index of Features

* Extension Features
  * Device Menu
    * [Send SMS](SMS)
    * [Locate Device](Locate-Device-Plugin)
    * [Browse Files](Browse-Files-Plugin)
    * [Share File/URL](Share-Plugin)
  * Appearance Options
    * Show Indicators
    * Show Offline
    * Show Unpaired
  * Files Options
    * [Nautilus Integration](Nautilus-Integration)
  * [Keyboard Shortcuts](Keyboard-Shortcuts#extension-shortcuts)
* Desktop Integration
  * [Nautilus Integration](Nautilus-Integration)
* Device Features
  * Plugins
    * Battery: Monitor battery level and charging state
    * Clipboard: Sync the clipboard between devices
    * Locate Device: Find a device by making it ring
    * Remote Input: Control the mouse and keyboard remotely
    * Media Player Control: Control MPRIS2 media players on your desktop
    * Notifications: Sync notifications between devices
    * Ping: Send and receive pings
    * Run Commands: Execute local commands remotely
    * Browse Files: Mount and browse device filesystems
      * [Auto-Mount](Preferences#device-auto-mount) (***Preference***)
    * Share: Send and receive files and URLs
    * Telephony: Send and receive SMS and be notified of phone calls
      * Send SMS messages
        * [Two-Way Conversations](SMS#two-way-conversations) (***Simulated***)
        * [Contacts Auto-complete](SMS#contacts-auto-complete) (***Optional***)
  * [Keyboard Shortcuts](Keyboard-Shortcuts#device-shortcuts)

[kde-connect]: https://community.kde.org/KDEConnect
[google-play]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[f-droid]: https://f-droid.org/packages/org.kde.kdeconnect_tp/
[releases]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/releases