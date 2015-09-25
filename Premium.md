#Premium
Premium is a service that offers a more detailed insight about potential customers based on behaviors.

Get Premiums
---
Request a list of premium entries for currently selected retail.

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
Name | Type | Description
-----|------|--------------
`limit`|`integer`|`How many premium results to return. Default: 100, maximum: 100`
`page`|`integer`|`Which page to return. Default: 1.`
`getCount`|`integer`|`true or false, get the total count of results as a response. Default: true`

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/premium/get_premiums' --data 'limit=100&page=1&type=2&getCount=true' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Premium",
   "Data":{  
      "premiums":[  

      ],
      "users":[  

      ],
      "data":[  

      ]
   },
   "Count":"0"
}
```