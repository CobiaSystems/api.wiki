#Profile
Profile represents a profile inside Cobia Systems. Many accounts may have access to one retail, and one account may have access to many retails.

Get Profiles
---
Request a list of profiles provided account has access to.


> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/profile/get_profiles' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Here is a list of all profiles",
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


Switch
---
Switch to a different profile.

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

> NOTICE: An alternative way to using profile switch is to append the header content 'profile_id: #' to specify which profile you wish to interact with.

###Parameters
Name | Type | Description
-----|------|--------------
`profile_id`|`integer`|`Profile ID to switch to`

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/profile/switch' --data 'profile_id=123' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example
```

```
Add
---
Add a new profile.
> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
* name - Name of Profile
* description - Description of Profile
* address - Physical address of Profile
* address_cont - Second line address of Profile
* state - ID of state, based on [Location](https://github.com/CobiaSystems/api/wiki/Location) Resource
* city - ID of city, based on [Location](https://github.com/CobiaSystems/api/wiki/Location) Resource
* country - ID of country, based on [Location](https://github.com/CobiaSystems/api/wiki/Location) Resource
* postal_code - ID of zip code
* phone - ID of phone, no dashes, only number values.

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/profile/add' --data 'name=Another+New+Profile&category=14&logo=C%3A%5Cfakepath%5Cburn-after-reading.jpg&description=Lorem+ipsum+dolar+sit+amet+vestibulum&website=http%3A%2F%2Fwhatever.com&address=55+Atari+Ave&address_continued=%231200&state=1048&city=1043424&country=234&postal_code=55231&phone=2065555555'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Successfully added profile Whatever",
   "Data":""
}
```


