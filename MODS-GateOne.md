# Description

This is a repackaging of [Gate One](https://synocommunity.com/package/gateone) for Synology created with '[Mods Packager](https://github.com/vletroye/Mods)'.

The official Package of Gate One doesn't work anymore with DSM 6 as you can read if you google on "Synology", "GateOne". So, I did use information found on the web to make a new version which runs fine on DSM 6.x and which opens in a DSM iFrame instead of opening in a new window. Obviously, it's still possible to access it on its own administration port!

# Notice

The fix is provided by [Arnoxit](https://github.com/arnoxit) and [Daniele Segato](https://github.com/danielesegato)
See [Here](https://github.com/liftoff/GateOne/issues/588) and [Here](https://github.com/SynoCommunity/spksrc/issues/2340).

Embedding Gate One in a DSM iFrame doesn't work out of the box. I had to open a page which does a redirection to the administration url. If it does not run successfully the first time you open it windowed, use the context menu "Open in new window" and log in. Later, opening it windowed should work (I still don't know why this happened to me).

# Making of

The following changes have been done in the "start-stop-status" file, under /scripts:

In the method start_daemon (), the copy of the certificate is replaced by:

> cp /usr/syno/etc/certificate/system/default/cert.pem /usr/syno/etc/certificate/system/default/privkey.pem ${INSTALL_DIR}/ssl/

In both start_daemon () and stop_daemon (), "su ${USER}" is changed into "sudo -u ${USER} sh"

start_daemon():
```bash
sudo -u ${USER} sh -c "PATH=${PATH} nohup ${PYTHON} ${GATEONE} --settings_dir=${SETTINGS_DIR} > ${INSTALL_DIR}/var/gateone_startup.log &"
```

stop_daemon():
```bash
sudo -u ${USER} sh -c "PATH=${PATH} ${PYTHON} ${GATEONE} --kill --settings_dir=${SETTINGS_DIR}"
```

To open Gate One in a DSM iFrame, it was not sufficient to make the item "embedded" (legacy). I had to call a php page which redirects to the actual administration url. But to not depend on the WebStation and the package Init_3rdparty, I did also create a cgi script as illustrated in the package [MODS HelloWorld CGI](https://github.com/vletroye/SynoPackages/wiki/MODS-HelloWorld-CGI)

Both (index.cgi and index.php) are stored in the folder /package/app/ and, INFO's field 'dsmuidir' being "app", the item opened by the Package is /webman/3rdparty/MODS_GateOne/index.cgi

index.cgi is like this:

```bash
#!/bin/sh

# Set redirect_status to 1 to get php cgi working.
REDIRECT_STATUS=1 export REDIRECT_STATUS

# Strip web base from SCRIPT_URL, concat it to parent directory
# and apply realpath to construct absolute path to requested script.
SCRIPT_FILENAME=$(pwd)/index.php export SCRIPT_FILENAME

if command -v php56-cgi > /dev/null 2>&1; then
  CALL=$(which php56-cgi)
else
  if command -v php70-cgi > /dev/null 2>&1; then
    CALL=$(which php70-cgi)
  else
    if command -v php-cgi > /dev/null 2>&1; then
      CALL=$(which php-cgi)
    fi
  fi
fi
CALL="$CALL -d open_basedir=none $SCRIPT_FILENAME 2>&1"
eval "$CALL"
```

and index.php is like this:

```php
<?php
echo "<meta http-equiv='refresh' content='0; url=https://".$_SERVER['SERVER_NAME'].":8271/' />";
?>
```

# Illustration

![Gate One on DSM 6.x](https://i.imgur.com/Gh5vUuH.png)

![Gate One executing shell commands](https://i.imgur.com/Yd8OZrt.png)