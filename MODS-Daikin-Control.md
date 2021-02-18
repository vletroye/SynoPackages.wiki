## Description

This is a packaging of [Daikin Control](https://github.com/vletroye/daikin-control) for Synology created with '[Mods Packager](https://github.com/vletroye/Mods)'.

## Sources

Find the source code [here](https://github.com/vletroye/SynoPackages/tree/master/MODS%20Daikin%20Control)

## Notice

This package embeds Daikin Control in a DSM iFrame. 

It does not depend on the WebStation as using the trick explained in the package [MODS Sample Basic CGI](https://github.com/vletroye/SynoPackages/wiki/MODS-Sample---Basic-CGI).

## Making of

I am added a page to search for all devices on the same network as the Synology. It is simply based on the page used by [phpMyHue](http://fredbardin.github.io/phpMyHue/) to search for Philips Hue Bridge.

## Illustration



## Known issues

* I still have to a a Form to edit the name of each found device.
* When running embedded in DSM, there are frequent connection failures with the devices. 
* For the same reason probably, some devices are not detected when searching the subnetwork.
* The page is not compact enough to display several devices onto the screen.