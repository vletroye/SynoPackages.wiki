This is the list of Package Folders supported by DSM 7.x

## Real applications:

* None yet

## For illustration purpose only

* [MODS Dummy 7.x](MODS-Dummy-7.x): a basic Synology Package running the command 'phpinfo'.
* [MODS Sample - Basic CGI 7.x](MODS-Sample-Basic-CGI-7.x): a Package to call a cgi (shell) executing a php script.
* [MODS Sample - Script 7.x](MODS-Sample-Script-7.x): a Package to call a shell script whose output is displayed in a php page.
* [MODS Sample - Simple CGI 7.x](MODS-Sample-Simple-Cgi-7.x): a demo (html, php, ajax) based on [banago's php website](https://github.com/banago/simple-php-website/wiki) with a cgi router installed using a sudoer account.
* [MODS Sample - Advanced CGI 7.x](MODS-Sample-Advanced-Cgi-7.x): a demo (html, php, ajax) based on [banago's php website](https://github.com/banago/simple-php-website/wiki) with a cgi router installed via a SSH console.
* [MODS SPK Tracer 7.x](MODS-SPK-Tracer-7.x): a package logging a lot of info, for tracing purpose, during its own installation/upgrade/uninstallation.

## Drafts **not be used**
* None yet


## CGI Router

Several of these Packages are using a "CGI router". This is a trick used to run php scripts (web pages) without any dependency on the [Synology Web Station](https://www.synology.com/en-global/dsm/packages/WebStation) and the [Package Init_3rdparty](https://www.cphub.net/?p=init3p) (A package enabling applications to run php scripts outside the root web folder - not supported on DSM 7.x).

See details about CGI Routers for DSM 7.x [here](DSM-CGI-Router-7.x).