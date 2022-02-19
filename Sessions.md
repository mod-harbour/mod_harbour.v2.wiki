#### mh_SessionInit()
mh_SessionInit( cNamespace, nExpired )

cNamespace ➜ Optional parameter, default empty. You can define a space for all your variables. By default variables are stored in a non-namespaced location. It's interesting if you want to use more than one application and each one has its environment variables, for example mh_SessionInit( 'My_App_A' ). 

nExpired ➜ Optional parameter. Duration of a session. By default it has a value of 3600 seconds

```Harbour
mh_SessionInit()
```
Sessions are used in many languages and allow variables to be temporarily stored on the server and retrieved in another executed request.


[**Code example**](https://github.com/mod-harbour/mod_harbour.v2/blob/master/Samples/session.prg) |
[**Demo**](http://mod-harbour.com/samples/session.prg)

#