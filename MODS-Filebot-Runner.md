## Description

This is a packaging of a shell script used to run the task 1 of Filebot (/usr/local/filebot-node/task 1)

## Sources

Find the source code [here](https://github.com/vletroye/SynoPackages/tree/master/MODS%20Filebot%20Runner)

## Notice

It does not depend on the WebStation (via the "init 3rdparty" package) as using the trick explained in the package [MODS Sample Basic CGI](https://github.com/vletroye/SynoPackages/wiki/MODS-Sample---Basic-CGI).

## Making of

This Package is configured to display the output of the shell script in a DSM window.
The script simply execute /usr/local/filebot-node/task 1

## Illustration

![FileBot Task Runner](https://i.imgur.com/gAeod3C.png)

## Known issues

* FileBot takes some time to start. So, you have to wait quite some long seconds before getting some output displayed in the window.
* The script is run as 'root' which is not the best option for FileBot