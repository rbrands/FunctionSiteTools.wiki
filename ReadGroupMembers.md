This function uses the managed identity of the Function App to read all members of the given group from Azure AD. Use param "id" for guid of group.

Example answer:
```
[
    {
        "@odata.type": "#microsoft.graph.user",
        "id": "207c23b3-4ebc-4c8b-b657-1d200d509908",
        "businessPhones": [
            "+49 2219322417"
        ],
        "displayName": "Robert Brands",
        "givenName": "Robert",
        "jobTitle": "Pascha",
        "mail": "mail@robert-brands.com",
        "mobilePhone": "+49 1777521225",
        "officeLocation": null,
        "preferredLanguage": "de-DE",
        "surname": "Brands",
        "userPrincipalName": "robert@riwa4.de"
    },
    {
        "@odata.type": "#microsoft.graph.user",
        "id": "091c4513-b343-4e56-9406-378e6401b702",
        "businessPhones": [],
        "displayName": "robert.brands@microsoft.com",
        "givenName": null,
        "jobTitle": null,
        "mail": "robert.brands@microsoft.com",
        "mobilePhone": null,
        "officeLocation": null,
        "preferredLanguage": null,
        "surname": null,
        "userPrincipalName": "robert.brands_microsoft.com#EXT#@rbrandspobox.onmicrosoft.com"
    }
]
```