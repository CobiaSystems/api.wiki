#Retail
Retail represents a profile inside Cobia Systems. Many accounts may have access to one retail, and one account may have access to many retails.

List
---
Request a list of retails provided account has access to.


> Requires a [Cobia Token](https://github.com/CobiaSystems/api/wiki/Account#login-basic)

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/retail/list'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Here is a list of all retails",
   "Data":[  
      {  
         "id":"1",
         "name":"Mandakhnaran Khuder",
         "description":"Working on revolutionizing the internet at Cobia Systems Inc",
         "category":"18",
         "website":"khuderm.com",
         "address":"605 1st Ave",
         "address_continued":"Suite 200",
         "city":"1043424",
         "state":"1048",
         "postal_code":"98104",
         "country":"234",
         "phone":"7154565097",
         "lat":"47.604816",
         "lng":"-122.33057",
         "pay_tier":"5",
         "mile_radius":"30",
         "is_national":"0",
         "image_id":"614",
         "create_date":"2014-12-01 15:44:33",
         "status":"1"
      }
   ]
}
```