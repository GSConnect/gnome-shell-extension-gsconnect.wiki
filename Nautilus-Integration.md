Nautilus Integration is an extension that allows you to send files (but not directories) to devices directly from the file browser context menu.

Below is a screenshot of the Nautilus extension in action.

![Nautilus showing Context Menu Integration][nautilus-integration]

### Dependancies
Nautilus integration is an ***optional*** feature and requires:

* Nautilus Python Bindings
  * Fedora: `nautilus-python`
  * Ubuntu: `python-nautilus`
* Nautilus GIR
  * Fedora: `nautilus-extensions`
  * Ubuntu: `gir1.2-nautilus-3.0`

### Technical Details

When enabled a symbolic link will be made from `nautilus-gsconnect.py` in the extension directory to `~/.local/share/nautilus-python/extensions/`, after which a notification will appear advising you to restart Nautilus with button titled *Restart* (alternatively you may  run `nautilus -q` in a terminal). **Be warned**, restarting Nautilus will close any currently open windows. The same notification will appear when disabled and the symbolic link will be removed.

[nautilus-integration]:  https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/nautilus-integration.png