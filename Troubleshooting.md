These are some common problems that may occur when using GSConnect. Please see the [FAQ](Frequently-Asked-Questions) for more general questions about GSConnect.

* [Detected Problems](#detected-problems)
  * [Network Error](#LanError)
  * [Proxy Error](#ProxyError)
  * [PulseAudio Error](#GvcError)
  * [Incompatible SSH Library](#SSHSignatureError)
  * [Wayland Not Supported](#WaylandNotSupported)

* [Connecting Devices](#connecting-devices)
  * [Connecting an Android Device](#connecting-an-android-device)

* [Other problems](#other-problems)
  * [Remote filesystems open in the wrong application](#remote-filesystems-open-in-the-wrong-application)

## Detected Problems

This is a short list of common problems that GSConnect can detect automatically. Please do not edit this section.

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

This error means a connection failed to connect or authenticate with the network proxy. No further help yet, sorry.

<h3 id="GvcError">PulseAudio Error</h3>

GSConnect uses the PulseAudio bindings shipped with Gnome Shell for volume control features. This error means that GSConnect failed to find the required typelib (`Gvc-1.0.typelib`).

If you installed GSConnect from a distribution package manager, please file a bug with the package maintainer and reference the [Packaging](Packaging) page. 

If you installed GSConnect from https://extensions.gnome.org or another user install method, please open a [New Issue][new-issue] including your distribution and output of `locate Gvc-1.0.typelib`.

<h3 id="SSHSignatureError">Incompatible SSH Library</h3>

Some newer versions of OpenSSH seem to be incompatible with the Android app, which breaks remote file system (SFTP) support. The issue is known by developers and a fix is in progress. Please be patient.

<h3 id="WaylandNotSupported">Wayland Not Supported</h3>

Some features require functionality not yet available in Gnome on Wayland. Currently **Clipboard features are enabled** using a workaround, but **Remote Input features are disabled** (see [Accessibility + Wayland](https://wiki.gnome.org/Accessibility/Wayland) for more information). Clipboard features may be disabled on Wayland in future.


## Connecting Devices

### Connecting an Android device

1. Install the [KDE Connect][kdeconnect] Android app from [Play Store][google-play] or [F-droid][f-droid]

   [<img alt='Get it on Google Play' src='https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png' height='80'/>][google-play][<img src="https://f-droid.org/badge/get-it-on.png"
      alt="Get it on F-Droid"
      height="80">][f-droid]

2. Open the Android app and GSConnect preferences

    ![GSConnect & KDE Connect Android][gsconnect-android]

3. Click <kbd>Refresh</kbd> in GSConnect preferences or the Android app

   ![Service Preferences][preferences-refresh]

4. If still not successful, try adding GSConnect's IP manually:

   <img src="https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/kdeconnect-android/add-devices-by-ip.png" width="640">

5. Then try connecting to the Android device directly:

    ![Connect to...][preferences-connect-to]

6. Check you Proxy, Router and VPN

   You must open ports **1716-1764** for **TCP and UDP** and **allow broadcasts**.

7. Open a [New Issue][new-issue].

### Remote filesystems open in the wrong application

Sometimes the wrong application is registered as the default handler for the `inode/directory` mime-type. You can set the correct handler by running the following command in a terminal as a regular user:

    $ xdg-mime default org.gnome.Nautilus.desktop inode/directory

`org.gnome.Nautilus.desktop` can be replaced with another file manager or application if desired.

[add-devices-by-ip]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/kdeconnect-android/add-devices-by-ip.png
[preferences-connect-to]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-connect-to.png
[preferences-refresh]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-refresh.png
[preferences-service]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-service.png
[preferences-service-restart]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-service-restart.png
[preferences-shell]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/preferences-shell.png
[gsconnect-android]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/gsconnect-android.png

[new-issue]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/new
[design]: https://wiki.gnome.org/Projects/GnomeShell/Design/Principles
[hig]: https://developer.gnome.org/hig/stable/
[dconf-editor]: https://wiki.gnome.org/Projects/dconf#GUI_editor
[kdeconnect]: https://community.kde.org/KDEConnect
[google-play]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[f-droid]: https://f-droid.org/packages/org.kde.kdeconnect_tp/
