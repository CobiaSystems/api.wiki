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