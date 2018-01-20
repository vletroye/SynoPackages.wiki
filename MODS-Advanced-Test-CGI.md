# Description

This is a Basic Package for Synology created with '[Mods Packager](https://github.com/vletroye/Mods)'.
It illustrates how to add display a web application, based on php pages, in a DMS'iFrame **without any dependency on the Package Init_3rdparty**.

It's based on a post of [Rob Van Aarle](http://www.robvanaarle.com/blog/2014/08/embedded-php-app-without-dependencies-for-synology-nas/): the idea is to use php-cgi to execute all php page instead of php-fpm. For that purpose, Rob wrote a central cgi (a bash script) that handle all requests for any php page in the same folder. Redirecting all requests for php pages to that central cgi is made with an .htaccess file. The cgi script retrieves the name of the requested pages and executes them with php-cgi.

It contains one WebApp's:
* Hello World PHP: this is a call to helloword.php page. The call is (assumed to be) redirected to a router.cgi script which executes helloword.php. That's the most advanced idea of Rob. But it does not work so far on my DSM 6.1 :(

# Notice

I am waiting on some help to solve the issue with the htaccess. I did post my help request [https://serverfault.com/questions/892033/how-to-use-htaccess-in-a-non-open-basedir-path-of-synology-dsm-6-1](here).

**I found that htaccess is simply not working anymore as the default webserver used by DSM is now nginx. And nginw does not support htaccess :(**

I am trying to figure out how to use my own nginx's .conf file ti rewrite the urls or support running php in their own "root folder"...

# Making of

# Illustration
