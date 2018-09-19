> ***THIS PAGE IS INCOMPLETE AND/OR OUTDATED***

These are some common problems that may occur when using GSConnect. Please see the [FAQ](Frequently-Asked-Questions) for more general questions about GSConnect.

* [Detected Problems](#detected-problems)
  * [Network Service Failed](#network-service-failed)
  * [Bluetooth Service Failed](#bluetooth-service-failed)
  * [PulseAudio Service Failed](#pulseaudio-error)
  * [Bluetooth Not Supported](#blutetooth-not-supported)
  * [Wayland Not Supported](#wayland-not-supported)

* [Connecting Devices](#connecting-devices)
  * [Connecting an Android Device](#connecting-an-android-device)

* [Other problems](#other-problems)
  * [Can't connect a device](#why-cant-i-see-my-device)
  * [Remote filesystems open in the wrong application](#remote-filesystems-open-in-the-wrong-application)
  
* [Guides](#)
  * [What ports do I need to open?](#what-ports-do-i-need-to-open)
  * [Why can't I use Remote Input in Wayland?](#why-cant-i-use-remote-input-in-wayland)
  * [Can I connect devices over the Internet?](#can-i-connect-devices-over-the-internet)
  * [Why don't I see the "Mobile Devices" menu in the Gnome System menu?](#why-dont-i-see-the-mobile-devices-menu-in-the-gnome-system-menu)

## Detected Problems

This is a short list of common problems that GSConnect can detect automatically. Please do not edit this section.

### Network Service Failed

GSConnect requires ports **1716-1764** for **TCP and UDP**. This error means another program is using those ports, usually KDE Connect (`kdeconnectd`).

1. Check if KDE Connect is running with `pidof`:

    ```sh
    $ pidof kdeconnectd
    18839
    ```

   Or check which program is using port 1716 with `lsof` or `ss`:

    ```sh
    $ lsof -i UDP:1716
    COMMAND     PID   USER   FD   TYPE  DEVICE SIZE/OFF NODE NAME
    kdeconnec 18839 andrew   19u  IPv6 2394913      0t0  UDP *:1716

    $ ss -lup sport = :1716
    State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
    UNCONN  2304    0       0.0.0.0:1716        *:*               users:(("kdeconnectd",pid=18839,fd=19))
    ```

2. If KDE Connect (`kdeconnectd`) is running, you should uninstall it and stop the server. If you have recently uninstalled KDE Connect the server may still be running.

    ```sh
    $ killall -9 kdeconnectd
    ```

3. Restart GSConnect in the **Advanced** page of the Preferences window.

    [ ***FIXME SCREENSHOT*** ]

4. If the problem persists, please open a [New Issue][new-issue].

### Bluetooth Service Failed

Bluetooth support is experimental and not officially supported. This error means that GSConnect failed to connect to Bluez or register the service profile.

If you are interested in developing Bluetooth support in GSConnect, please see the [[DEVEL] Bluetooth Support](https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/17) thread.

### PulseAudio Service Failed

GSConnect uses the PulseAudio bindings shipped with Gnome Shell for volume control features. This error means that GSConnect failed to find the required typelib (`Gvc-1.0.typelib`).

If you installed GSConnect from a distribution package manager, please file a bug with the package maintainer and reference the [Packaging](Packaging) page. 

If you installed GSConnect from https://extensions.gnome.org or another user install method, please open a [New Issue][new-issue] including your distribution, install method and output of `locate Gvc-1.0.typelib`.

### Bluetooth Not Supported

Some features are not available for Bluetooth connections, such as file transfers and remote filesystem browsing. These feature will be unavailable while connected over Bluetooth.

### Wayland Not Supported

Some features require functionality not yet available in Gnome on Wayland. Currently **Clipboard** features are enabled using a workaround, but **Remote Input** features are disabled (see [Accessibility + Wayland](https://wiki.gnome.org/Accessibility/Wayland) for more information). **Clipboard** features may be disabled on Wayland in future.


## Connecting Devices

### Connecting an Android device

1. Install the Android app from [Play Store](#) or [F-droid](#)
2. Open the Android app and GSConnect preferences
3. Click <kbd>Refresh</kbd> in GSConnect preferences or swipe down in the Android app
4. If the Android device is still not visible, add GSConnect's IP manually:

![Manually adding a device](https://user-images.githubusercontent.com/1265208/37671023-009fca7a-2c28-11e8-9d14-3fe9f1831982.png)


### Why can't I see my device?

The default port for discovering and connecting to devices is port 1716. If you have KDE Connect installed or running when GSConnect starts it will end up running on port 1717. Although the protocol allows using this port, the Android app will have trouble discovering devices and the `host:port` must be added manually.

![Manually adding a device](https://user-images.githubusercontent.com/1265208/37671023-009fca7a-2c28-11e8-9d14-3fe9f1831982.png)

If you have recently uninstalled KDE Connect, the service (`kdeconnectd`) may still be running and you will have to stop it and restart the GSConnect service. The easiest way to do that is by logging out and logging in again.

If you have a VPN running on your device (phone), that may block communications. Try turning the VPN off and see if communication is enabled.

### What ports do I need to open?

GSConnect uses ports between 1716 and 1764 over both TCP and UDP to connect and communicate with devices. See [Network Service Failed](#network-service-failed).

### Can I connect devices over the Internet?

Devices are usually discovered by broadcasting a UDP packet to the LAN then receiving incoming TCP connections in response, or receiving a UDP packet from the LAN and responding by opening a TCP connection. There is nothing preventing connecting to devices over the Internet (WAN), so long as the IP address and port are reachable, but there is no support in the extension for initiating such connections.

### Why don't I see the "Mobile Devices" menu in the Gnome System menu?

Make sure the Gnome extension has not been disabled using the "Gnome Tweak Tool" or at https://extensions.gnome.org/local/.

### Why can't I use **Remote Input** in Wayland?

The Remote Input plugin uses AT-SPI to synthesize mouse and keyboard events, which is not functional in Wayland. See the [Remote Input](Remote-Input-Plugin#known-issues) plugin page for more information.

### Remote filesystems open in the wrong application

Sometimes the wrong application is registered as the default handler for the `inode/directory` mime-type. You can set the correct handler by running the following command in a terminal as a regular user:

    $ xdg-mime default org.gnome.Nautilus.desktop inode/directory

`org.gnome.Nautilus.desktop` can be replaced with another file manager or application if desired.


[new-issue]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/new
[design]: https://wiki.gnome.org/Projects/GnomeShell/Design/Principles
[hig]: https://developer.gnome.org/hig/stable/
[dconf-editor]: https://wiki.gnome.org/Projects/dconf#GUI_editor
