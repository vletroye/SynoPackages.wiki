## Description

Coming soon (or later)... This is a MODIFIED version of the **simple Synology Package Server**, reverse engineered by jdel from the official Synology package repository and SynoCommunity. It has been extended to refresh the cache when a new version of a package is available, empty the cache when starting/stopping, display an open lock on the logo of unsigned packages, create and store a gpg key for package signing purpose, sign packages, select the installation path and the theme during installation, display a camera on the logo of packages having snapshots to be displayed, display info for the complete list of Packages by picking the model 'Any', ...

## Sources

Find the source code [here](https://github.com/vletroye/SynoPackages/tree/master/MODS%20Simple%20SPK%20Server)

## Notice

The installation can take a lot of time (several long minutes depending on your CPU) due to the creation of the gpg key.

The following errors during the setup can be ignored:
- tail: cannot open 'gpg-conf' for reading: No such file or directory
- gpg: /root/.gnupg/trustdb.gpg: trustdb created

Be sure that a Default Profile PHP 7.3 is configured in the "General Settings" of the "WebStation".

## Making of


## Illustration
