#Lead
The `Lead` resource is used for fetched processed leads for a specific retail.

Get Leads
---
Get a list of all current leads. Leads are seeded via the [Keyword](https://github.com/CobiaSystems/api/wiki/Keyword) resource.

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
Name | Type | Description
-----|------|--------------
`limit`|`integer`|How many leads per page, default: 10, maximum: 200
`page`|`integer`|Which page offset to display, default: 1
`type`|`integer`|Which types of leads to result, default: 2

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/lead/get_leads' --data 'limit=10&page=1&type=2' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Leads",
   "Data":{  
      "leads":[  
         {  
            "id":"1409533",
            "parent_id":null,
            "retail_id":"1",
            "lead_id":"595441865450655744",
            "user_id":"13319642",
            "keyword_id":"31927",
            "type":"2",
            "status":"0",
            "liked":"0",
            "followed":"0",
            "action":"0",
            "date_create":"2015-05-04 21:20:47",
            "lead_type":"2",
            "pay_tier":"5",
            "keyword":"programmer",
            "text":"No more \"programmer encouragement specialist\" companions for geeks working at Alibaba: http:\/\/t.co\/Y6BFjB3EA2",
            "tweet_date":"2015-05-04 21:16:18",
            "attitude":null,
            "user_name":"Eduard Koller",
            "user_screen_name":"eduardk",
            "profile_image_url":"http:\/\/pbs.twimg.com\/profile_images\/583381978101071872\/SLksNmO4_normal.jpg"
         }
      ]
   }
}
```