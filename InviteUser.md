Call with HTTP POST: `https://<functionappname>.azurewebsites.net/api/InviteUser`

Header x-functions-key must be set to the corresponding function key.

The body must contain the information about the user to be created:
```
{
    "invitedUserEmailAddress": "example@company.de",
    "invitedUserDisplayName": "Display Name",
    "inviteRedirectUrl": "https://company.de"
}
```


For this function the managed service identity must be configured, see [[Deployment]]