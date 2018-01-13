# Description

This is a repackaging of [GateOne](https://synocommunity.com/package/gateone) for Synology created with '[Mods Packager](https://github.com/vletroye/Mods)'.
The official Package of GateOne doesn't work anymore with DSM 6 as you can read if you google on "Synology", "GateOne"

# Notice

The fix is provided by [Arnoxit](https://github.com/arnoxit) and [Daniele Segato](https://github.com/danielesegato)

Daniele found the following error in the log /usr/local/gateone/var/gateone_startup.log:

> /usr/local/gateone/env/bin/python: can't open file '/usr/local/gateone/env/bin/gateone': [Errno 2] No such file or directory

Arnoxit highlighted the need to read the certificate from their new location...

# Making of

The following changes have been done in the "start-stop" Script :

In the method start_daemon (), replace the copy of the certificate by:

> cp /usr/syno/etc/certificate/system/default/cert.pem /usr/syno/etc/certificate/system/default/privkey.pem ${INSTALL_DIR}/ssl/

In both start_daemon () and stop_daemon (), change "su ${USER}" into "sudo -u ${USER} sh"

start_daemon():
> sudo -u ${USER} sh -c "PATH=${PATH} nohup ${PYTHON} ${GATEONE} --settings_dir=${SETTINGS_DIR} > ${INSTALL_DIR}/var/gateone_startup.log &"

stop_daemon():
> sudo -u ${USER} sh -c "PATH=${PATH} ${PYTHON} ${GATEONE} --kill --settings_dir=${SETTINGS_DIR}"

# Illustration

