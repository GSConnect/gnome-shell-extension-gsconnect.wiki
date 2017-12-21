Thank you for considering contributing a translation to this project. I know it takes a lot of time and effort and I try to make it as easy as possible by using clear language, reusing phrases and keeping changes to a minimum. Consider subscribing to the [Translation Thread](../issues/1) to be notified of new and changed translatables. I usually give a few days notice before the next release, but you're welcome to ask for an extension so your translation can make it into a release.
    
Please submit new translations as either a [Pull Request](../pulls) or by posting it in [Issue #1](../issues/1).

### Translating the Gnome Shell Extension

The POT file for translations can be found in the [po][po] directory, or downloaded directly from [here][pot]. You can use a translating program such as [POEdit][poedit] to create translations from this file for your language. The POT file may not be aligned with the current code base, so you should make sure to run the following command in the [build directory](Installation#building-from-git):

    ninja org.gnome.Shell.Extensions.GSConnect-pot

If you are modifying an existing translation, you can realign it to the POT file by running:

    ninja org.gnome.Shell.Extensions.GSConnect-update-po

After you are done creating or modifying your `.po` file, copy it to `po/` in the source directory and include the language code for your translation in the `po/LINGUAS` file. For example, if your translation was named `fr_FR.po` you would add `fr_FR` on its own line:

    es
    fr_FR
    pl

To test your new translation, install it from the build directory by running:

    ninja install-zip

Then restart Gnome Shell (X11/Xorg: <kbd>Alt</kbd> + <kbd>F2</kbd> then `restart`. Wayland: log out and log in again).

[new-issue]: ../issues/new
[pot]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/org.gnome.Shell.Extensions.GSConnect.pot
[po]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/
[poedit]: https://poedit.net/
[linguas]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/LINGUAS