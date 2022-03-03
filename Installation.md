#### Where can i download the binaries ?

* You can download mod_harbour.v2 with the latest updates( beta ) binaries from actions page( available for 90 days from build )... 
1. https://github.com/mod-harbour/mod_harbour.v2/actions

* You can download mod_harbour.v2 latest stable version from the release page... 
1. https://github.com/mod-harbour/mod_harbour.v2/releases/tag/v2.1.1
1. https://github.com/mod-harbour/mod_harbour.v2/releases/tag/v2.0


* You can download harbour binaries/dependencies to build mod_harbour.v2 from...
1. https://github.com/diegofazio/harbour_binaries/tree/master/Linux -> Linux
1. https://github.com/diegofazio/harbour_binaries/tree/master/Windows -> Windows( check hbssl contrib [fix](https://github.com/mod-harbour/mod_harbour.v2/blob/b1c4b6a3ca77de71ff2b1596a591118527a06abd/.github/workflows/mod_harbour.v2.1_win64.yml#L21) )

#### Apache configuration

Add these lines at the bottom of **httpd.conf**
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
We will place libmhapache.dll in the apache htdocs folder. In this example it is placed in a xampp htdocs folder.

* Linux 
```php
LoadModule mod_harbourV2_module /usr/lib/apache2/modules/mod_harbour.v2.so
MH_LIBRARY /var/www/html/libmhapache.so
MH_NVMS 10
```
Change these parameter in etc/apache2/mods-enabled/**mpm_event.conf** (**Only for Linux**)
```php
StartServers 1
```



