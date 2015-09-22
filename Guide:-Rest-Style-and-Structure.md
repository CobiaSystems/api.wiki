# Authentication Guide

## Rest Methods
The REST methods have almost the same response: a JSON encapsulated object consisting of the following properties:
* Status: This is an integer which show the “status” of the response. If it is 1, then the request resulted in a successful response; otherwise there is an error, which is displayed in the Message property.
* Message: The textual feedback of the response. If the Status is 1, then the Message is not important; but if the Status is non 1, then the service consumer must interpret the Message to take the necessary actions. For example, to get the details of a particular lead of a client, the /rest/admin/lead/get_lead end point is used and if the requested lead does not belong to the active client, the JSON response would be as follows:
`{"Status":0,"Message":"Invalid Lead","Data":""}`

If the request method is not used properly (for example, if GET method is used instead of the POST method), the Message text would be "Invalid Request"
Data: The Data property references the object (in case of just one result like the get_lead method above) or an array of objects (for multiple results like get_leads method).
