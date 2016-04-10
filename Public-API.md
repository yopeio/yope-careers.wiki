#Public API

## User
As user we mean any possible Candidate, Authority or Recruiter, as well as administrators.

|Method|Path|Parameters|Request Body|Response|Status|Description|
|---|---|---|---|---|---|---|
|POST|`/user`|   |UserRequest|User|201|creates a new User|
|GET|`/user/search`|   |Query|List\<User\>|200|Basic search for Users|
|GET|`/user/{id}`|id: user's id/username||User|200|retrieves a user|
|PUT|`/user/{id}`|id: user's id/username|User|User|202|modifies a user|
|DELETE|`/user/{id}`|id: user's id/username||User|202|deactivates a user|
|POST|`/user/{id}/pub-key`|id: user's id/username|String|String|201|set public key for a user|
|GET|`/user/{id}/pub-key`|id: user's id/username||String|200|get public key for a user|
|GET|`/user/{id}/title`|id: user's id/username||List\<Title\>|200|retrieves user's title|

## Title
Titles can be registered on behalf of other users. In such a case, the user owning the Title is not the same described in the profile.

|Method|Path|Parameters|Request Body|Response|Status|Description|
|---|---|---|---|---|---|---|
|POST|`/title`||TitleRequest|Title|201|registers a title for a user; a user can register on behalf of another user|
|GET|`/title/{id}`|id: title's id||Title|200|retrieves a title|
|PUT|`/title/{id}`|id: title's id|Title|Title|202|modifies an unverified title|
|DELETE|`/title/{id}`|id: title's id||Title|202|deactivates an unverified title|

## Verification

|Method|Path|Parameters|Request Body|Response|Status|Description|
|---|---|---|---|---|---|---|
|POST|`/title/{id}/verification`|id: title's id|VerificationRequest|Verification|202|registers a request for verification|
|GET|`/title/{id}/verification`|id: title's id||Verification|202|retrieves a request for verification|
|PUT|`/title/{id}/verification`|id: title's id|Verification|Verification|202|confirms a request for verification|
|DELETE|`/title/{id}/verification`|id: title's id||Verification|202|revokes a request for verification|



