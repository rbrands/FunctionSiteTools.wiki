This function reads a message intended to be used as activity log for an application from a message queue and writes it into a CosmosDB. For this to work the following preequisites must be fulfilled.

From connection string "AzureWebJobsStorage" the connection to a Azure Storage Account is read. Normally this will be the Storage Account associated with the Azure Functions App during creation. Messages are read from message queue "logging".

A message should be a Json document like this:
```JavaScript
{
	"tenant": "MyTenant",
	"category": "Info",
	"user": "Username",
	"messageTag": "MessageTag",
	"message": "Plain text as message",
	"clientInfo": "Description of Client/browser"
}
```

This message is written with a TTL of 2 days to CosmosDB. The connection string for this database must be stored as application Setting "CosmosDBConnection". Configure the Attributes of the function with the database name and collection.