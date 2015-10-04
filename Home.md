Pacaur is an Arch User Repository (AUR) helper aiming at speed and simplicity, designed to **minimize user prompt interaction** and to use an uncluttered interface. It is built upon the well designed cower and expac C backends.

> Pacaur is targeted at '''advanced users''' who want some degree of automation for repetitive tasks. It is designed upon your assumed knowledge of the [manual build process](https://wiki.archlinux.org/index.php/Arch_User_Repository) with makepkg and its configuration options, the AUR as well as pacman, cower, sudo, and gpg configuration options. If you want to make full use of pacaur, you have to master these tools first and be ready to deal with the expected unexpected breakage.

## Philosophy

Pacaur's main feature revolves around a ''fast workflow'' idea, that is, '''spending as little time as possible interacting with package management prompts'''. Speed, simplicity and the need for an uncluttered interface were also taken into consideration.

A few characteristics:

* It minimizes user interaction, by retrieving and editing all PKGBUILDs, solving conflicts and asking about providers before building anything.
* It fully supports split packages with proper independent subpackages installation.
* It can be used as a separate AUR frontend, or a single tool to manage official and AUR packages.
* It does not add a lot of features, but simply extends pacman to manage the AUR.
* It solves the dependency tree entirely through the AUR RPC interface in a secure way.
* It is a small bash script using existing tiny libraries and has very good performance with a small memory footprint.

See also [Why pacaur sucks less](https://bbs.archlinux.org/viewtopic.php?pid=937423#p937423) in the official forum thread.

## Resources
* [[Installation]]
* [[Documentation]]
* [[Changelog]]
* [Known bugs](https://github.com/Spyhawk/pacaur/issues?labels=bug&state=open)
* [Internationalization](https://github.com/Spyhawk/pacaur/blob/master/po/HOWTO)