#Billing
The `Billing` resource contains billing actions.

Get Purchase Profiles
---
Get profiles of past purchases.

> Note: A successful request to this REST method will return a cookie session containing a reference to the token, making the requirement to pass a cobia token as a parameter optional if your client retains cookie data.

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