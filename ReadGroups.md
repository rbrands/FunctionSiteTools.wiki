Call with HTTP GET: `https://<functionappname>.azurewebsites.net/api/ReadGroups?upn=<upn of user>`

Header x-functions-key must be set to the corresponding function key.
The function will return a list of all groups the given user is member of.

For this function the managed service identity must be configured, see [[Deployment]]