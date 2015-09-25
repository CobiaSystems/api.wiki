#Campaign
The `Campaign` resource is used for managing social network connections of a given profile.

Get Current Campaigns
---
Get a list of all currently running campaigns

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/campaign/get_current_campaigns' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Here are the campaigns",
   "Data":[  
      {  
         "id":"4417",
         "name":"Linkedin Campaign for CEO & Presidents",
         "group_id":"0",
         "title":null,
         "content":null,
         "link":null,
         "address":null,
         "address_continued":null,
         "city_id":null,
         "state_id":null,
         "country_id":null,
         "zip":null,
         "age_min":null,
         "age_max":null,
         "start_date":"2015-05-02 21:49:00",
         "end_date":"2016-07-30 21:49:00",
         "is_custom":"1",
         "create_date":"2015-05-02 21:52:15",
         "radius":null,
         "is_indefinite":"0",
         "coverage":"0",
         "lat":null,
         "lng":null,
         "next_analytics_crawl_date":null,
         "quota_count":"25",
         "quota_reset_time":null,
         "status":"0",
         "page_id":null,
         "daily_bid":null,
         "total_bid":null,
         "impressions":null,
         "engagement":null,
         "tweet_id":null,
         "card_headline":null,
         "card_content":null,
         "card_link":null,
         "card_image_id":null,
         "card_cta":null,
         "gender":null,
         "language":null,
         "connect_id":null,
         "twitter_campaign_id":null,
         "campaign_edit":"0",
         "card_edit":"0",
         "video_id":null,
         "retail_id":"3",
         "campaign_id":"4417",
         "hash":"9f404230b377d4db026c58537aa112233",
         "campaign_status":"0",
         "card_image_url":"",
         "keywords":[  

         ]
      }
   ]
}
```