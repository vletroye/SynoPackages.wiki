### Principle

By default, in order to run, Web Applications such as [WordPress](https://www.synology.com/en-global/dsm/packages/WordPress) must be deployed under the www folder (web root): _/\<volumex\>/web_. Next, they can be accessed via _http(s)://\<synology\>/\<package\>_.

But Packages being deployed under /var/packages/\<package\>/target (with a symbolic link under _/\<volumex\>/\\@appstore/\<package\>_), their php scripts may not be run by the default web server of Synology (apache or nginx). 

To be able to run websites outside the www folder, one used to need the [Package Init_3rdparty](https://www.cphub.net/?p=init3p) and the [Synology Web Station](https://www.synology.com/en-global/dsm/packages/WebStation) with apache or nginx. With those, the websites were accessible via _http(s)://\<synology\>:\<adminport\>/webman/3rdparty/\<package\>_.

Instead of using Init_3rdparty, I am using a trick: a CGI router based on an idea of [Rob Van Aarle](http://www.robvanaarle.com/blog/2014/08/embedded-php-app-without-dependencies-for-synology-nas/): the use of the command 'php-cgi' to execute all php pages instead of 'php-fpm'. To implement his idea, Rob wrote a **central CGI** (a bash script) that handles all requests to any php page in the same folder:
* To redirect all requests for a php to such a central cgi, Rob was using an .htaccess file when using apache. I was able to apply the same principle, with a config file, when using nginx (the default since DSM 6.x). 
* The cgi script retrieves the name of the requested pages and executes them with 'php-cgi'.

The only difference is that Init_3rdparty runs the php scripts as 'root', while the CGI router runs them as 'http', which is anyway preferred from a security Perspective. In addition, using a CGI router remove also the dependency on the Web Station!

* **In order to use a **central CGI** router with nginx**, a config file must be linked under the etc/conf/ folder of nginx, during installation (it's the config file going to route all calls to php scripts in the package folder to the CGI script). This requires root access. It was not an issue with DSM 6.x and older as Packages were installed as root per default. But since DSM 7.x, Packages are installed with their own technical account. Fortunately, there are workarounds (See [DSM CGI Router 7.x](DSM-CGI-Router-7.x))

* **There is no need to link a config file** under the nginx config folder if you are using one CGI router per php scripts to be called (See here under).

* **In order to use a CGI router with apache**, a .htaccess file must be made available. Notice that the default http backend server of Synology is nginx since DSM 6.x. So, theoretically, this flavor of the CGI router should not be used anymore (And to be honest, I didn't test it since a while).

***

### Simple version

If you don't run a complete website but only have a few php scripts, you can create a CGI script for each one (or one CGI script with a parameter).
Doing so, you don't need an .htaccess or a config file linked under the nginx config folder to route any call of a php page to your central CGI.

Ex.: to call a php script named helloworld.php, with php73, such a CGI script will look like this:

```bash
#!/bin/sh

# Set redirect_status to 1 to get php cgi working.
REDIRECT_STATUS=1 export REDIRECT_STATUS`

# Define the name of the php page to be executed
SCRIPT_FILENAME=$(pwd)/helloworld.php export SCRIPT_FILENAME

cmd=(/usr/local/bin/php73-cgi -c /usr/local/etc/php73/cli/php.ini -d open_basedir=none "$SCRIPT_FILENAME" "$SCRIPT_PARAMETERS")
"${cmd[@]}" 2>&1
```

You can fine tune this CGI depending on the php version installed on your Synology :
```bash
cmd56=(/usr/local/bin/php56-cgi -c /etc/php/php.ini -d open_basedir=none "$SCRIPT_FILENAME" "$SCRIPT_PARAMETERS" 2>&1)
cmd70=(/usr/local/bin/php70-cgi -c /usr/local/etc/php70/php.ini -d open_basedir=none "$SCRIPT_FILENAME" "$SCRIPT_PARAMETERS" 2>&1)
cmd73=(/usr/local/bin/php73-cgi -c /usr/local/etc/php73/cli/php.ini -d open_basedir=none "$SCRIPT_FILENAME" "$SCRIPT_PARAMETERS" 2>&1)
cmd74=(/usr/local/bin/php74-cgi -c /usr/local/etc/php74/cli/php.ini -d open_basedir=none "$SCRIPT_FILENAME" "$SCRIPT_PARAMETERS" 2>&1)
```

