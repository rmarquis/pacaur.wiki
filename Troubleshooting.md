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

### Password prompt timeout

To avoid password prompt timeout (typiclaly when you go grab a coffee when waiting for the build to finish), disable it in your sudoers:

 Defaults passwd_timeout=0

Alternatively, enable the _sudoloop_ option.
### Auto completion

#### Bash
Because of speed issue, AUR completion is disabled by default.

You can enable it by uncommenting this line in the _/usr/share/bash-completion/completions/pacaur_ file:

    # S) _pacman_pkg Slq; _cower_pkg;; # disabled. Too slow and no fallback var support.

#### Zsh

You can disable AUR completion using the following zstyle:

    zstyle ':completion:*:pacaur:*' remote-access false

The name `remote-access` mimics other completion zstyles like _cvs and _scp
that use this for deciding whether to complete remote files or not.