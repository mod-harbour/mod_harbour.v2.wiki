#### mh_ErrorbBlock()
mh_ErroBlock( bError )

```Harbour
mh_ErroBlock( {|hError| MyError( hError ) } ) 
```
Set codeblock that jumps when an error is executed. The function will receive a hash parameter with different error information

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/error2.prg) |
[**Demo**](http://mod-harbour.com/samples/error2.prg)

#
#### mh_DoError()
mh_DoError( cDescription, cSystem )

```Harbour
mh_DoError( "Process can't be executed", "MyApp" ) 
```
Generate an error process

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/doerror.prg) |
[**Demo**](http://mod-harbour.com/samples/doerror.prg)

#
