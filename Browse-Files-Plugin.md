### Functionality
The Browse Files Plugin allows you to mount device filesystems and browse the files. Unless [Automount](#settings) is enabled in the plugin settings, the filesystem will be mounted when the **Browse Files** button is first clicked, which may take a moment. If successful, the Device Menu will expand revealing the available directories that can be browsed. If mounting fails a notification will be shown advising you of the failure.

![Browse Files as seen in the Device Menu][device-menu-browse]

Since the mounted filesystem has little or no overhead when not being browsed, it won't be unmounted until the device disconnects.

### Settings
![Browse Files Plugin Settings][plugin-settings-browse-files]

#### General
* **Automatically Mount**

  If enabled GSConnect will attempt to mount the device filesystem as soon as it connects (or if the plugin is enabled while connected)

### Dependencies
In order to browse remote filesystems you must have `sshfs` installed.

### Known Issues
* Sometimes the wrong application is registered as the handler for directories. There is a fix for this issue described in the [FAQ](Frequently-Asked-Questions#why-do-sftp-directories-open-in-the-wrong-application).
* There are a number of known issues with SFTP/SSHFS on Android; See the [bugs posted on the KDE Connect bug tracker](https://bugs.kde.org/buglist.cgi?quicksearch=kdeconnect%20sftp) before opening an issue.

### Planned Features
* Show as a mounted/mountable volume in Nautilus Places sidebar.
* Maybe use GVfs?

[device-menu-browse]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-menu-browse.png
[plugin-settings-browse-files]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/plugin-settings-browse-files.png