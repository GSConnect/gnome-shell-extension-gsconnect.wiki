> **NOTE: This wiki page is for testers and developers, please do not edit it.**

For discussion and questions, please use the IRC/Matrix channel:

* IRC: irc://irc.gimp.org/#gsconnect
* Matrix: https://matrix.to/#/#_gimpnet_#gsconnect:matrix.org

## Current Status

The next stable release will be **v13**, based on rewrite. The current development release is **v13-rc1** which should be stable for most users.

Testers would be appreciated (include **[v13]** in the title of a [New Issue][new-issue]), in particular for some of the following issues:

* "Dirty" upgrade from v12 -> v13
* HiDPI Screens
* Touchscreens
* Wayland (except Remote Input)
* Proxy networks
* Networks with large numbers of devices

There are also experimental features included such as Bluetooth and SMS/Contacts sync that require building the Android app from git.

## Roadmap

| Target  | Task                                          | ✓ |
|---------|-----------------------------------------------|---|
|         | Fix GMenu submenus not showing sometimes      | ✓ |
|         | Fix SMS URI handling                          | ✓ |
|         | Fix Contacts/Sms UI                           | ? |
|         | Error detection and notification              | ✓ |
|         | PackageKit integration                        | ✓ |
|         | Improve HiDPI support                         | ✓ |
|         | Refactor Telephony wrt upcoming SMS Plugin    | ✓ |
|         | Script for WebExtension translations          | ✓ |
|         | Fix #212                                      | ✓ |
| v13-RC1 | First release candidate                       | ✓ |
|         | Finalize translatable strings                 | ✓ |
|         | Confirm requirements of distro packagers      |   |
|         | Last call for new & updated translations      |   |
| v13-RC2 | Second release candidate                      |   |
| v13     | Release on Github, submit to Extensions site  |   |
| TBA     | Command-line scripting                        |   |
|         | Menu Editor (maybe)                           |   |
|         | Messaging/Repliable notifications             |   |

[new-issue]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/
