
By default, Web Applications such as [WordPress](https://www.synology.com/en-global/dsm/packages/WordPress) must be deployed under the www folder (web root): _/\<volumex\>/web_. They can be accessed via _http(s)://\<synology\>/\<package\>_.
But Packages are deployed under /var/packages/\<package\>/target (with a symbolic link under _/\<volumex\>/\\@appstore/\<package\>_) where php scripts may not be run by default. Once authorized with Init_3rdparty or my CGI router trick, they are accessible via _http(s)://\<synology\>:\<adminport\>/webman/3rdparty/\<package\>_.

My CGI router is based on a post of [Rob Van Aarle](http://www.robvanaarle.com/blog/2014/08/embedded-php-app-without-dependencies-for-synology-nas/): the idea is to use the command 'php-cgi' to execute all php pages instead of 'php-fpm'. For that purpose, Rob wrote a central cgi (a bash script) that handles all requests to any php page in the same folder. Redirecting all requests for php pages to that central cgi is made with an .htaccess file when using apache or with a config file when using nginx (the default since DSM 6.x). The cgi script retrieves the name of the requested pages and executes them with 'php-cgi'.

In order to use my CGI router, the packages have to link a config file under the nginx etc/conf/ folder during installation. This requires root access. It was not an issue with DSM 6.x and older as Packages were installed as root per default. But since DSM 7.x, Packages are installed with their own technical account. Fortunately, there are workarounds:
* Either specify, in the package privilege file, an installation account granted sudo rights without password on the command ln and unlink.
* Or, during installation, execute the commands via SSH using an admin account.
