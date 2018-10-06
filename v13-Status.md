> **NOTE: This wiki page is for testers and developers, please do not edit it.**

## General

v13 will be the next stable release and is based on a major rewrite with many changes to the architecture, settings and default behaviour. While `master` should be stable and functional, there is no doubt that there will be some problems.

There will be at least one release candidate and testers would be greatly appreciated, especially from users with less common hardware or setups such as HiDPI, touchscreens, Wayland and networks with large numbers of devices.

If you decide to take part in testing, keep in mind that this will be a process, so use your judgement and try to only open a [New Issue][new-issue] for problems that are critical or have broad consequences. Include **[v13]** in the title of the issue when opening.

For discussion and questions about v13, please use the IRC/Matrix channel:

* IRC: irc://irc.gimp.org/#gsconnect
* Matrix: https://matrix.to/#/#_gimpnet_#gsconnect:matrix.org

## Notable Changes

* Requires `gnome-shell >= 3.28`
* All supported plugins are loaded by default
* New `systemvolume`/PulseAudio plugin
* New "Do Not Disturb" feature in User Menu
* Improved notification support (GNotifications and behaviour)
* Support for GData (Google) dropped in favour of libfolks aggregation
* Most DBus interfaces replaced by GAction/GMenu and ObjectManager
* More use of async and threading

There are also some experimental features included such as Bluetooth and SMS/Contacts sync that require building the Android app from git. As these features are a work-in-progress within the KDE Connect project, please do not file issues for these features.

## Tentative Roadmap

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
|         | Fix #212                                      |   |
| v13-RC1 | First release candidate                       |   |
|         | Finalize translatable strings                 |   |
|         | Confirm requirements of distro packagers      |   |
|         | Last call for new & updated translations      |   |
| v13-RC2 | Second release candidate                      |   |
| v13     | Release on Github, submit to Extensions site  |   |
| TBA     | Command-line scripting                        |   |
|         | Menu Editor (maybe)                           |   |
|         | Messaging/Repliable notifications             |   |

[new-issue]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/issues/
