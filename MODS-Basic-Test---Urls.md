# Description

This is a Basic Package created with 'Mods Packager' for Synology. 
It illustrates how to add shortcuts in DSM to simply open URLs like http://www.google.be 

It contains three icons:
* BeatificaBytes ext!: it opens my blog in a new browser window (SPK's type=url)
* BeatificaBytes ext!: it opens my blog in a DSM iFrame (SPK's type=legacy). Access to this icon can be granted per user via Control Panel > Privileges > Permission tab.
* Synology Forum: it opens Synology's Forum in a DSM iframe.

# Notice

* an Url may be opened in a DSM iframe only if you have **disabled** the option '_Improve security with HTTP Content Security Policy (CSP) header_' via the Control Panel > Security Tab.
* After granting access on an application (here an url), the user has to reload his DSM (CTRL-F5 in the browser) to see the new icon.
* this Package is flagged as a '_beta_'. It will only appear on my SSPKS server if you select the option 'Show Beta Packages'.
* Embedding an url, i.e. displaying a webpage in a DSM iframe, is not working for all websites. Also, it's quite slower than opening the webpage in a new window (i.E. in a Browser's tab), so please wait while the Browser is displaying "waiting for ..."

# Illustration

![Synology Forum in DSM iFrame](https://i.imgur.com/fYu63fM.png)

![Permission configuration on a URL](https://i.imgur.com/udMkCYl.png)



