#### mh_View()

mh_View( cFile, ... )

```Harbour
mh_View( 'myfile.view', 'MyApp 1.0' ) ➜ cContent
```
Load contents file, and we can send parameters which will be replaced if they are found inside the tags {{ ... }}

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/view.prg) |
[**Demo**](http://mod-harbour.com/samples/view.prg)

#
#### mh_Css()

mh_Css( cFile )

```Harbourmh_Css( 'myfile.css'' ) ➜ cContent 
```
Returns it inside <style></style> tags

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/view_css.prg) |
[**Demo**](http://mod-harbour.com/samples/view_css.prg)

#
#### mh_Js()

mh_Js( cFile )

```Harbour
mh_Js( 'myfile.js' ) ➜ cContent 
```
Returns it inside <script></script> tags

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/view_js.prg) |
[**Demo**](http://mod-harbour.com/samples/view_js.prg)

#
#### .view Files
View files are like html files with hb prepro. We can send parameters via POST/GET which will be replaced if they are found inside the tags {{ ... }} and you can use the <?prg prepro too. 

Note: The {{ }} is preprocessed first. 

[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/testview1.view) |
[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/testview2.view) |
[**Demo**](http://mod-harbour.com/samples/testview1.view)

#
