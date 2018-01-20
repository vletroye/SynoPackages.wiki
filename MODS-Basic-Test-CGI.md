# Description

This is a Basic Package for Synology created with '[Mods Packager](https://github.com/vletroye/Mods)'.
It illustrates how to add run a php page to be displayed in a DMS'iFrame **without any dependency on the Package Init_3rdparty**.

It's based on a post of [Rob Van Aarle](http://www.robvanaarle.com/blog/2014/08/embedded-php-app-without-dependencies-for-synology-nas/): the idea is to use php-cgi to execute the php page instead of php-fpm. 

It contains one url:
* Hello World CGI: this is a call to the helloworld.cgi script which executes the helloworld.php page. That's the basics of Rob's idea. It works fine on DSM 6.1

# Notice

Rob has a most advanced idea: to redirect calls to any php page to a single central cgi. Doing so, there is no need to write one cgi per php page and use those cgi in the hyperlinks. I did illustrate that idea in the package [https://github.com/vletroye/SynoPackages/wiki/MODS-Advanced-Test-CGI](MODS Advanced Test CGI).

# Making of

The package is contains one "WebApp" item pointing at the script helloworld.cgi here under

```bash
#!/bin/sh

# Set redirect_status to 1 to get php cgi working.
REDIRECT_STATUS=1 export REDIRECT_STATUS

# Strip web base from SCRIPT_URL, concat it to parent directory
# and apply realpath to construct absolute path to requested script.
SCRIPT_FILENAME=$(pwd)/helloworld.php export SCRIPT_FILENAME
echo `date` $SCRIPT_FILENAME >> /var/log/MODS_BasciTestCGI
echo `date` "helloworld.cgi called" >> /var/log/MODS_BasciTestCGI
/usr/local/bin/php56-cgi -d open_basedir=none $SCRIPT_FILENAME 2>&1
```

This cgi script is logging each call to itself in a log file and execute next the page helloworld.php.

In order to give access to the log file, the package also includes a custom start-stop-script 

```bash
#!/bin/sh
case $1 in
  start)
    exit 0
    ;;
  stop)
    exit 0
    ;;
  status)
    exit 0
    ;;
  log)
    echo /var/log/MODS_BasciTestCGI
    exit 0
    ;;
esac
exit 0
```

# Illustration

![php page executed by php-cgi](https://i.imgur.com/TidqPbz.png)