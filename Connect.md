#Connect
The `Connect` resource is used for managing social network connections of a given profile.

List
---
Get a list of all current connections

> Requires a [Cobia Token](https://github.com/CobiaSystems/api/wiki/Account#login-basic)

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/connect/list'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Successfully retrieved active connections",
   "Data":[  
      {  
         "id":"176",
         "name":"Mandakhnaran Khuder",
         "type":"1",
         "email":null,
         "url":null,
         "username":"10152505660046134",
         "status":"0",
         "message":null,
         "is_automated":"1"
      }
   ]
}
```