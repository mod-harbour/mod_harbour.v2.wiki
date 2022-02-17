#### mh_PathUrl()
```Harbour
mh_PathUrl() ➜ cUrl
```
Return path relative from url htdocs.


[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/misc.prg) |
[**Demo**](http://mod-harbour.com/samples/misc.prg)

#
#### mh_PathBase()
```Harbour
mh_PathBase() ➜ cPathBase
```
Return path base from url.


[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/misc.prg) |
[**Demo**](http://mod-harbour.com/samples/misc.prg)

#
#### mh_GetUri()
```Harbour
mh_GetUri() ➜ cUrl
```
Return uri.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/misc.prg) |
[**Demo**](http://mod-harbour.com/samples/misc.prg)

#
#### mh_ObjToChar()
```Harbour
mh_ObjToChar( o ) ➜ cObject
```
Return object as string.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/values.prg) |
[**Demo**](http://mod-harbour.com/samples/values.prg)

#
#### mh_ValToChar()
```Harbour
mh_ValToChar( uValue ) ➜ cValue
```
Return any value as string.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/values.prg) |
[**Demo**](http://mod-harbour.com/samples/values.prg)

#
#### mh_ModBuildDate()
```Harbour
mh_ModBuildDate( uValue ) ➜ cDate
```
Return date of mod compilation as string.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/misc.prg) |
[**Demo**](http://mod-harbour.com/samples/misc.prg)

#
#### mh_ModName()
```Harbour
mh_ModName() ➜ cModName
```
Return mod name as string.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/misc.prg) |
[**Demo**](http://mod-harbour.com/samples/misc.prg)

#
#### mh_ModVersion()
```Harbour
mh_ModVersion() ➜ cModVersion
```
Return mod version as string.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/misc.prg) |
[**Demo**](http://mod-harbour.com/samples/misc.prg)

#
#### mh_LoadFile()
```Harbour
mh_LoadFile( cFile ) 
```
Load file to source code. Only load one time the same file, avoiding redefinitions. Files are relative to prg path

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/loadfile.prg) |
[**Demo**](http://mod-harbour.com/samples/loadfile.prg)

#
#### mh_Include()
```Harbour
mh_Include( cFile ) 
```
Similar to mh_LoadFile(), but files are relative to htdocs path

#