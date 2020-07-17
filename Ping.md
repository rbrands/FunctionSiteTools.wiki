Sample function that works as "Ping" of Azure Functions.
An argument "name" can be part of query string or part of the body and will be shown as response.

Sample request body request send with Content-Type application/json to <functionappnam>.azurewebsite.net/api/Ping:

`{ "name": "Robert" }`

Set header x-functions-key corresponding function key or host key of the application.



