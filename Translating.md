> ## ATTENTION
>
> GSConnect is in the process of merging a rewrite. Translatable strings are
> not finalized and pull requests for translations will be considered
> work-in-progress until further notice. Subscribe to the
> [Translations Discussion thread](../issues/1) to receive updates.
>
> For more information, see [v13 Status](v13-Status).

Thank you for considering contributing a translation to this project. I know it takes a lot of time and effort and I try to make it as easy as possible by using clear language, reusing phrases and keeping changes to a minimum. Consider subscribing to the [Translation Thread](../issues/1) to be notified of new and changed translatables. I usually give a few days notice before the next release, but you're welcome to ask for an extension so your translation can make it into a release.

### Getting setup

To contribute a translation you'll need a [GitHub account](https://github.com/join) and `git` to create a fork, [Meson](http://mesonbuild.com) to build the project and a translation program such as [POEdit][poedit].

First create a fork of the repository:

<img src="https://github-images.s3.amazonaws.com/help/bootcamp/Bootcamp-Fork.png" height="74" width="369"/>

Then clone your fork locally and initialize a build directory:

````sh
git clone https://github.com/<your_username>/gnome-shell-extension-gsconnect.git
meson gnome-shell-extension-gsconnect/ gsconnect-build/
````

### Translating the Gnome Shell Extension

1. Ensure the POT file is aligned with the current code by running `ninja` in the `gsconnect-build` directory
    ````sh
    cd gsconnect-build
    ninja org.gnome.Shell.Extensions.GSConnect-pot
    ninja org.gnome.Shell.Extensions.GSConnect-update-po
    ````
2. You can now use a program such as [POEdit][poedit] to create a new translation for your language from `gnome-shell-extension-gsconnect/po/org.gnome.Shell.Extensions.GSConnect.pot` or modify an existing translation by opening a file such as `gnome-shell-extension-gsconnect/po/fr_FR.po`.

    When you're done, save the `.po` file in `gnome-shell-extension-gsconnect/po/` and add the language code for your translation to `gnome-shell-extension-gsconnect/po/LINGUAS`. For example, if your translation was named `fr_FR.po` you would add `fr_FR` on its own line:

    ````
    es
    fr_FR
    pl
    ````

3. In order to test your translation you'll have to install the modified extension and restart Gnome Shell. You can install the translation by running `ninja` in the `gsconnect-build` directory
    ````sh
    cd gsconnect-build
    ninja install-zip
    ````

    If you are using X11/Xorg you can restart Gnome Shell with <kbd>Alt</kbd> + <kbd>F2</kbd> then `restart`. If you are using Wayland you'll have to log out and log in again.

4. When you're happy with your translation, commit the changes and push them to your fork:
    ````sh
    cd gnome-shell-extension-gsconnect
    git commit -a -m "Add/update French translation"
    git push
    ````

    Then open a new [Pull Request][pull-request] from your fork at `https://github.com/<your_username>/gnome-shell-extension-gsconnect`.
    ![...](https://github-images.s3.amazonaws.com/help/pull_requests/recently_pushed_branch.png)

### Translating the WebExtension

Mozilla has a complete description of [WebExtension translations][mdn-i18n] on MDN, but it's fairly straight-forward process. Unfortunately testing is not easily possible due to extension signing and security restrictions, so I don't cover that here.

1. Start by creating a copy of the default english translation:
    ````sh
    cd gnome-shell-extension-gsconnect/webextension/_locales
    cp -R en fr_FR
    ````

2. Open `messages.json` for the new translation in your editor of choice:
    ````sh
    cd gnome-shell-extension-gsconnect/webextension/_locales/fr_FR
    gedit messages.json
    ````

3. Translate the `message` field for each translatable:

    * Each message ID, such as `extensionName` or `contextMenuSinglePlugin`, must not be changed
    * `message` is the translatable string you'll need to edit
    * `description` is a translator comment to describe what the message is for
    * `placeholders` should also be considered a comment and not edited

    ````json
    {
        "extensionName": {
            "message": "GSConnect",
            "description": "The extension name"
        },
        "contextMenuSinglePlugin": {
            "message": "$NAME$ ($PLUGIN$)",
            "description": "Context Menu label for devices that only support a single plugin",
            "placeholders": {
                "name": {
                    "content": "$1",
                    "example": "Nexus 4"
                },
                "plugin": {
                    "content": "$2",
                    "example": "Open in Browser"
                }
            }
        }
    }
    ````

4. When you're happy with your translation, commit the changes and push them to your fork:
    ````sh
    cd gnome-shell-extension-gsconnect
    git commit -a -m "Add/update French translation for WebExtension"
    git push
    ````

    Then open a new [Pull Request][pull-request] from your fork at `https://github.com/<your_username>/gnome-shell-extension-gsconnect`.
    ![...](https://github-images.s3.amazonaws.com/help/pull_requests/recently_pushed_branch.png)


[mdn-i18n]: https://developer.mozilla.org/Add-ons/WebExtensions/Internationalization
[pull-request]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/pulls
[pot]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/org.gnome.Shell.Extensions.GSConnect.pot
[po]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/
[poedit]: https://poedit.net/
[linguas]: https://github.com/andyholmes/gnome-shell-extension-gsconnect/tree/master/po/LINGUAS