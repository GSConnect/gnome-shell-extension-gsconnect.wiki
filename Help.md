* [Connecting an Android Device](#connecting-an-android-device)
* [Other problems](#other-problems)
  * [Remote Input Doesn't Work](#remote-input-doesnt-work)
  * [Remote filesystems open in the wrong application](#file-and-directories-open-in-the-wrong-application)
* [File Locations](#file-locations)
  * [Where are the cached files stored?](#where-are-cached-files-stored)
  * [Where are the settings stored?](#where-are-settings-stored)
  * [How can I reset all settings?](#how-can-i-reset-all-settings)
* [Detected Problems](#detected-problems)
  * [Network Error](#LanError)
  * [Proxy Error](#ProxyError)
  * [PulseAudio Error](#GvcError)


## Connecting an Android device

1. **Install [KDE Connect][kdeconnect] Android from [Google Play][google-play] or [F-droid][f-droid]**

   [<img alt='Get it on Google Play' src='https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png' height='80'/>][google-play][<img src="https://f-droid.org/badge/get-it-on.png"
      alt="Get it on F-Droid"
      height="80">][f-droid]

2. **Open the Android App and GSConnect Preferences**

    ![GSConnect & KDE Connect Android][gsconnect-android]

3. **Click <kbd>Refresh</kbd> in GSConnect preferences or the Android app**

   ![Service Preferences][preferences-refresh]

4. **Connect to GSConnect by IP**

   <img src="https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/kdeconnect-android/add-devices-by-ip.png" width="640">

5. **Connect to Android by IP**

    ![Connect to...][preferences-connect-to]

6. **Check your Firewall, Proxy, Router and VPN**

   Open ports **1716-1764** for **TCP and UDP** and **allow broadcasts**.

7. **Open a [New Issue][new-issue]**

## Other Problems
### Remote Input Doesn't Work

Remote mouse and keyboard is only available for X11/Xorg sessions and will not function in Wayland (see [Wayland + Accessibility][wayland-atspi]). You must install [Caribou](Installation#caribou) to support Unicode characters and keyboard modifiers (<kbd>Alt</kbd>, <kbd>Shift</kbd>, etc).

It has been reported that [*Remote Input*](Device#mousepad) will not work if GNOME Shell is not started by GDM. A common example is starting GNOME Shell using `startx`. In this case, your logs may contain messages such as `Keystring synthesis failure, string=a`.

### Files and directories open in the wrong application

Sometimes the wrong application is registered as the default handler for the `inode/directory` mime-type. You can set the correct handler by running the following command in a terminal as a regular user:

    $ xdg-mime default org.gnome.Nautilus.desktop inode/directory

`org.gnome.Nautilus.desktop` can be replaced with another file manager or application if desired.

## File Locations

### Where are the cached files stored?

Cached files are stored in the user cache directory under `gsconnect`. For most users this directory will be `~/.cache/gsconnect/`. It may contain cached icons, desktop contacts or other cached data.

    ~/.cache/gsconnect/contacts.json
    ~/.cache/gsconnect/7b2c8d552e9043232d1466e28af55367

 Each device also has it's own sub-directory. It may also contain cached icons, contact avatars and other files such as `contacts.json` and `sms.json`. Contacts and SMS history are also stored in memory when in use, so you should disabled these plugins before deleting their cache files.

    ~/.cache/gsconnect/<device-id>/8ae5f579bd08e1167274e88aa79b37ea
    ~/.cache/gsconnect/<device-id>/contacts.json
    ~/.cache/gsconnect/<device-id>/sms.json

### Where are the settings stored?

> ***WARNING:** Do not remove these settings while the service is running.*

Most settings are stored in dconf using GSettings. You can access the settings using [dconf-editor][dconf-editor] at the path:

    /org/gnome/shell/extensions/gsconnect/

The service certificate and private key are stored at the path

    ~/.config/gsconnect

### How can I reset all settings?

To completely remove a device and all it's settings, use the button in the **Advanced** page of the [device preferences](Devices#plugins).

To completely remove GSConnect, all files and settings run following commands *in order* from the command-line:

    gnome-shell-extension-tool -d gsconnect@andyholmes.github.io
    rm -rf ~/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io
    rm -rf ~/.cache/gsconnect
    rm -rf ~/.config/gsconnect
    dconf reset -f /org/gnome/shell/extensions/gsconnect/

## Detected Problems

> **These problems are automatically detected. Do not edit this section.**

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

3. **Restart GSConnect in the Service Preferences**

    ![Restart the service][preferences-service-restart]
   

4. **Open a New Issue**
   
   If you are still getting this error notification, please open a [New Issue][new-issue].

<h3 id="ProxyError">Proxy Error</h3>

This error means a connection failed to connect or authenticate with the network proxy. As a rule, neither GSConnect nor KDE Connect ([#376187](https://bugs.kde.org/show_bug.cgi?id=376187)) will use the system proxy.

If you require GSConnect to open connections through the system proxy, please open a [New Issue][new-issue] and be prepared to help test.

<h3 id="GvcError">PulseAudio Error</h3>

GSConnect uses the PulseAudio bindings shipped with Gnome Shell for volume control features. This error means that GSConnect failed to find the required typelib (`Gvc-1.0.typelib`).

If you installed GSConnect from https://extensions.gnome.org or Zip file, please open a [New Issue][new-issue] including your distribution and output of `locate Gvc-1.0.typelib`.

If you installed GSConnect from a distribution package, please file a bug with the package maintainer and reference the [Packaging](Packaging) page.


[add-devices-by-ip]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/kdeconnect-android/add-devices-by-ip.png
[preferences-connect-to]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-connect-to.png
[preferences-refresh]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-refresh.png
[preferences-service]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-service.png
[preferences-service-restart]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-service-restart.png
[preferences-shell]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-shell.png
[gsconnect-android]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/gsconnect-android.png

[wayland-atspi]: https://wiki.gnome.org/Accessibility/Wayland

[new-issue]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/new
[design]: https://wiki.gnome.org/Projects/GnomeShell/Design/Principles
[hig]: https://developer.gnome.org/hig/stable/
[dconf-editor]: https://wiki.gnome.org/Projects/dconf#GUI_editor
[kdeconnect]: https://community.kde.org/KDEConnect
[google-play]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[f-droid]: https://f-droid.org/packages/org.kde.kdeconnect_tp/
