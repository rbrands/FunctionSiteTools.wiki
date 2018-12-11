Welcome to the FunctionSiteTools wiki!

This collection of Azure Functions is intended to be used from Web Apps. And btw these are examples to start with Azure Functions as serverless computing Approach.

See [[Deployment]] for deployment instructions. Use a tool like Postman to test the functions.

The following functions are provided:
* [[Ping]] - testing if Azure Functions are available
* [[ReadGroups]] - Get all groups the given user is member of in the associated Azure AD
* [[LogToDb]] - Reads a logging message from a queue and writes it to CosmosDB
* [[QueueLogToDb]] - Receives a logging message as HTTP Post request and pushes it to the message queue.
* [[TranslateText]] - Translates the given text with Azure Cognitive Services





