> ***THIS PAGE IS INCOMPLETE AND/OR OUTDATED***

> **Note to Users**
> 
> This documentation is meant for Gtk and Gnome Shell themers. If you encounter a bug specific to a Gtk or Gnome Shell theme, you should file a *downstream* bug report with the theme maintainer and direct them to this page.

GSConnect is made of two distinct parts; the Gnome Shell extension and the service daemon. There is custom CSS for some Clutter/St widgets in the Gnome Shell extension (`stylesheet.css`) and Gtk widgets used in the GSConnect service (`application.css`).

### Gnome Shell

The Shell extension includes default CSS rules in [`stylesheet.css`][stylesheet-css]. The main UI widget in GSConnect is the device menu, which has an object hierarchy like so:

* `PopupMenu.PopupBaseMenuItem.gsconnect-device-box`
  * `StButton.gsconnect-device-button`
    * `StDrawingArea`
  * `StBoxLayout.gsconnect-control-box`
    * `StBoxLayout.gsconnect-title-bar`
      * `StLabel.gsconnect-device-name`
        * `StWidget.gsconnect-title-separator` (inherits from .popup-separator-menu-item)
        * `StBoxLayout.gsconnect-device-battery`
          * `StLabel`
          * `StIcon`
    * `StBoxLayout.gsconnect-plugin-bar`
      * `StButton.gsconnect-menu-action` (inherits from .system-menu-action)
        * `StIcon`
    * `StBoxLayout.gsconnect-status-bar`
      * `StLabel`

#### Tooltips

GSConnect uses custom tooltip widgets with an object hierarchy like so:

* `StBin.gsconnect-tooltip`
  * `StBoxLayout`
    * `StIcon`
    * `StLabel`

### Gtk

The service includes default CSS rules in [`application.css`][application-css], which has a few classes of interest.

* **`.badge-button`**

  Used for the Chrome and Firefox buttons in Preferences -> Other.

* **`.message-in`**
* **`.message-out`**

  Used for message bubbles in the SMS/Messaging window, which are a subclass of `GtkLabel`. Incoming messages are always aligned to the left side and outgoing messages to the right side, regardless of language direction.

  Message bubbles may have links in them, with `color` set to `@theme_selected_fg_color` by default to contrast with the default `background` of `@theme_selected_bg_color` (20% or 100% opacity).

* **`.connection-status`**

  This is a simple overlay display in the SMS/Messaging window when the associated device goes offline. **There's a good chance this class will be removed in the near future.**


[application-css]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/data/application.css
[stylesheet-css]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/src/stylesheet.css