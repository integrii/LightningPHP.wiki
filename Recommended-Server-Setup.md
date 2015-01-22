## Overview
For best performance, it makes sense to use nginx and HHVM.  Nginx supports FastCGI out of the box and HHVM can natively listen for FastCGI Requests.  This requires no third party libraries or even for PHP to be installed on the machine.

## Installation
You will need to have nginx and HHVM functional on your Linux distribution of choice.  Instructions for installing HHVM are posted [here](http://docs.hhvm.com/manual/en/install.php).
## Nginx Config
The nginx configuration takes care of rewriting requests to pretty URLs as well as the FastCGI request forwarding.  Here is a great first nginx config to get you started.  Be sure to change the fastcgi_param line from /var/www/html to whatever path your application is hosted at. Also remember to update your fastcgi_pass line to whatever port your HHVM instance is running on.  These configs will set it as 9000 but you will need to update it if you prefer something else.
```
 server {
  root /var/www/html;
  index index.php;

   # Rewrite requests to pretty URLs
    location / {
        index  index.php index.html index.htm;
        try_files $uri $uri/ /index.php?/$request_uri;
    }

   # Rewrites requests for page locations to proper MVC requests
    location ~ \.php$ {
        try_files $uri =404;
        include /etc/nginx/fastcgi_params;
        fastcgi_pass  127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param  SCRIPT_FILENAME /var/www/html$fastcgi_script_name;
    }
}
```

## HHVM Config
Then after [installing HHVM](https://github.com/facebook/hhvm/wiki/Prebuilt%20Packages%20for%20HHVM) from the HHVM GitHub page, you may want to use a config like the following.  This assumes the directory /var/log/hhvm exists and is writable by whatever user HHVM is running as.  Additionally, you may want to disable access (and maybe error) logging before putting this into high speed production scenarios.
```
Server {
   Type=fastcgi
   Port=9000
}
StaticFile {
  FilesMatch {
    * {
      pattern = .*\.(dll|exe)
      headers {
        * = Content-Disposition: attachment
      }
    }
  }

  Extensions {
    css = text/css
    gif = image/gif
    html = text/html
    jpe = image/jpeg
    jpeg = image/jpeg
    jpg = image/jpeg
    png = image/png
    tif = image/tiff
    tiff = image/tiff
    txt = text/plain
  }
}
Log {

  Level = Error
  #Level = Verbose
  #MaxMessagesPerRequest = -1
  #NativeStackTrace = true
  #InjectedStackTrace = true
  AlwaysLogUnhandledExceptions = true
  RuntimeErrorReportingLevel = 8191
  UseLogFile = true
  UseSyslog = false
  File = /var/log/hhvm/error.log
  Access {
    * {
      File = /var/log/hhvm/access.log
      Format = %h %l %u % t \"%r\" %>s %b
    }
  }
}
```


## Apache Config

You can also set Apache to use pretty URLs.  You'll need to do two things:

- Edit your ``/etc/httpd/conf/httpd.conf`` file and change AllowOverride to ``All`` from ``None``.  Restart httpd: ``/etc/init.d/httpd restart``.
- Add the following .htaccess file to your webroot:

```
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php/$1 [L]
# These directories will be allowed direct access:
#RewriteCond %{REQUEST_URI} !^/(css|js|img)/
```