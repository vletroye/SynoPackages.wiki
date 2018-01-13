# Description

This is a Basic Package for Synology created with '[Mods Packager](https://github.com/vletroye/Mods)'.
It illustrates how to add run a php page to be displayed in a DMS'iFrame **without any dependency on the Package Init_3rdparty**.

It's based on a post of [Rob Van Aarle](http://www.robvanaarle.com/blog/2014/08/embedded-php-app-without-dependencies-for-synology-nas/): the idea is to use php-cgi to execute the php page instead of php-fpm. For that purpose, Rob wrote a cgi (a bash script) that handle all requests for a php page in the same folder. That redirection is made by an .htaccess file. the cgi script retrieves the name of the requested page and executes it with php-cgi.

It contains two WebApp's:
* Hello World CGI: this is a call to test.cgi script which executes a test.php page. That's the basics of Rob's idea. It works fine on DSM 6.1
* Hello World PHP: this is a call to helloword.php page. The call is (assumed to be) redirected to a router.cgi script which executes helloword.php. That's the final idea of Rob. But it does not work so far on my DSM 6/1 :(


# Notice

I am waiting on some help to solve the issue with the htaccess : https://serverfault.com/questions/892033/how-to-use-htaccess-in-a-non-open-basedir-path-of-synology-dsm-6-1

# Making of

# Illustration

