Thank you for considering contributing a translation to this project. I know it takes a lot of time and effort and I try to make it as easy as possible by using clear language, reusing phrases and keeping changes to a minimum. Consider subscribing to the [Translation Thread](../issues/1) to be notified of new and changed translatables. I usually give a few days notice before the next release, but you're welcome to ask for an extension so your translation can make it into a release.

### Translating the Gnome Shell Extension

The POT file for translations can be found in the po directory, or downloaded directly from [here][pot]. You can use a translating program such as [POEdit][poedit] to create translations from this file for your language. If you have cloned the master branch, the POT file may not be up to date so you should make sure to run the following command in the [build directory](Installation):

    ninja org.gnome.Shell.Extensions.GSConnect-pot

After creating your `.po` file, copy it to the [po][po] directory and include the language code for your translation in the [LINGUAS file][linguas]. For example, if your translation was named `fr_FR.po` (French - FRANCE):

    en_GB
    fr_FR
    pl

To test your new translation, install it from the build directory by running:

    ninja install-zip

Then restart Gnome Shell (For X11 use <kbd>Alt</kbd> + <kbd>F2</kbd> then `restart`. For Wayland you may have to log out and log in again)
    
Please submit new translations as either a [Pull Request](../pulls) or by posting it in [Issue #1](../issues/1).

[new-issue]: ../issues/new
[pot]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/org.gnome.Shell.Extensions.GSConnect.pot
[po]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/
[poedit]: https://poedit.net/
[linguas]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/LINGUAS