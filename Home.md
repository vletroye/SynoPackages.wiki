### About this Repository

This Repository contains a list of folders with "Package Sources" for Synology. I have created those for my own purpose:
* by modifying existing Synology Packages (Ex.: 'MODS SSPKS' which is a modification of [Julien Del-Piccolo](http://www.jdel.org/)'s [Simple SPK Server](https://github.com/jdel/sspks/))
* by creating my own Packages (Ex.: 'MODS Package Manager' which is a package to help in moving packages from a volume to another)
* by packaging existing applications (Ex.: 'MODS Server Monitor' is a package to deploy [Php Server Monitor](https://www.phpservermonitor.org) on Synology)

Those 'Package Folders' can be opened with "[Mods Packager](https://github.com/vletroye/Mods)", a Windows UI I wrote to build Synology Packages (Actually **Mods Packager** (_My Own DSM Shortcut_) was initially created to add shortcuts on the DSM Desktop in order to easily open Urls).
> Run "[Mods Packager](https://github.com/vletroye/Mods)" and open any of the folders available here, either by using the menu "File > Open" or by drag&dropping the folder or the .spk file onto Mods Packager's Main UI.

As Packages for DSM 6.x and older are not supported anymore by DSM 7.x, I have created two lists:
1. [Packages for DSM 6.x](DSM-6.x) (and older)
2. [Packages for DSM 7.x](DSM-7.x)

***

### Install those Packages

You can download the Package Folders, which contains also the spk files... But those are theoretically also published on my own '_**SPK server**_' available [here](https://olympe.letroye.be/sspks/)

> Add https://olympe.letroye.be/sspks/ into the Package Sources of Package Center's settings.

You install those packages **at your own risk**! I highly recommend you to test them in a Virtual DSM first:
1. Using [Xpenology](https://xpenology.org/) in VMWare:
  * Either a DSM 6.2.2 on a [virtual DS918](https://www.beatificabytes.be/setup-dsm-6-2-2-in-a-virtual-synology-ds918-using-vmware/)
  * Or a DSM 6.2.2 on a [virtual DS3617xs](https://www.beatificabytes.be/setup-dsm-6-2-2-in-a-virtual-synology-ds3617xs-using-vmware/)
  * NB: DSM 7.x will probably never be supported:
2. Using a DSM Virtual Machine
  * [DSM 6.x](https://www.wundertech.net/how-to-setup-a-synology-dsm-virtual-machine-vdsm/)
  * [DSM 7.x](https://www.wundertech.net/install-synologys-dsm-7-0-beta-as-a-virtual-machine/)

***

### Create your own packages for Synology

For that purpose, you need to read the documentation of my "[Mods Packager](https://github.com/vletroye/Mods)" available [here](https://github.com/vletroye/Mods/wiki).

But if you are looking for samples, I suggest to look:
* at "[MODS Dummy](https://github.com/vletroye/SynoPackages/wiki/MODS-Dummy)" if you are using a DSM 6.x or lower.
* at "[MODS Dummy 7.x](https://github.com/vletroye/SynoPackages/wiki/MODS-Dummy-7.x)" if you are using a DSM 7.x.


***

### About CGI Routers

Most of my Packages are using a "CGI router". This is a trick used to run php scripts (web pages) without any dependency on the [Synology Web Station](https://www.synology.com/en-global/dsm/packages/WebStation) and the [Package Init_3rdparty](https://www.cphub.net/?p=init3p) (A package enabling applications to run php scripts outside the root web folder).

See details about CGI Routers here:
1. for [DSM 6.x](DSM-CGI-Router-6.x)
1. for [DSM 7.x](DSM-CGI-Router-7.x)