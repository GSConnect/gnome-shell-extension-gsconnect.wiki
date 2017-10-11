***THIS PAGE IS INCOMPLETE***

The POT file for translations can be found in the po directory, or downloaded directly from [here][pot]. If the POT file has not been regenerated recently, you may do so in the [build directory](Installation) by running the command:

    ninja gsconnect-pot
    
For contributors submitting a [Pull Request](../pulls), try to remember to run the these two commands to re-align the POT file with current source and the PO files for each language (in the [build directory](Installation)):

    ninja gsconnect-pot
    ninja gsconnect-update-po
    
Please submit new translations as either a Pull Request or by posting it in [Issue #1](../issues/1).

[new-issue]: ../issues/new
[pot]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/gnome-shell-extension-mconnect.pot