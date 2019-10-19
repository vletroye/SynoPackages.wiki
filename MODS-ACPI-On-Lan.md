# Description

This is packaging of a web application I have made to list all devices on my LAN and wake up, shutdown, restart or set them in sleep or standby mode.

# Notice

Shutdown, restart, sleep and standby mode are only supported by Windows and require a service to be installed.

# Making of

ACPI On Lan is looking first for Local Synology Ethernet connections: ovs_bond0, ovs_bond1, ovs_eth0, ovs_eth1, eth1, eth2, eth3 or eth4. For each Ethernet connections found, ACPI On Lan fetches the MAC address, the IP and the IP Mask using 'ifconfig'.

Next, looking into the Arp table, ACPI On Lan list all known devices, retrieve the MAC address and the latest known IP.

For each device, if a hostname cannot be found using 'nmblookup', ACPI On Lan will try to get the Vendor name using the service [https://api.macvendors.com](https://api.macvendors.com). For that, during the installation of the package, you must configure a free token obtained on [https://app.macvendors.com](https://app.macvendors.com).

To "Wake Up" a device, ACPI On Lan sends a "Magic Packet" created as explained [here](https://stackoverflow.com/questions/6055293/wake-on-lan-script-that-works).

# Illustration

![ACPI On Lan](https://i.imgur.com/oztDSMT.png)


# Prerequisites

Php 7.3 must be installed

InetUtils must also be installed. I am indeed using scripts described [here](http://www.beatificabytes.be/synology-how-to-get-mac-address-from-ip-address-and-vice-versa/).

InetUtils can be installed on Synology using opkg (See [here](http://www.beatificabytes.be/use-opkg-instead-of-ipkg-on-synology/) to install opkg) : opkg install inetutils
After installation, reboot the Synology.

# Known issues

If you get a message like "Initialization failed" when running Acpi-On-Lan for the first time, reopen it.
