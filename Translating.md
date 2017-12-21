Thank you for considering contributing a translation to this project. I know it takes a lot of time and effort and I try to make it as easy as possible by using clear language, reusing phrases and keeping changes to a minimum. Consider subscribing to the [Translation Thread](../issues/1) to be notified of new and changed translatables. I usually give a few days notice before the next release, but you're welcome to ask for an extension so your translation can make it into a release.

The POT file for translations can be found in the po directory, or downloaded directly from [here][pot]. If the POT file has not been regenerated recently, you may do so in the [build directory](Installation) by running the command:

    ninja org.gnome.Shell.Extensions.GSConnect-pot
    
For contributors submitting a [Pull Request](../pulls), try to remember to run the these two commands to re-align the POT file with current source and the PO files for each language (in the [build directory](Installation)):

    ninja org.gnome.Shell.Extensions.GSConnect-pot
    ninja org.gnome.Shell.Extensions.GSConnect-update-po

You should also remember to put the language code for your translation in the [LINGUAS file][linguas] on it's own line. For example, if your po file was named `fr_FR.po` (French - FRANCE):

    en_GB
    fr_FR
    pl
    
Please submit new translations as either a Pull Request or by posting it in [Issue #1](../issues/1).

[new-issue]: ../issues/new
[pot]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/org.gnome.Shell.Extensions.GSConnect.pot
[linguas]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/LINGUAS