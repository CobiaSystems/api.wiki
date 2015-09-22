#Account
Logging in to Cobia Systems requires an account to be made. An account represents the authenticated user's entity.

Login Basic
---
Request a Cobia Token for authenticated future requests.

> Note: Your session cookie will also store a reference to this token, making the requirement to pass a token as a parameter optional based on how you are providing data to future REST calls.

###Parameters
* email - Email to log in with
* password - Password to log in with

###Request Example
```
curl 'http://cobiasystems.com/rest/public/account/login_basic' --data 'email=email%40cobiasystems.com&password=apasswordhere'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Successfully logged in user",
   "Data":"586d769725a7bfca5e052b82bbcfc276"
}
```