# Documentation

See **man pacaur**.

### Userbase target

Pacaur has two types of users in mind:
* those who prefer to have one single tool to manage AUR and official repositories,
* those who prefer to keep their AUR frontend separate from Pacman.

As such there are two sets of commands: 
* commands that wrap the pacman binary (-S, -Ss, -Si, -Sw. -Su, -Qu, -Sc) and extend its functions to the AUR. This behavior can be disabled with the ''fallback'' variable in the config file.
* commands that are AUR specific (-s, -i, -m, -y, -k, -u).

### Example
By default, pacaur -Ss ''package'' will search the repo, then the AUR if necessary.

 $ pacaur -Ss expac
 community/expac 1-2
     pacman database extraction utility
 aur/expac-git 20110324-1 (24)
     pacman database extraction utility

This behavior is optional and can be disabled with the ''fallback'' variable in the config file. When disabled, pacaur -Ss ''package'' will search the repo only.
 
Also, pacaur -Ssr ''package'' will be restricted to searching in the repo only, while pacaur -Ssa ''package'' will search the AUR.

 $ pacaur -Ssr expac
 community/expac 1-2
     pacman database extraction utility

 $ pacaur -Ssa expac
 aur/expac-git 20110324-1 (24)
     pacman database extraction utility

pacaur -s ''package'' will search the AUR only.

 $ pacaur -s expac
 aur/expac-git 20110324-1 (24)
     pacman database extraction utility

## Configuration

### Config files
Pacaur fully honors pacman and makepkg configuration files, as well as the sudoers and cower config file (if existing).

In particular, the following options in {{ic|/etc/pacman.conf}} can be used for further configuration:
* '''Colors''' to enable colored output.
* '''VerbosePkgLists''' to display the name, version and size of target packages formatted as a table.

Note that pacman and makepkg '''environment variables''' ({{ic|$BUILDDIR}}, {{ic|$PKGDEST}}, {{ic|$PACMAN}}, ...) are fully honored.

### Sudo configuration
Pacaur is designed to be used with [[sudo]] for minimal password prompting and your {{ic|/etc/sudoers}} should be configured accordingly.

To avoid password prompt timeout (typically if you went grabbing a coffee while waiting the build to finish), disable it in your sudoers:
<pre>
Defaults passwd_timeout=0
</pre>

Alternatively, enable the '''sudoloop''' option in the config file.

### Auto completion

#### Bash
Because of speed issue, AUR completion is disabled by default.

You can enable it by uncommenting this line in the {{ic|/usr/share/bash-completion/completions/pacaur}} file:

    # S) _pacman_pkg Slq; _cower_pkg;; # disabled. Too slow and no fallback var support.

#### Zsh

You can disable AUR completion using the following zstyle:

    zstyle ':completion:*:pacaur:*' remote-access false

The name `remote-access` mimics other completion zstyles like _cvs and _scp
that use this for deciding whether to complete remote files or not.

## Troubleshooting

> Most complicated errors result from out-dated pacaur/cower package in your system, in case you did not even understand what the error is about and/or cannot find any solution, try explicitly updating your pacaur/cower first.

### Dependency pod2man not found

If the required ''pod2man'' dependency isn't found when building with makepkg, you'll have to ensure {{ic|/usr/bin/core_perl}} is in your system {{ic|$PATH}}.

### No results found for error
If pacman or its dependencies are updated, pacaur may output "no results found for error". If this occurs, you may need to [[Arch_User_Repository#Acquire_build_files|rebuild]] the {{AUR|cower}} backend.

### Host name error
When checking AUR packages for updates, pacaur outputs a lot of "no results found for [packages]:" messages in spite of the internet line working correctly.
* [[General recommendations#DNS_speed_improvement|Configure your DNS server]] to improve queries speed. Try using Google primary DNS (8.8.8.8 and 8.8.4.4).
* Alternatively, tweak cower's config file to decrease the number of threads used in "MaxThread" variable.

### Using gvim as editor
When using gvim as editor, gvim opens but the build continues. In the config file, try:

<pre>
editor="gvim --nofork"
</pre>

## Improving pacaur

### Internationalization
See [https://github.com/Spyhawk/pacaur/blob/master/po/HOWTO Internationalization howto].

### Bug reports
When reporting problems, please:

* check whether "makepkg -si" can build and install a package successfully. As pacaur relies exclusively on makepkg to build and install packages, the PKGBUILD must be corrected by its maintainer if makepkg fails.
* check whether the package and its dependencies provide correct [[Arch_User_Repository#AUR_metadata|AUR metadata]].
* check that the problem is reproducible, and is not caused by a misconfiguration of pacaur/pacman/makepkg/sudoers/gpg/etc.
* post the ouput of "bash -x pacaur <your command>" in the [https://bbs.archlinux.org/viewtopic.php?pid=937423 forum thread] or on [https://github.com/Spyhawk/pacaur github] to help debug the issue.

### Feature requests
Pacaur is considered as being "feature complete" and will most probably not include any new features. However, any improvement request or patch will be considered, and might be implemented as long as the objectives of speed, simplicity, fast workflow, uncluttered interface and the Arch way are respected.

## See also
* [https://bbs.archlinux.org/viewtopic.php?pid=937423 Forum page]
* [https://github.com/rmarquis/pacaur pacaur's github page]