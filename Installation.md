#### Where can i download the binaries ?

* You can download the binaries from... 


#### Apache configuration

Add these lines at the bottom of httpd.conf
```php
<FilesMatch "\.(prg|hrb)$">
    SetHandler harbour
</FilesMatch>
```

* Windows
```php
LoadModule mod_harbourV2_module modules/mod_harbour.v2.so
MH_LIBRARY c:\\xampp\htdocs\\libmhapache.dll
MH_NVMS 10
```
>We will place libmhapache.dll in the apache htdocs folder. In this example it is placed in a xampp htdocs folder.

* Linux 
```php
LoadModule mod_harbourV2_module /usr/lib/apache2/modules/mod_harbour.v2.so
MH_LIBRARY /var/www/html/libmhapache.so
MH_NVMS 10
```


