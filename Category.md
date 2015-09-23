#Category
The `Category` resource contains category actions.

Get Categories
---
Get a list of all possible categories.

###Parameters
None

###Request Example
```
curl 'http://cobiasystems.com/rest/public/category/get_categories'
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
      },
      {  
         "id":"4",
         "name":"Auto Dealers &mdash; Used",
         "parent_id":"1",
         "parent_category":"Automotive"
      },
      {  
         "id":"5",
         "name":"Detail &amp; Carwash",
         "parent_id":"1",
         "parent_category":"Automotive"
      },
      {  
         "id":"6",
         "name":"Gas Stations",
         "parent_id":"1",
         "parent_category":"Automotive"
      },
      {  
         "id":"7",
         "name":"Motorcycle Sales &amp; Repair",
         "parent_id":"1",
         "parent_category":"Automotive"
      },
      {  
         "id":"8",
         "name":"Rental &amp; Leasing",
         "parent_id":"1",
         "parent_category":"Automotive"
      },
      {  
         "id":"9",
         "name":"Service, Repair &amp; Parts",
         "parent_id":"1",
         "parent_category":"Automotive"
      },
      {  
         "id":"10",
         "name":"Towing",
         "parent_id":"1",
         "parent_category":"Automotive"
      },
      {  
         "id":"12",
         "name":"Consultants",
         "parent_id":"11",
         "parent_category":"Business Support &amp; Supplies"
      },
      {  
         "id":"13",
         "name":"Employment Agency",
         "parent_id":"11",
         "parent_category":"Business Support &amp; Supplies"
      },
      {  
         "id":"14",
         "name":"Marketing &amp; Communications",
         "parent_id":"11",
         "parent_category":"Business Support &amp; Supplies"
      },
      {  
         "id":"15",
         "name":"Office Supplies",
         "parent_id":"11",
         "parent_category":"Business Support &amp; Supplies"
      },
      {  
         "id":"16",
         "name":"Printing &amp; Publishing",
         "parent_id":"11",
         "parent_category":"Business Support &amp; Supplies"
      },
      {  
         "id":"18",
         "name":"Computer Programming &amp; Support",
         "parent_id":"17",
         "parent_category":"Computers &amp; Electronics"
      },
      {  
         "id":"19",
         "name":"Consumer Electronics &amp; Accessories",
         "parent_id":"17",
         "parent_category":"Computers &amp; Electronics"
      },
      {  
         "id":"21",
         "name":"Architects, Landscape Architects, Engineers &amp; Surveyors",
         "parent_id":"20",
         "parent_category":"Construction &amp; Contractors"
      },
      {  
         "id":"22",
         "name":"Blasting &amp; Demolition",
         "parent_id":"20",
         "parent_category":"Construction &amp; Contractors"
      },
      {  
         "id":"23",
         "name":"Building Materials &amp; Supplies",
         "parent_id":"20",
         "parent_category":"Construction &amp; Contractors"
      }
   ]
}
```