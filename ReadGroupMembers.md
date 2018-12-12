This function uses the managed identity of the Function App to read all members of the given group from Azure AD. Use param "id" for guid of group or use "displayName" for the name of the group. See [[https://docs.microsoft.com/en-us/graph/api/group-list-members?view=graph-rest-1.0]] for details.

Example answer:
```
[
    {
        "@odata.type": "#microsoft.graph.user",
        "id": "207c23b3-4ebc-4c8b-b657-1d200d509908",
        "businessPhones": [
            "+49 xxxxx"
        ],
        "displayName": "Robert Brands",
        "givenName": "Robert",
        "jobTitle": "Jobtitle",
        "mail": "mail@robert-brands.com",
        "mobilePhone": "+49 xxxx",
        "officeLocation": null,
        "preferredLanguage": "de-DE",
        "surname": "Brands",
        "userPrincipalName": "upn"
    },
    {
        "@odata.type": "#microsoft.graph.user",
        "id": "091c4513-b343-4e56-9406-378e6401b702",
        "businessPhones": [],
        "displayName": "Robert Brands 2",
        "givenName": null,
        "jobTitle": null,
        "mail": "<mail>",
        "mobilePhone": null,
        "officeLocation": null,
        "preferredLanguage": null,
        "surname": null,
        "userPrincipalName": "<upn>"
    }
]
```