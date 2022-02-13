#### ap_Rputs()
```Harbour
ap_Echo( [<explist>] )
```
Insert any expresion value in the output buffer.

_Example_
```Harbour
function main()

	local h := { 'username' => 'mary', 'passw' => 123 }
	
	ap_Echo( 1 )
	ap_Echo( 2 )
	ap_Echo( 3 )
	ap_Echo( 4 )
	ap_Echo( 5 )
	ap_Echo( ' ===> ' )
	
	?? time(), '<hr>'
	
	ap_Echo( h )
	
	ap_Echo( 'hi friend' )
	
	ap_Echo( 1234 )
	
	? 'Test1', 678, date(), .T., { 'aaa', 'bbb', 'ccc'}, { 'user' => 'kym', 'psw' => 123 }

	ap_Echo( '<br>', 'a', 1234 )		
	
retu nil 
```
_Demo_: http://mod-harbour.com/samples/ap_echo.prg

#
#### mh_Write() 
```Harbour
mh_Write( cString ) 

```
Insert a string expresion in the output buffer.

#
