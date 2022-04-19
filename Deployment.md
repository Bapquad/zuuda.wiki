> *In this guide show you how to deploy your project to two primary server as Nginx and Apache server software.*

### Within Apache server
In the root folder let's make sure the *.htaccess* file contains the following content.
```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
# Rewrite all other URLs to index.php/URL
RewriteRule ^(.*)$ index.php?url=\/$1 [PT,L]
</IfModule>
<IfModule !mod_rewrite.c>
    ErrorDocument 404 index.php
</IfModule>
```
### Within Nginx server
If you using the nginx server, the following directory in your root folder, it directs all the request into the *index.php*.
```
location / {
    try_files $uri $uri/ /index.php?url=$query_string;
}
```
In the Zuuda PHP Framework, the URL is pretty automatically.