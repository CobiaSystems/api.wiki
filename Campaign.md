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

Add
---
Add a campaign.

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
There's two types of parameters requirements passed based on campaign type.

Campaign Type| Name | Type | Description
-----|-----|------|--------------
`Facebook`|`connect`|`integer`|Connection ID to do the campaign from. (See [Connect](https://github.com/CobiaSystems/api/wiki/Cpmmect) for how to obtain this). Only two types of connections are valid: 2 (FB_PAGE) and 6 (TWITTER).
`Facebook`|`<connect>_bid_type`|`integer`|Type of bid. There's two types: 1: Daily bid amount, 2: maximum bid amount
`Facebook`|`<connect>_bid`|`integer`|Bid amount
`Facebook`|`age_min`|`integer`|Minimum age of customers you wish to campaign to. Mininum: 12
`Facebook`|`age_max`|`integer`|Maximum age of customers you wish to campaign to. Maximum: 66
`Facebook`|`card_cta`|`integer`|Facebook Card Call to Action. Options are: 'SHOP_NOW' => 'Shop Now', 'BOOK_TRAVEL' => 'Book Now', 'OPEN_LINK' => 'Learn More', 'SIGN_UP' => `Facebook`'Sign Up', 'DOWNLOAD' => 'Download', 'WATCH_MORE' => 'Watch More', 'CONTACT_US' => 'Contact Us'
`Twitter`|`connect`|`integer`|Connection ID to do the campaign from. (See [Connect](https://github.com/CobiaSystems/api/wiki/Connect) for how to obtain this). Only two types of connections are valid: 2 (FB_PAGE) and 6 (TWITTER).
`Twitter`|`<connect>_bid_type`|`integer`|Type of bid. There's two types: 1: Daily bid amount, 2: maximum bid amount
`Twitter`|`<connect>_daily_bid`|`integer`|Bid amount per day
`Twitter`|`<connect>_total_bid`|`integer`|Bid amount total, this is how many credits will be spent before the campaign ends.
`Twitter`|`keywords`|`Array`|Keywords to target in twitter campaign
`Twitter`|`tw_card_cta`|`string`|Call-To-Action text for Twitter Campaigns. Options are: 0 => 'Read more', 1 => 'Shop now', 2 => 'View now', 3 => 'Visit now', 4 => 'Book now', 5 => 'Learn more', 6 => 'Play now', 7 => 'Bet now', 8 => 'Donate', 9 => 'Apply here', 10 => 'Quote here', 11 => 'Order now', 12 => 'Book tickets', 13 => 'Enroll now', 14 => 'Find a card', 15 => 'Get a quote', 16 => 'Get tickets', 17 => 'Locate a dealer', 18 => 'Order online', 19 => 'Preorder now', 20 => 'Schedule now', 21 => 'Sign up now', 22 => 'Subscribe', 23 => 'Register now'
`All`|`name`|`string`|Unique name to title this campaign
`All`|`headline`|`string`|Headline to display on card
`All`|`card_link`|`string`|URL to link the campaign to
`All`|`card_message`|`string`|Message to display on card.
`All`|`page_id`|`integer`|Landing page to link the campaign to
`All`|`card_image_id`|`integer`|Twitter Card Image ID. This is created via the [Gallery](https://github.com/CobiaSystems/api/wiki/Gallery) Resource.
`All`|`gender`|`integer`|Gender preference. Options are: 0 => 'Any Gender', 1 => 'Men Only', 2 => 'Women Only'
`All`|`language`|`integer`|Language preference. Options are: 0 =>'arabic', 1 =>'chinese', 2 =>'dutch', 3 =>'english', 4 =>'finnish', 5 =>'french', 6 =>'german', 7 =>'hindi', 8 =>'indonesian', 9 =>'italian', 10 =>'japanese', 11 =>'korean', 12 =>'norwegian', 13 =>'persian', 14 =>'polish', 15 =>'portugues', 16 =>'russian', 17 =>'spanish', 18 =>'swedish', 19 =>'thai', 20 =>'turkish'
`All`|`start_date`|`string`|When to start the campaign
`All`|`end_date`|`string`|When to end the campaign

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/campaign/add' -X POST -H 'authorization: YourConsumerSecret' --data 'name=Whatever&start_date=Thu+Oct+01+2015+13%3A17%3A11+GMT-0700+(PDT)&end_date=Sat+Oct+17+2015+13%3A17%3A16+GMT-0700+(PDT)&connect%5B%5D=177&card_message=figiugou&card_headline=yufiguigiu&card_content=Guy+with+a+trumpet&card_image_id=1735&fb_cta=&tw_cta=0&card_link=http%3A%2F%2Fgoogle.com&page_id=&gender=1&language%5B%5D=3&language%5B%5D=17&keyword%5B%5D=31926&age_min=&age_max=&177_daily_bid=2&177_total_bid=10'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Successfully created campaign 'Whatever'.",
   "Data":"",
   "isSubscribed":1
}
```