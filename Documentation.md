## General information
See **man pacaur**.

## Fallback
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

### Sudo configuration
Pacaur is designed to be used with [[sudo]] for minimal password prompting and your {{ic|/etc/sudoers}} should be configured accordingly.

To avoid password prompt timeout (typically if you went grabbing a coffee while waiting the build to finish), disable it in your sudoers:
<pre>
Defaults passwd_timeout=0
</pre>

Alternatively, enable the '''sudoloop''' option in the config file.
