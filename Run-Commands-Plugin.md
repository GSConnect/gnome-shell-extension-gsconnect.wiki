### Functionality
The Run Commands Plugin allows you define local commands that can be executed by remote devices. The commands are run with `/bin/sh -c`.

#### WARNING!
It should be obvious how this can cause [egregious][egregious] damage to your system. Exercise your own better judgement when defining commands and using this plugin. If you need to do something complicated, put it in a shell script.

### Settings
![Notifications Plugin Settings][plugin-settings-run-commands]

#### Commands
Add or Remove commands to the list which will be sent to remote devices.

### Planned Features
* An application chooser feature

[egregious]: https://www.google.com/search?q=egregious
[plugin-settings-run-commands]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/blob/master/extra/plugin-settings-run-commands.png