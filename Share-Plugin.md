### Functionality
The Share Plugin allows you send and receive files or links. If you have [Nautilus Integration](Nautilus-Integration) enabled, you can also send files (but not directories) from the file browser context menu.

#### File Transfers
When a file transfer begins a notification will be shown informing you the filename and device the file is being sent to or received from. Most transfer are extremely quick, but a button titled "Cancel" will be available should you choose to cancel the file transfer. If an incoming file transfer is cancelled or fails, the partial file will be removed and a notification will be shown (with an error message, if present). If a transfer completes successfully a notification will be shown, and if it is an incoming transfer two buttons titled "Open Folder" and "Open File" will be available to let you easily view or open the received file.

#### Link Sharing
If a link is sent or received, it is automatically opened in the default application for the receiving device (eg. Google Chrome, Firefox, etc).

#### Share Dialog
Below is the customised File Chooser Dialog used to share files and links in GSConnect. There is a toggle button between the "Search" and "Send" buttons which reveals a text entry in the header bar for sharing links. Links should begin with either `https://` or `http://`, but if you enter a link without one of these, it will be prefixed with `https://` (eg. `www.google.com` becomes `https://www.google.com`).

![Share Dialog][share-window]

#### Extension Button
Below is the **Share File/URL** button as it appears in the Device Menu.

![Share as seen in the Device Menu][device-menu-share]

### Settings
![Share Plugin Settings][plugin-settings-share]

#### Receiving
* **Download Directory**

  This is the folder where received files will be saved.
* **Use a subdirectory named <Device Name>**

  If enabled, received files will be saved in a subdirectory under the directory specified in **Download Directory** (eg. `~/Downloads/Google Pixel/ebook.pdf`).

### Known Issues
* It's technically possible to get progress updates from the transfer, but the notification updates so fast you can never hit the "Cancel" button, so this feature is currently disabled.

### Planned Features
* It's technically possible to send and receive plain text, but there's no obvious way to deal with it. KDE Connect saves it as a temp file and opens it in a text editor...
* There are some internals that could be fancied up (eg. exporting transfer progress over DBus).

[share-window]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/share-window.png
[device-menu-share]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/device-menu-share.png
[plugin-settings-share]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/plugin-settings-share.png