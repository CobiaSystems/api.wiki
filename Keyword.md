#Keyword
The `Keyword` resource is used for managing social network keywords of a given profile.

Get Keyword Strings
---
Get a list of all keyword strings

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/keyword/get_keyword_strings' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Successfully retrieved keyword strings",
   "Data":[  
      "reachlocal",
      "hootsuite",
      "moz",
      "yelp",
      "yp",
      "sproutsocial"
   ]
}
```