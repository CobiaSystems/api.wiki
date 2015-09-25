#Connect
The `Connect` resource is used for managing social network connections of a given profile.

Get Connects
---
Get a list of all current connections

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/connect/get_connects' -X POST -H 'authorization: YourConsumerSecret'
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


Get Twitter Redirect
---
Required to create a redirect url for establishing a new twitter account.

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/connect/get_twitter_redirect' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```

```