These functions allow tracing different values of the program thus helping its debugging. We recommend windows users to use _d() which makes this task much easier. 

#### _d()
```Harbour
_d( 'Hello var', 1234, date(), { 'var1' => 123 }, {}, NIL ) 
```
Output console via DbWin32. Powerful to tracing values. Only for Windows version

#### _l()
```Harbour
_l( 'Hello var', 1234, date(), { 'var1' => 123 }, {}, NIL ) 
```
Output to file log. 

#### _w()
```Harbour
_w( 'Hello var', 1234, date(), { 'var1' => 123 }, {}, NIL ) 
```
Output to web screen formatted.

#


[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/trace.prg) |
[**Demo**](http://mod-harbour.com/samples/trace.prg)