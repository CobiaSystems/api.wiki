#Account
The `Account` resource contains account-related actions, such as logging in, resetting your password, or creating an account. 

Me
---
Get information about current account.

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.lc/rest/admin/account/me' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Logged in as Test User",
   "Data":{  
      "id":"5",
      "email":"test@email.com",
      "first_name":"Test",
      "last_name":"User",
      "phone":"1231231234",
      "create_date":"2014-11-09 23:42:40"
   }
}
```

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
curl 'http://cobiasystems.com/rest/public/account/login_basic' --data 'email=email%40cobiasystems.com&password=apasswordhere' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Successfully logged in user",
   "Data":"586d769725a7bfca5e052b82bbcfc276"
}
```