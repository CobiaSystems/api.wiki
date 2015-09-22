#Account

##Login Basic
Request a token from cobia for future requests.

###Parameters
* email - Email to log in with
* password - Password to log in with

###Request Example
```
curl 'http://cobiasystems.lc/rest/public/account/login_basic' -H 'Accept-Encoding: gzip, deflate' -H 'Content-Type: application/x-www-form-urlencoded; charset=UTF-8' -H 'Accept: application/json, text/javascript, */*; q=0.01' --data 'email=email%40cobiasystems.com&password=apasswordhere' --compressed
```

###Response Example
`{"Status":1,"Message":"Successfully logged in user","Data":"586d769725a7bfca5e052b82bbcfc276"}`