This page contains an extensive list of features available in GSConnect.

Note that the content is not guaranteed to be up to date and not all features
are available for all setups.

### Contents

* **[Plugins](#Plugins)**
  * [Battery](#battery)
  * [Clipboard](#clipboard)
  * [Contacts](#contacts)
  * [Find My Phone](#findy-my-phone)
  * [Mousepad](#mousepad)
  * [MPRIS](#mpris)
  * [Notification](#notification)
  * [Photo](#photo)
  * [Ping](#ping)
  * [Presenter](#presenter)
  * [Run Commands](#run-commands)
  * [SFTP](#sftp)
  * [Share](#share)
  * [SMS](#sms)
    * [SMS Input](#sms-input)
  * [Telephony](#telephony)
* **[Desktop Integration](#desktop-integration)**
  * [Desktop Contacts](#desktop-contacts)
  * [Keyboard Shortcuts](#keyboard-shortcuts)
  * [URI Handlers](#uri-handlers)
* **[Extensions](#extensions)**
  * [Files Extension (Nautilus/Nemo)](#files-extension)
  * [WebExtension (Chrome & Firefox)](#webextension-chrome---firefox)


## Plugins

All supported plugins are enabled by default and can be disabled in the
**Advanced** page, even if unpaired. This allows you to restrict a device's
permissions before giving it access.

![Device Settings - Plugins][settings-device-advanced-plugins]

### Battery

The *Battery* plugin allows devices to report their battery level, charging
state and warn about low battery states.

![Device Settings - Battery][settings-device-battery]

A device can be configured to show a notification when the battery level is low
or charging has completed. If the *Find My Phone* plugin is enabled, the
notifications will have a button allowing you to ring the device.

If the remote device supports it, you may report the local battery statistics as
well.

### Clipboard

The *Clipboard* plugin allows devices to sync clipboard content (currently text
only).

![Device Settings - Clipboard][settings-device-clipboard]

You can choose the direction of automatic sync and assign keyboard shortcuts to
"push" and "pull" the current clipboard content.

### Contacts

The *Contacts* plugin allows devices to share the local address book in the
[VCard 2.1 format](https://tools.ietf.org/html/rfc6350).

Contacts are used by the [SMS](#sms) plugin when using the messaging app. Phone
numbers are used exactly as reported by the device, which may not be in a locale
appropriate format (See [#342](../issues/342) and [#380](../issues/380)).

![Messaging - Contacts List][messaging-contacts]

If a device has the [Contacts](#contacts) plugin enabled it will take precedence
over [Desktop Contacts](#desktop-contacts). Therefore this plugin should be
disabled if you wish to use contacts from GNOME Online Accounts or Evolution.

### Find My Phone

The *Find My Phone* plugin allows you to make a device ring to help quickly
locate it.

This can be used to make a remote device ring, as well as allowing a remote
device to do the same.

### Mousepad

The *Mousepad* plugin allows sharing control of the mouse and keyboard between
devices.

![Device Settings - Mouse & Keyboard][settings-device-mousepad]

If *Mouse & Keyboard* is enabled in the *Sharing* page, remote devices will be
allowed to send keypresses and control the mouse pointer.

![Keyboard Input Dialog][mousepad-keyboard-input-dialog]

Allows a remote device to control the desktop mouse and keyboard. This plugin is
also used by the Presentation Remote.

This plugin is only available in X11 sessions and Wayland sessions with
[Pipewire][pipewire] support. As of Ubuntu 20.04 this plugin is not supported
in Wayland.

### MPRIS

The *MPRIS* plugin allows sharing control of media players between devices.

![Device Settings - MPRIS][settings-device-mpris]

If *Media Players* is enabled in the *Sharing* page, MPRISv2 media players on
your desktop will be available for remote devices to control. If the remote
device is an Android device, they may be controlled from a media notification or
the KDE Connect media player remote.

Media players reported by a remote device will be exported as local MPRISv2
players if the *MPRIS* plugin is enabled, and will be available as GNOME Shell
media player notifications. Other applications may also use the MPRISv2
interface to control remote media players.

### Notification

The *Notification* plugin allows syncing notifications between devices.

![Notifications Settings][settings-device-notifications]

There are options to control what applications will have their notifications
forwarded, but note that notification settings in GNOME Settings will take
precedence.

Additionally, you can configure GSConnect to only forward notificatons when you
are not using your desktop by disabling the *Share When Active* option.

#### Repliable Notifications

> [!WARNING]
> GSConnect's ability to create notifications with built-in
> Reply fields was removed from GNOME Shell with the release
> of GNOME 45. This feature is no longer available starting
> from that version.

Supporting devices may send notifications that allow replying, such as Telegram
and most SMS apps. These notifications will have a <kbd>Reply</kbd> button:

![Notification - Repliable][notification-repliable]

Clicking on the <kbd>Reply</kbd> button will allow you to type a response
directly in the notification:

![Notification - Quick Reply][notification-repliable-quickreply]

Clicking on the body of the notification will open a simple dialog you can use
to type a response:

![Notification - Dialog][notification-repliable-dialog]

Since kdeconnect-android-1.10.1 some users have reported repliable notifications
are currently not working (See [#410](../issues/410)).

### Photo

The *Photo* plugin allows you to send a request to open the default camera
application on the remote device. If a photo is taken and accepted it will be
transferred to the local device.

Received photos are saved in `$XDG_PICTURES_DIR`, which by default is
`~/Pictures` for English-speaking users.

### Ping

The *Ping* plugin allows device to send and receive non-descript notifications,
with an optional message. Currently there is no user interface for sending pings.

### Presentation

The *Presentation* plugin allows you to use the specialized presentation remote
in KDE Connect Android to control presentations and slides.

By using the rotation sensors in your phone, you can move the mouse pointer
around the screen like a "laser pointer".

See the [*Mousepad*](#mousepad) plugin for details about what distributions
support this feature.

### Run Commands

Allows you define local commands that can be executed by remote devices and
execute remote commands defined by remote devices. The commands are run with
`/bin/sh -c`. See also [CLI Scripting](CLI-Scripting).

![Commands Settings][settings-device-commands]

If a device becomes unpaired, it is assumed the device is not longer trusted
and all commands launched by it will be stopped.

### SFTP

The *SFTP* plugin allows you to browser files on a remote device. Supporting
devices (currently only KDE Connect Android) must be configured to export a
directory for this feature to work.

GSConnect will attempt to mount remote file systems automatically if the
*SFTP* plugin is enabled and the remote device supports it. It can be mounted by
using the menu action otherwise.

![Device - User Menu][shell-user-menu-device]

There are a number of known issues with SFTP/SSHFS on Android. Please see the
[bugs posted on the KDE Connect bug tracker][kdec-sftp-issues] before opening an
issue.

### Share

The *Share* plugin allows devices to send and receive files, links and text.

![Device Settings - Share][settings-device-share]

You may configure each device to refuse uploaded files or save received files in
a specific directory.

![Share Dialog][share-chooser-dialog]

If you have support for the [Files Extension](#files-extension) (Nautilus or
Nemo), you may also send files (but not directories) from the file browser
context menu.

### SMS

If the [SMS](#sms) plugin is enabled you will be able to send and receive SMS messages from supporting devices using the Messaging window.

![Messaging - Conversation][messaging-conversation]

The Messaging window may use contacts from either the [Contacts](#contacts) plugin or [Desktop Contacts](#desktop-contacts) for avatars, names and phone numbers:

![Messaging - Contacts List][messaging-contacts]

#### SMS Input

When composing SMS messages, the input field supports the following text entry features:
* Type <kbd>Enter</kbd> to send your message, or click the send icon in the input field.
* Insert newline characters by typing <kbd>Shift</kbd>+<kbd>Enter</kbd> (displays as **⮠**)
* Insert Emoji (👍️💯️🍇️☃️🐶️) characters using any of the following...
  1. Right-click on the input field and select "Insert Emoji"
  1. Type the Emoji name between `:` characters: <code>:<var>name</var>:</code>
     (e.g. `:dog:` becomes 🐶️)
  1. Type `:` followed by a few letters of the name, to see a list of possible matches.

#### SMS Legacy

For users with [devices that still don't support SMS history](../issues/320), there is an experimental legacy-mode available:

![Messaging - Contacts (Legacy)][messaging-legacy-contacts] ![Messaging - Conversation (Legacy)][messaging-legacy-conversation]

The legacy interface can be enabled in a paired device's Advanced settings, in the Experimental section at the end of the list:

![Settings - SMS Legacy][settings-device-advanced-experimental]

### Telephony

The *Telephony* plugin allows a remote phone to notify you of events like
incoming and missed calls. Notifications for incoming calls will allow you to
mute the ringer.

![Telephony Settings][settings-device-telephony]

You can choose to automatically adjust the system volume and pause playing media
when the phone is ringing or answered.


## Desktop Integration

### Desktop Contacts

> ***NOTE:** Prior to v31 GSConnect used libfolks as contact provider*

GSConnect can use Evolution Data Server (GNOME Online Account, local address book, etc) as a source for contacts if the required libraries are installed. To use desktop contacts instead of the remote device, you must disable the *Contacts* plugin in the *Advanced* device settings.

For most distributions the required libraries will be installed with the `evolution-data-server` package. Please see the [required dependencies table](Installation#desktop-contacts) for your distribution.

### Keyboard Shortcuts

GSConnect allows you to assign keyboard shortcuts for some device actions.

![Device Settings - Keyboard Shortcuts][settings-device-keyboard-shortcuts]

Note that:

* Extension shortcuts will be rejected if already registered for another device
  function or by the GNOME Settings
* A keyboard shortcut set in GNOME Settings will override an extension shortcut
  **without warning**
* Extension shortcuts are bound to the *global* GNOME Shell area and will
  override *local* window shortcuts **without warning**

### URI Handlers

GSConnect can serve as a handler to open several types of URIs. The behaviour is dependent on both the URI type and the target device.

* `file:` URIs

  `file://` URIs for local files are accepted as an indication the file is to be shared and present a dialog for choosing a target device.
* `sms:` URIs

   `sms:` URIs are accepted in the form `sms:555-555-5555`, optionally with a message body in the form `sms:555-555-5555?body=A message`.
* `tel:` URIs

  `tel:` URIs are accepted in the form `tel:555-555-5555` as an indication that a call will be placed on the device. KDE Connect Android will open the default dialer and fill the phone number entry, but will not dial.

## Extensions

### Files Extension
    
If supported, a list of devices that can receive files will be added to the context menu in Files (Nautilus) or Nemo. Clicking on a device will send the currently selected files to that device.

![Files Integration][files-integration]

In order for the extension to work, you must have [the Python extension for your file manager](https://github.com/GSConnect/gnome-shell-extension-gsconnect/wiki/Installation#files-integration-nautilus--nemo) (`nautilus-python` or `nemo-python`)<sup>1</sup> installed.

> [!NOTE]
> 1. In some distros the file manager's python extension may have other names, such as `python3-nautilus` or `python-nemo`.


### WebExtension (Chrome & Firefox)

The WebExtension allows you to either open links directly in your device's browser or share with a contact by SMS.

[<img alt="Available in the Chrome Web Store" src="https://github.com/GSConnect/gnome-shell-extension-gsconnect/wiki/images/other/chrome-extension.png" align="middle" hspace="12"/>][chrome] [<img src="https://github.com/GSConnect/gnome-shell-extension-gsconnect/wiki/images/other/firefox-addon.png" alt="Get the Add-On" align="middle">][firefox]

---

![Web Browser Integration][webextension-screenshot]

[settings-device-sharing]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-sharing.png
[settings-device-battery]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-battery.png
[settings-device-clipboard]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-clipboard.png
[settings-device-commands]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-commands.png
[settings-device-keyboard-shortcuts]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-keyboard-shortcuts.png
[settings-device-mousepad]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-mousepad.png
[settings-device-mpris]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-mpris.png
[settings-device-notifications]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-notifications.png
[settings-device-share]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-share.png
[settings-device-telephony]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-telephony.png
[settings-device-keyboard-shortcuts]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-keyboard-shortcuts.png
[settings-device-advanced]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-advanced.png
[settings-device-advanced-plugins]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-advanced-plugins.png

[shell-user-menu-device]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/shell-user-menu-device.png

[messaging-contacts]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/messaging-contacts.png
[messaging-conversation]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/messaging-conversation.png
[messaging-legacy-contacts]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/messaging-legacy-contacts.png
[messaging-legacy-conversation]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/messaging-legacy-conversation.png
[settings-device-advanced-experimental]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-device-advanced-experimental.png

[mousepad-keyboard-input-dialog]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/mousepad-keyboard-input-dialog.png

[notification-repliable]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/notification-repliable.png
[notification-repliable-dialog]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/notification-repliable-dialog.png
[notification-repliable-quickreply]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/notification-repliable-quickreply.png

[share-chooser-dialog]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/share-chooser-dialog.png

[files-integration]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/extensions/nautilus-screenshot.png

[chrome]: https://chrome.google.com/webstore/detail/gsconnect/jfnifeihccihocjbfcfhicmmgpjicaec
[firefox]: https://addons.mozilla.org/en-US/firefox/addon/gsconnect/
[webextension-screenshot]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/extensions/webextension-screenshot.png

[pipewire]: https://pipewire.org/
[kdec-sftp-issues]: https://bugs.kde.org/buglist.cgi?quicksearch=kdeconnect%20sftp
