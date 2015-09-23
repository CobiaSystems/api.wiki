#Billing
The `Billing` resource contains billing actions.

Get Purchase Profiles
---
Get profiles of past purchases.

> Requires a Cobia Token

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/billing/get_purchase_profiles'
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