# Description

This is a packaging of [Php Server Monitor](https://www.phpservermonitor.org/) for Synology created with '[Mods Packager](https://github.com/vletroye/Mods)'.

This package comes with a WIZARDUI which prompt the user to collect parameters required to create a database for php Server Monitor. It comes therefore also with installation scripts that create this database.

Php Server Monitor can be opened in a DSM iFrame (by default) or in a new window.

# Notice

In order to work on Synology, outside the standard root web folder (i.e: in the folder /var/packages/<...>/target), I had to patch the function 'psm_build_url' in the file src\includes\functions.inc.php.

Replace
> $url = rtrim($url, '/');
by
> $url = rtrim($url, '/') . '/index.php';

Indeed, Php Server Monitor is using a path without the page name 'index.php' (Ex.= http://<YourSynology>/webman/3rdparty/MODS_ServerMonitor/?&mod=server_status). This cannot work as there php is no using any default page outside the root web folder. I couldn't use an htaccess either as it is not supported anymore on Synology since recent DSM versions are using nginx.

Also, to not depend on the package Init_3rdparty usually required to run php pages outside the default web root, I am using the technique described [here](https://github.com/vletroye/SynoPackages/wiki/MODS-Advanced-Test-CGI).

# Making of

To be documented here: 
* the installation and uninstallation wizards.
* the post installation script, post upgrade script and pre uninstallation script.

# Illustration

![Php Server Monitor on DSM 6.x](https://i.imgur.com/tDQYsYR.png)

![Php Server Monitor status](https://i.imgur.com/SXttNEa.png)

![Php Server Monitor Wizard db admin](https://i.imgur.com/cHP2ZbS.png)

![Php Server Monitor Wizard db owner](https://i.imgur.com/iqb9cXX.png)