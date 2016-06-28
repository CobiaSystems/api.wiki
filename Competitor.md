#Competitor
The `Competitor` resource is used for managing competitors of a given profile. This fuels the [Premium](https://github.com/CobiaSystems/api/wiki/Premium) resource with competitors to research.

Add
---
Add a competitor to the current profile

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
Name | Type | Description
-----|------|--------------
`users`|`Array`|Array of users to add

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/competitor/add' --data 'users=' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```

```

Get Competitors
---
Get a list of competitors for the current profile

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
limit (optional) - How many results per page, default: 10
page (optional) - which page, default: 1

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/competitor/get_competitors' --data 'limit=10&page=1' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Competitors",
   "Data":[  
      {  
         "id":"554",
         "follow_count":"40",
         "user_name":"Mandakhnaran Khuder",
         "user_screen_name":"khuderm",
         "network_type":"2",
         "create_date":"2015-09-16 13:31:40"
      }
   ]
}
```






Delete
---
Delete a competitor from current profile

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
competitor_id - id of competitor to remove

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/competitor/delete' --data 'competitor_id=12345' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Success",
   "Data": []
}
```