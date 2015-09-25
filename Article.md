#Article
The `Article` resource contains article-related actions


Get Articles
---
Get a list of articles

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/article/get_articles' --data 'article_id=123' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Successfully retrieved Purchase Profiles",
   "Data":[  
      {  
         "id":"2",
         "name":"Credit",
         "card_digits":"XXXX1234",
         "card_type":"1",
         "customer_profile_id":"0",
         "user_id":"6",
         "retail_id":"62",
         "status":"1",
         "create_date":"2015-09-18 15:06:22"
      },
      {  
         "id":"1",
         "name":"Subscription",
         "card_digits":"XXXX4567",
         "card_type":"1",
         "customer_profile_id":"0",
         "user_id":"6",
         "retail_id":"62",
         "status":"1",
         "create_date":"2015-09-18 15:06:22"
      }
   ]
}
```