**WARNING:** This page is under construction

## Standard Usage

You should always check the output of the `--help` switch, as options may be added or changed between versions.

```sh
$ cd ~/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io/service/
$ ./daemon.js --help
Usage:
  GSConnect [OPTION…]

Help Options:
  -h, --help                          Show help options
  --help-all                          Show all help options
  --help-gapplication                 Show GApplication options
  --help-gtk                          Show GTK+ Options

Application Options:
  -l, --list-devices                  List available devices
  -a, --list-all                      List all devices
  -d, --device=<device-id>            Target Device
  --pair                              Pair
  --unpair                            Unpair
  --message=<phone-number>            Send SMS
  --message-body=<text>               Message Body
  --notification=<title>              Send Notification
  --notification-appname=<name>       Notification App Name
  --notification-body=<text>          Notification Body
  --notification-icon=<icon-name>     Notification Icon
  --notification-id=<id>              Notification ID
  --photo                             Photo
  --ping                              Ping
  --ring                              Ring
  --share-file=<filepath|URI>         Share File
  --share-link=<URL>                  Share Link
  -v, --version                       Show release version
  --display=DISPLAY                   X display to use
```

## As a Command

It may be convenient to link to the `daemon.js` script, if you have `~/.local/bin` setup in your `PATH`:

```sh
$ ln -sf  ~/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io/service/ \
          ~/.local/bin/gsconnect-cli
$ gsconnect-cli --help
...
```

## Commands Plugin

When running a script with the *Commands* plugin, several environment variables are available to ease scripting:

```sh

echo $GSCONNECT;             # Path to the application (`daemon.js`)
echo $GSCONNECT_DEVICE_DBUS; # DBus object path, useful for Python, GJS or other script
echo $GSCONNECT_DEVICE_ID;   # The id of the device executing the command
echo $GSCONNECT_DEVICE_NAME; # The display name of the device (eg. Google Pixel)
echo $GSCONNECT_DEVICE_ICON; # The themed icon name of the device (eg. smartphone-symbolic)
```

A typical script might look like this:

```sh
#!/bin/bash

screenshot1=/tmp/$(date).png
gnome-screenshot --file=${screenshot1}
screenshot2=/tmp/$(date).png
gnome-screenshot --file=${screenshot2}

${GSCONNECT} --device ${GSCONNECT_DEVICE_ID} --share-file ${screenshot1} \
                                             --share-file ${screenshot2}
```