> **ATTENTION**
>
> ***These Instructions are deprecated as of v18 and are due to be removed. Please see [Generate Support Log](Help#generate-support-log) instead.***

### General Debugging

Sometimes it may be necessary to access debug messages to help solve an issue. To enable GSConnect debugging and display the debug output, follow these steps:

1. Open "Mobile Settings" and click the menu icon at the top of the window

   ![...][debug-settings-menu]

2. From the menu which comes up, choose the "Debugger" option to open the Debugger Window

   ![...][debug-settings-debugger]

3. Click the circular "Debug Terminal" button

   ![...][debug-open-terminal]

4. A terminal window will open containing two tabs
    * "GJS": Debug logging from the GSConnect service
    * "GNOME Shell": General logging output, only some of which may be related to GSConnect

   ![...][debug-terminal-window]

5. Remember to turn of debug logging when finished

### Warning

Debug messages may contain sensitive information and will appear in your log. 

[debug-settings-menu]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/debug-settings-menu.png
[debug-settings-debugger]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/debug-settings-debugger.png
[debug-open-terminal]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/debug-open-terminal.png
[debug-terminal-window]: https://raw.githubusercontent.com/andyholmes/gnome-shell-extension-gsconnect/master/extra/gsconnect/debug-terminal-window.png
[new-issue]: ../../issues/new
[dfeet]: https://wiki.gnome.org/Apps/DFeet
[dfeet-gsconnect]: https://github.com/andyholmes/gnome-shell-extension-mconnect/blob/master/extra/dfeet-gsconnect.png