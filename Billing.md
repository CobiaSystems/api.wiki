#Billing
The `Billing` resource contains billing actions.

Get Purchase Profiles
---
Get profiles of past purchases.

> Requires a [Consumer Secret](https://github.com/CobiaSystems/api/wiki/Guide:-Obtaining-A-Consumer-Key-And-Secret)

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/billing/get_purchase_profiles' -X POST -H 'authorization: YourConsumerSecret'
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

Get Purchase History
---
Get history of past purchases.

> Requires a Cobia Token

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/admin/billing/get_purchase_history' -X POST -H 'authorization: YourConsumerSecret'
```

###Response Example

```
{  
   "Status":1,
   "Message":"Successfully retrieved Purchase history",
   "Data":[  
      {  
         "id":"1",
         "name":"Whatever",
         "type":"1",
         "product_id":"1",
         "credit":"0",
         "user_id":"6",
         "retail_id":"62",
         "authnet_payment_profile_id":"0",
         "payment_profile_id":"0",
         "campaign_id":null,
         "amount":"$10.00",
         "transaction_id":"0",
         "status":"2",
         "authnet_status":null,
         "authnet_status_message":null,
         "create_date":"2015-09-18 15:34:43",
         "retail_name":"My Fancy Profile",
         "payment_profile_name":null,
         "retailName":"My Fancy Profile"
      }
   ]
}
```