### About this Repository

This Repository contains a list of folders with "Package Sources" for Synology. I have created those for my own purpose:
* by modifying existing Synology Packages (Ex.: 'MODS SSPKS' which is a modification of [Julien Del-Piccolo](http://www.jdel.org/)'s [Simple SPK Server](https://github.com/jdel/sspks/))
* by creating my own Packages (Ex.: 'MODS Package Manager' which is a package to help in moving packages from a volume to another)
* by packaging existing applications (Ex.: 'MODS Server Monitor' is a package to deploy [Php Server Monitor](https://www.phpservermonitor.org) on Synology)

Those 'Package Folders' can be opened with "[Mods Packager](https://github.com/vletroye/Mods)", a Windows UI I wrote to build SPK files (Synology Packages). Briefly said: run "[Mods Packager](https://github.com/vletroye/Mods)" and open any of the folders available here, either by using the menu "File > Open" or by drag&dropping the folder or the .spk file onto Mods Packager's Main UI.

If you want to start your own package from a sample, I suggest to look at "[MODS Dummy](https://github.com/vletroye/SynoPackages/wiki/MODS-Dummy)" if you are using a DSM 6.x or lower. If you are using a DSM 7.x Beta, look at "[MODS Dummy 7.x](https://github.com/vletroye/SynoPackages/wiki/MODS-Dummy-7.x)"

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

### About CGI Routers

Most of my Packages are using a "CGI router". This is a trick used to run php scripts (web pages) without any dependency on the [Synology Web Station](https://www.synology.com/en-global/dsm/packages/WebStation) and the [Package Init_3rdparty](https://www.cphub.net/?p=init3p) (A package enabling applications to run php scripts outside the root web folder). While Init_3rdparty runs the php scripts as 'root', my CGI router runs them as 'http'.

By default, Web Applications such as [WordPress](https://www.synology.com/en-global/dsm/packages/WordPress) must be deployed under the www folder (web root): _/\<volumex\>/web_. They can be accessed via _http(s)://\<synology\>/\<package\>_.
But Packages are deployed under /var/packages/\<package\>/target (with a symbolic link under _/\<volumex\>/\\@appstore/\<package\>_) where php scripts may not be run by default. Once authorized with Init_3rdparty or my CGI router trick, they are accessible via _http(s)://\<synology\>:\<adminport\>/webman/3rdparty/\<package\>_.

My CGI router is based on a post of [Rob Van Aarle](http://www.robvanaarle.com/blog/2014/08/embedded-php-app-without-dependencies-for-synology-nas/): the idea is to use the command 'php-cgi' to execute all php pages instead of 'php-fpm'. For that purpose, Rob wrote a central cgi (a bash script) that handles all requests to any php page in the same folder. Redirecting all requests for php pages to that central cgi is made with an .htaccess file when using apache or with a config file when using nginx (the default since DSM 6.x). The cgi script retrieves the name of the requested pages and executes them with 'php-cgi'.

In order to use my CGI router, the packages have to link a config file under the nginx etc/conf/ folder during installation. This requires root access. It was not an issue with DSM 6.x and older as Packages were installed as root per default. But since DSM 7.x, Packages are installed with their own technical account. Fortunately, there are workarounds:
* Either specify, in the package privilege file, an installation account granted sudo rights without password on the command ln and unlink.
* Or, during installation, execute the commands via SSH using an admin account.

See details about CGI Routers here:
1. for [DSM 6.x](DSM-CGI-Router-6.x)
1. for [DSM 7.x](DSM-CGI-Router-7.x)