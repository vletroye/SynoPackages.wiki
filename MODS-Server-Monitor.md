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

Php Server Monitor was using a path without the page name 'index.php' (Ex.= http://<YourSynology>/webman/3rdparty/MODS_ServerMonitor/?&mod=server_status). And this only work if the path of the application is under the root web folder of Synology. Also, I couldn't use an htaccess as it is not supported anymore on Synology; The most recent DSM versions are indeed using nginx instead of apache.

Also, to not depend on the package Init_3rdparty usually required to run php pages outside the default web root, I am using the technique described [here](https://github.com/vletroye/SynoPackages/wiki/MODS-Advanced-Test-CGI).

# Making of

I wanted to script the creation of the database required to install php Server Monitor and automate its configuration. For that purpose, I have added a WIZARDUI with two steps (i.e.: two screens) and installation scripts.

## Creation of the WIZARDUI 

Step 1: with title 'Database Information' is used to collect information to create the database. This screen has 3 items (each one with a description and one or several fields. Reminder: all fields in the same item must have the same type).
* item 1 is of type 'textfield' and contains 2 subitems (I.e.: 2 text field to be filled)
* item 2 is of type 'textfield' and contains 1 subitem (I.e.: 1 text field to be filled)
* item 3 is of type 'password' and contains 1 subitem (I.e.: 1 password field to be filled)

The first item contains:
* Server Name: name of the server hosting the database. By default, it's simply 'localhost'.
* Database Name: name of the database as you will see it in phpMyAdmin. By default, it will be 'phpservermon'.

The second item contains:
* Account: the name of an Administrator account to be used to create the database. By default, it's 'root'.

The third item contains:
* Password: the password of the Administrator account here above.

`{
  "step_title": "Database Information",
  "invalid_next_disabled": "False",
  "items": [
    {
      "type": "textfield",
      "desc": "Enter Database Server Information",
      "subitems": [
        {
          "key": "pkgwizard_server_name",
          "desc": "Server Name",
          "defaultValue": "localhost"
        },
        {
          "key": "pkgwizard_db_Name",
          "desc": "Database Name",
          "defaultValue": "phpservermon"
        }
      ]
    },
    {
      "type": "textfield",
      "desc": "Enter Database Administrator account",
      "subitems": [
        {
          "defaultValue": "root",
          "key": "pkgwizard_admin_account",
          "desc": "Account"
        }
      ]
    },
    {
      "type": "password",
      "desc": "Enter Database Administrator password",
      "subitems": [
        {
          "key": "pkgwizard_admin_password",
          "desc": "Password"
        }
      ]
    }
  ]
}`

Step 2: collect information to configure php Server Monitor

<To de done>

Notice. For some reasons, with my current version of DSM, I may not have several 'password' fields in the wizard. E.g.: If I do have two password, the second one takes the same value as the first one ?!

## Creation of the installation scripts

<To de done>

# Illustration

![Php Server Monitor on DSM 6.x](https://i.imgur.com/tDQYsYR.png)

![Php Server Monitor status](https://i.imgur.com/SXttNEa.png)

![Php Server Monitor Wizard db admin](https://i.imgur.com/cHP2ZbS.png)

![Php Server Monitor Wizard db owner](https://i.imgur.com/iqb9cXX.png)