#Category
The `Category` resource contains category actions.

Get Categories
---
Get a list of all possible categories.

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/public/category/get_categories' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example
```
{  
   "Status":1,
   "Message":"Successfully retrieved categories",
   "Data":[  
      {  
         "id":"2",
         "name":"Auto Accessories",
         "parent_id":"1",
         "parent_category":"Automotive"
      },
      {  
         "id":"3",
         "name":"Auto Dealers &mdash; New",
         "parent_id":"1",
         "parent_category":"Automotive"
      }
   ]
}
```