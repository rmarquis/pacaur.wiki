When reporting problems, please:

* check whether **makepkg -si** can build and install a package successfully. As pacaur relies exclusively on makepkg to build and install packages, the PKGBUILD must be corrected by its maintainer if makepkg fails.
* check whether the package and its dependencies provide correct [AUR metadata](https://wiki.archlinux.org/index.php/Arch_User_Repository#AUR_metadata).
* check that the problem is reproducible, and is not caused by a misconfiguration of pacaur/pacman/makepkg/sudoers/gpg/etc.
* check that the problem isn't due to the use of an intermediary pacman wrapper (such as powerpill).
* post the ouput of "bash -x pacaur <your command>" in the [forum thread](https://bbs.archlinux.org/viewtopic.php?pid=937423) or on github to help debug the issue.