We can use `gsconnect` without Gnome installed, this page explains how to do it for general `wayland` environment.

## Preparations
1. Build `libgnome-volume-control`, which is a subproject of `gnome-shell` but can be [built independently](https://github.com/JingMatrix/gvc);
2. Install [ydotool](https://github.com/ReimuNotMoe/ydotool), and start its service: `systemctl start --user ydotool.service`;
3. Install `wl-type` and `wl-clipboard`.

## Install `gsconnect`
1. Clone this repo;
2. Build and install it: `meson build`, `ninja -C build install-zip`;
3. Creat symbolic link `gsconnect`, for example: `ln -s $HOME/.local/share/gnome-shell/extensions/gsconnect@andyholmes.github.io/service/daemon.js gsconnect`;
4. Put `gsconnect` into your PATH.