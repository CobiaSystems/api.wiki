#Adding Competitors

This guide will walk you through the steps needed to add a competitor to find premium customers from.

* Get a consumer token [/rest/public/account/login](https://github.com/CobiaSystems/api/wiki/Account#login-basic)
* Get profiles associated with account [/rest/admin/profile/get_profiles](https://github.com/CobiaSystems/api/wiki/Profile#get-profiles)
* Switch to a desired profile ID, or append teh header [/rest/admin/profile/switch](https://github.com/CobiaSystems/api/wiki/Profile#get-profiles)
* Verify a twitter connection exists [/rest/admin/connect/get_connects](https://github.com/CobiaSystems/api/wiki/Connect#get-connects)
* If no twitter connection exists, create a twitter connection [/rest/admin/connect/get_twitter_redirect](https://github.com/CobiaSystems/api/wiki/Connect#get-twitter-redirect)
* Get competitors already associated with profile [/rest/admin/competitor/get_competitors](https://github.com/CobiaSystems/api/wiki/Competitor#get_competitors)
* Once verified, add a competitor [/rest/admin/competitor/add](https://github.com/CobiaSystems/api/wiki/Competitor#add)
