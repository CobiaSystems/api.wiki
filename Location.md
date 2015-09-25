#Location
The `Location` resource is used for discovering ID reservations inside Cobia for different types of locational data.

State
---
Get a list of all states, US is the current recommended parameter, which is passed the ID 234

###Parameters
Name | Type | Description
-----|------|--------------
`country_id`|`integer`|`Which country ID to get states for`

###Request Example
```
curl 'http://cobiasystems.com/rest/public/location/state' --data 'country_id=234' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Here is a list of all states",
   "Data":[  
      {  
         "id":"1002",
         "state":"Alabama"
      },
      {  
         "id":"1001",
         "state":"Alaska"
      },
      {  
         "id":"1004",
         "state":"Arizona"
      },
      {  
         "id":"1003",
         "state":"Arkansas"
      }
     <and so forth>
   ]
}
```



City
---
Get a list of all cities with provided state

###Parameters

Name | Type | Description
-----|------|--------------
`state_id`|`integer`|`Which state ID to get cites for`

###Request Example
```
curl 'http://cobiasystems.com/rest/public/location/state' --data 'state_id=1048' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Here is a list of all cities",
   "Data":[  
      {  
         "id":"1043344",
         "city":"Aberdeen"
      },
      {  
         "id":"1043901",
         "city":"Acme"
      },
      {  
         "id":"1043853",
         "city":"Addy"
      },
      <and so forth..>
   ]
}
```



