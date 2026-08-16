* [Connecting an Android Device](#connecting-an-android-device)
* [Generate Support Log](#generate-support-log)
* [Firewall Configuration](#firewall-configuration)
  * [ufw](#ufw)
  * [nftables](#nftables)
  * [iptables](#iptables)
  * [firewalld](#firewalld)
* [Files and Settings](#file-and-settings)
  * [Where are the files and settings?](#where-are-the-files-and-settings)
  * [How can I reset the settings?](#how-can-i-reset-the-settings)
* [Common Problems](#common-problems)
  * [SMS Messages Don't Sync](#sms-messages-dont-sync)
  * [Mount Doesn't Work](#mount-doesnt-work)
  * [Remote Input Doesn't Work](#remote-input-doesnt-work)
  * [Remote Keyboard Not Active](#remote-keyboard-not-active)
  * [Contacts Don't Sync](#contacts-dont-sync)
  * [Update Error](#update-error)
  * [Waiting for Service](#waiting-for-service)
* [Uncommon Problems](#uncommon-problems)
  * [Interference with Other Equipment](#interference-with-other-equipment)
  * [Firewall Blocking Port](#firewall-blocking-port)
  * [Error Loading Extension](#error-loading-extension)
* [Detected Problems](#detected-problems)
  * [Network Error](#LanError)
  * [PulseAudio Error](#GvcError)
  * [OpenSSL Not Found](#OpenSSLError)


## Connecting an Android device

If you have not already installed GSConnect and the KDE Connect Android app,
please see the [Installation](Installation#standard) page instead.

1. **Open the Android App and GSConnect Preferences**

   ![GSConnect & KDE Connect Android][gsconnect-android]

2. **Click <kbd>Refresh</kbd> in GSConnect preferences or the Android app**

   ![Service Preferences][settings-refresh]

3. **Connect to GSConnect by IP**

   <img src="images/kdeconnect-android/add-devices-by-ip.png" width="640">

4. **Connect to Android by IP**

   ![Connect to...][settings-connect-to]
   
5. **Check your Firewall, Route and VPN Settings**

   The KDE Connect protocol requires ports **1716-1764** for **TCP and UDP** to
   be open. Auto-discovery requires **UDP broadcasts**.
   
   The [KDE Connect wiki][kdeconnect-wiki] has further information about using
   [OpenVPN][kdeconnect-vpn] and [configuring firewalls][kdeconnect-firewall].
   
6. **Open a [New Issue][new-issue]**

   If you are still having trouble connecting, please feel free to open a
   [New Issue][new-issue].


## Generate Support Log

When a problem requires detailed information to debug, you may use the built-in function for generating a support log. The log will contain information about your desktop, GSConnect and detailed debugging messages.

![Generate Support Log][settings-log]

1. **Select *Generate Support Log* in the menu**

   A dialog will open and debug information will start being logged. Do not close the dialog yet.
2. **Take any steps necessary to reproduce the problem**

   This is the most important step. You **must** use the functionality which is not working. For example, if you are having trouble connecting devices you must activate the *Refresh* action for both devices or errors will not be logged.

   Any errors or debug messages will be recorded during this period. **You must leave the dialog open as long as necessary to reproduce the problem**.
3. **Select *Review Log* in the dialog**

   The default text editor will now open, allowing you to review the log. You should remove or censor any information you consider private before submitting this log.

## File and Settings

> ***WARNING:** Clearing the settings in GSConnect or the KDE Connect Android App will rarely solve problems. It is far more likely that you will **cause** problems by doing so.*

### Where are the files and settings?

Cached data is stored in the user cache directory under `gsconnect`; usually `~/.cache/gsconnect/`.

    ~/.cache/gsconnect/contacts.json
    ~/.cache/gsconnect/7b2c8d552e9043232d1466e28af55367

Cached data specific to a device is stored in a sub-directory. Plugin data is also stored in memory when in use, so you must disable a plugin before deleting its cache.

    ~/.cache/gsconnect/<device-id>/<plugin-name>.json
    ~/.cache/gsconnect/<device-id>/8ae5f579bd08e1167274e88aa79b37ea

Most settings are stored using GSettings and you can access it with [dconf-editor][dconf-editor] at the path:

    /org/gnome/shell/extensions/gsconnect/

The service certificate and private key are stored at the path

    ~/.config/gsconnect

### How can I reset the settings?

To completely remove a device and all its settings, open the [device preferences](Devices) for that device and select **Unpair** from the menu. The device's stored data will be deleted, either immediately or (in the case of a connected device) when the connection is closed.

To completely remove GSConnect, all files and settings run following commands *in order* from the command-line:

    gnome-extensions uninstall gsconnect@andyholmes.github.io
    rm -rf ~/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io
    rm -rf ~/.cache/gsconnect
    rm -rf ~/.config/gsconnect
    dconf reset -f /org/gnome/shell/extensions/gsconnect/


## Firewall Configuration
### ufw

This firewall is commonly used on Ubuntu based distributions, including Pop!_OS and Linux Mint).

You can enable and use `ufw`(Uncomplicated Firewall):
```
sudo ufw enable
sudo ufw allow 1716:1764/tcp
sudo ufw allow 1716:1764/udp
```
reboot if `ufw` wasnt enabled previously.

### nftables

If you are using `nftables`, the modern replacement for `iptables`, some configuration is needed to allow communication over the ports used by KDE Connect.

Edit `/etc/nftables.conf` and add the following rules to the **beginning** of the `input` chain:
```
tcp dport 1714-1764 accept comment "allow KDE Connect"
udp dport 1714-1764 accept comment "allow KDE Connect"
```

If you are filtering outgoing packets (not applicable to most users), add the following rules to the end of the `output` chain:
```
tcp sport 1714-1764 accept comment "allow KDE Connect"
udp sport 1714-1764 accept comment "allow KDE Connect"
```
Then restart to apply the changes.

For more information, see [the nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) or [the Arch wiki on nftables.](https://wiki.archlinux.org/title/Nftables#Configuration)

### iptables

Some users have reported that even when port 1714 to 1764 are open on firewall, `iptables` still need to be configured to allow connection. If that is the case, execute following commands in terminal  
```
sudo iptables -I INPUT -i <your-interface> -p udp --dport 1714:1764 -m state --state NEW,ESTABLISHED -j ACCEPT
sudo iptables -I INPUT -i <your-interface> -p tcp --dport 1714:1764 -m state --state NEW,ESTABLISHED -j ACCEPT
sudo iptables -A OUTPUT -o <your-interface> -p tcp --sport 1714:1764 -m state --state NEW,ESTABLISHED -j ACCEPT
sudo iptables -A OUTPUT -o <your-interface> -p udp --sport 1714:1764 -m state --state NEW,ESTABLISHED -j ACCEPT
```
Where `<your-interface>` is your interface name without brackets, It is first name on `nmcli` or can be found using `ifconfig -a` or with `inet addr` or your network settings in GUI. Note: `iptables` is not persistent by itself, use `iptables-save` and `iptables-restore` (or iptables-persistent on debian/ubuntu based os) to save your rules between reboots.
 
Further information [regarding similar issues](https://community.kde.org/KDEConnect#I_have_two_devices_running_KDE_Connect_on_the_same_network.2C_but_they_can.27t_see_each_other) can be found on [KDEConnect community wiki](https://community.kde.org/KDEConnect#iptables)

### Firewalld

This firewall is commonly used in Fedora and other Red Hat distributions.

#### GUI:
Open Firewall Configuration `(firewall-config)`. In **Zones ➔ Services**, check the **kde-connect** service. Turn in on if it's not.

Make sure you choose the **"Permanent"** Configuration: option in the drop-down menu at the top, otherwise rebooting will discard your settings changes. 

#### CLI:
```
sudo firewall-cmd --permanent --zone=public --add-service=kdeconnect 
sudo firewall-cmd --reload
```
In the above command `--zone=public`, replace `public` with your current zone.

### Troubleshooting the firewall

If you are experiencing errors and it is unclear whether the firewall is at fault, install `adb` on your computer. Then, enable USB debugging on your Android phone. With the phone connected to the computer via USB, run:
```
adb logcat --pid=$(adb shell pidof -s org.kde.kdeconnect_tp)
```
This will print error messages from the KDE Connect app itself. If you see `java.net.NoRouteToHostException`, then there is most likely an issue with the firewall.

## Common Problems
### Contacts Don't Sync

Some phone models or apps seem to have trouble exporting contacts. Please see [Issue #277](../issues/277) for more information.

There are two ways to sync your contacts, but neither are required. If you would like to sync your contacts from Gnome Online Accounts or Evolution, please see [Desktop Contacts](Installation#desktop-contacts) in the *Optional Dependencies* section. You should disable the [*Contacts*](Device#contacts) plugin for any devices that you want to fallback to desktop contacts.

If either of these methods fail, GSConnect will try to gather contact information from incoming phone calls and messages.

### SMS Messages Don't Sync

Some phone models (especially Samsung) and SMS apps (especially Signal) either don't use the standard Android database, encrypt messages or use proprietary methods for storage and access. Please see [Issue #320](../issues/320) and KDE Connect [Bug #401677](https://bugs.kde.org/show_bug.cgi?id=401677) for more information.

**Phones Reported**

* Samsung Galaxy S6, S7, S8
* Motorola G6
* Nokia 7 Plus
* Huawei P10 Lite

**Apps Reported**

* Samsung Messages
* Signal

### Mount Doesn't Work

   If you can't get a "Permission denied" error when opening the mounted device, try appending `/storage/emulated/0` to the path (e. g. `sftp://192.168.178.29:1739/` ==> `sftp://192.168.178.29:1739/storage/emulated/0`). This is caused by a long-standing issue (https://github.com/GSConnect/gnome-shell-extension-gsconnect/issues/1610)

If this doesn't fix it, try following steps:

1. **First see [Generate Support Log](#generate-support-log)**

   If there are errors in the log *related to mounting* you should open a **[New Issue][new-issue]**

2. **Force Quit the Android App**

   Sometimes the SFTP server in the Android App gets stuck after a number of connections. Force quitting the App from the App Info screen and re-opening it has been known to fix this. Rebooting the Android device will have the same effect.

3. **Debug the Android App**

   If there are no mounting errors in the log, you have configured a storage location in the app and restarted the Android App there may be a bug in the App. Assuming you have `adb` setup you can run the following command in a terminal:

   ```
   adb logcat --pid=$(adb shell pidof -s org.kde.kdeconnect_tp)
   ```

   If there is an error in the Android logcat, you should open a bug at [bugs.kde.org](https://bugs.kde.org/buglist.cgi?component=android-application&product=kdeconnect) in the `android-application` component.

### Remote Input Doesn't Work

As of v28, *Remote Input* is only supported on X11 and Wayland with Mutter's RemoteDesktop interface.

The following distributions **DO NOT** support *Remote Input* on Wayland:

  * Debian (with GNOME 3.36)
  * Ubuntu (all versions)

This is not a bug in GSConnect.

### Remote Keyboard Not Active

> ***NOTE:*** Due to an ambiguity in the protocol, the remote device will still report the keyboard as inactive when the *"Handle remote keys only when editing"* preference is disabled. This message can be ignored in that case (See [#892](https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/892)).

In order to send keyboard events to a remote device it must report that the keyboard is active. If the remote device is an Android device you must follow these steps:

* Enable the **Receive remote keypresses** plugin in the Android app
* Enable the **KDE Connect Remote Keyboard** virtual keyboard in Android settings
* Change the current keyboard to **KDE Connect Remote Keyboard**
* Select a text entry or disable the option **Handle remote keys only when editing** in the plugin's settings

### Update Error

![Extensions Website Update Error][ego-update-error]

Whenever you update an extension from the [Extensions Website][ego], you
**must** restart GNOME Shell. Even if you uninstall an extension then reinstall
it, you **must** restart GNOME Shell between those steps.

This is a known issue with the website, with a [pending fix][update-error]. To
avoid this error allow the [Extensions App][extensions-app] to update your
extensions, which will notify you when you need to restart GNOME Shell.

### Waiting for Service

If the [Preferences](Preferences) window displays the message *Waiting for service...*, there are a few possible causes:

1. The GSConnect service is turned off

   * Open the *User Menu* in the top-right of the screen
   * Open the *Mobile Settings* submenu
   * Select the *Turn On* item

2. User Extensions are disabled in GNOME Shell

   Occasionally when an extension encounters a fatal error or causes GNOME Shell to crash, **all** User Extensions will be automatically disabled. You can re-enable them in GNOME Tweaks or with the command:
   ```
   $ dconf write /org/gnome/shell/disable-user-extensions false
   ```

3. The DBus service is not launching

   * Try running the following command in a terminal:
     ```
     $ gapplication launch org.gnome.Shell.Extensions.GSConnect
     ```
   * If that command returns an error message similar to the following:
     > error sending Activate message to application: GDBus.Error:org.freedesktop.DBus.Error.ServiceUnknown:
     > The name is not activatable
   * Restart the session DBus:
     ```
     $ systemctl --user reload dbus-broker.service
     ```

If all else fails, try restarting Gnome Shell (e.g. logout then login)

## Uncommon Problems
### Interference with Other Equipment

Some users have reported that KDE Connect broadcasts (UDP Port 1716) can interfere with some equipment. The cause is unknown, but seems to only affect very few network connected devices such as PLCs and Wi-Fi repeaters.

* [#392 Odd interference issue with other equipment](../issues/392)
* [#389 Devices invisible. Cannot connect anymore, suddenly. (comment)](https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/389#issuecomment-447631588)
* [KDE Connect Bug #399694](https://bugs.kde.org/show_bug.cgi?id=399694)

### Error Loading Extension

If [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks) reports "Error loading extension", or executing the command `gnome-extensions info gsconnect@andyholmes.github.io` returns a state of `ERROR`, the GSConnect and GNOME Shell versions installed may not be compatible.

You should check if the version of GSConnect you have installed is compatible with your GNOME Shell.

If GSConnect was installed through a package manager such as `apt`, it's worth noting those distributions are not maintained by the maintainers of this project and may not be up-to-date. In these cases, consider switching to the recommended method of installation.

### Updating Menu Actions on the Fly

Some changes (e.g., menu actions) require restarting the GSConnect service to apply.
You can do so with the following command in the terminal:

```bash
touch ~/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io/service/daemon.js
```

This action forces a reload of the daemon and can help apply the changes.

## Detected Problems

> **These problems are automatically detected by GSConnect. Do not edit this section.**

<h3 id="LanError">Network Error</h3>

GSConnect requires ports **1716-1764** for **TCP and UDP**. This error means another program is using those ports, usually KDE Connect (`kdeconnectd`).

1. **Check if KDE Connect is running**

    If you have recently uninstalled KDE Connect the server may still be running.

    ```sh
    $ pidof kdeconnectd
    18839
    $ lsof -i UDP:1716
    COMMAND     PID   USER   FD   TYPE  DEVICE SIZE/OFF NODE NAME
    kdeconnec 18839 andrew   19u  IPv6 2394913      0t0  UDP *:1716
    ```

2. **Stop KDE Connect (`kdeconnectd`) if it is running**

   You should also uninstall KDE Connect, since it will start each time you log into your session. 

    ```sh
    $ killall -9 kdeconnectd
    ```

<h3 id="GvcError">PulseAudio Error</h3>

GSConnect uses the PulseAudio bindings shipped with Gnome Shell for volume control features. This error means that GSConnect failed to find the required typelib (`Gvc-1.0.typelib`).

If you installed GSConnect from https://extensions.gnome.org or Zip file, please open a [New Issue][new-issue] including your distribution and output of `locate Gvc-1.0.typelib`.

If you installed GSConnect from a distribution package, please file a bug with the package maintainer and reference the [Packaging](Packaging) page.

<h3 id="openssl-error">OpenSSL not found</h3>

GSConnect uses the `openssl` command-line tool to generate TLS certificates and RSA keys. This error means GSConnect could not find OpenSSL, which usually happens for Fedora Silverblue users.

Fedora Silverblue users have reported this can be installed with the following commands:

```sh
$ rpm-ostree install openssl
$ systemctl reboot
```


[add-devices-by-ip]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/kdeconnect-android/add-devices-by-ip.png
[settings-connect-to]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-connect-to.png
[settings-refresh]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-refresh.png
[settings]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings.png
[gsconnect-android]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/gsconnect-android.png
[settings-log]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/settings-generate-support-log.png

[kdeconnect-wiki]: https://userbase.kde.org/KDEConnect
[kdeconnect-vpn]: https://userbase.kde.org/KDEConnect#Running_KDE_Connect_over_OpenVPN
[kdeconnect-firewall]: https://userbase.kde.org/KDEConnect#Troubleshooting

[wayland-atspi]: https://wiki.gnome.org/Accessibility/Wayland

[new-issue]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/new/choose
[dconf-editor]: https://wiki.gnome.org/Projects/dconf#GUI_editor
[kdeconnect]: https://community.kde.org/KDEConnect
[google-play]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[f-droid]: https://f-droid.org/packages/org.kde.kdeconnect_tp/

[ego]: https://extensions.gnome.org/
[ego-update-error]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/wiki/images/gsconnect/ego-update-error.png
[extensions-app]: https://flathub.org/apps/details/org.gnome.Extensions
[update-error]: https://gitlab.gnome.org/Infrastructure/extensions-web/-/issues/109

