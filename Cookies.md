#### mh_SetCookie()

mh_SetCookie( cName, cValue, nSecs, cPath, cDomain, lHttps, lOnlyHttp ) 

cName ➜Name cookie

cValue ➜ Value of cookie as string

nSecs ➜ Maximum time of use. Time in seconds. 

cDomain ➜ Domain of cookie

lHttps ➜ Not yet

lOnlyHttp ➜ Not yet

```Harbour
mh_SetCookie( 'MyCookieName', 'This cookie was created at ' + Time() +'. Only lives 60 seconds...', 60 )
```
Server create and send cookie to navigator.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/mh_setcookie.prg) |
[**Demo**](http://mod-harbour.com/samples/mh_setcookie.prg)

#
#### mh_GetCookies()

```Harbour
mh_GetCookies() ➜ hCookies   
```
Returns the cookies as a hash.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/mh_getcookie.prg) |
[**Demo**](http://mod-harbour.com/samples/mh_setcookie.prg)
