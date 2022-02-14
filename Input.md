#### ap_Body()
```Harbour
ap_Body()
```
Returns the request body as a string.

#
#### ap_GetPairs()
```Harbour
ap_GetPairs()
```
Returns the request get as a hash.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/mh_getpairs.prg) |
[**Demo**](http://mod-harbour.com/samples/mh_getpairs.prg)

#
#### ap_PostPairs()
```Harbour
ap_PostPairs()
```
Returns the request post as a hash.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/mh_postpairs.prg) |
[**Demo**](http://mod-harbour.com/samples/post.prg)

#
#### ap_ContentType( cMimeType )
```Harbour
ap_SetContentType( "application/json" )
```
Prepare the header with a mime-type.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/json.prg) |
[**Demo**](http://mod-harbour.com/samples/json.prg)

#
#### ap_Args()
```Harbour
ap_Args()
```
Returns the request as a string.

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/mh_getpairs.prg) |
[**Demo**](http://mod-harbour.com/samples/mh_getpairs.prg)

#





#
AP_BODY					| +
AP_GETBODY              | - should not be used
AP_POSTPAIRS            | +
AP_GETPAIRS             | +
MH_WRITE                | - 
AP_SETCONTENTTYPE       | +
AP_ARGS                 | +
AP_ARGS_TO_TABLE        | ? pending to try
AP_PARSE_FROM_DATA      | ?