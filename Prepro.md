#### mh_LoadHrb()

mh_LoadHrb( cHrbFile )

```Harbour
mh_LoadHrb( 'myfuncs.hrb' ) 
```
Load an hrb file with functions that can later be executed in your code. Is a way to add functionality to your projects similar to the concept of plugins.

We have to execute this function inside the macro tags {% ... %} . This makes the mod execute the load before executing the code

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/pluggin.prg) |
[**Demo**](http://mod-harbour.com/samples/pluggin.prg)
#