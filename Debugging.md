***THIS PAGE IS INCOMPLETE***

### General Debugging

Once you have enabled [debug mode](Preferences#debug-mode) in the extension preferences, basic output can be viewed by running the following command in an open terminal:

```
$ journalctl /usr/bin/gnome-shell -f -o cat
[gsconnect@andyholmes.github.io]: DEBUG: initializing extension
[gsconnect@andyholmes.github.io]: DEBUG: enabling extension
[gsconnect@andyholmes.github.io]: DEBUG: extension.SystemIndicator._serviceAppeared()
[gsconnect@andyholmes.github.io]: DEBUG: extension.SystemIndicator._deviceAdded(/modules/kdeconnect/devices/5dd3aea571d9f746)
[gsconnect@andyholmes.github.io]: DEBUG: extension.DeviceMenu._statusChanged(/modules/kdeconnect/devices/5dd3aea571d9f746)
[gsconnect@andyholmes.github.io]: DEBUG: extension.DeviceMenu._pluginsChanged()
[gsconnect@andyholmes.github.io]: DEBUG: extension.DeviceMenu._batteryChanged(false,47)
[gsconnect@andyholmes.github.io]: DEBUG: extension.DeviceIndicator._sync()
```

### Debugging DBus

The easiest way to debug the DBus interface GSConnect is using [D-Feet][dfeet], which should be available from your distribution's package manager. This can give you a lot of useful information to aid in tracking down problems, and can even let you execute some commands directly or write a program that uses the functionality of the daemon.

![D-Feet showing the GSConnect DBus Interface][dfeet-gsconnect]

[new-issue]: ../../issues/new
[dfeet]: https://wiki.gnome.org/Apps/DFeet
[dfeet-gsconnect]: https://github.com/andyholmes/gnome-shell-extension-mconnect/blob/master/extra/dfeet-gsconnect.png