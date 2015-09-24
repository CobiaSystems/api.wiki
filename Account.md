#Account
The `Account` resource contains account-related actions, such as logging in, resetting your password, or creating an account. 

Login Basic
---
Request a Cobia Token for authenticated future requests.

> Note: A successful request to this REST method will return a cookie session containing a reference to the token, making the requirement to pass a cobia token as a parameter optional if your client retains cookie data.

###Parameters
Name | Type | Description
-----|------|--------------
`email`|`string`|Email to log in with. Requires @ and . (standard email requirements)
`password`|`string`|Password to log in with.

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