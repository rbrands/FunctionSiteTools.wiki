SendMail is triggered by email-messages found on message queue "sendmail" on storage account configured with AppSetting "AzureWebJobsStorage". 
For sending the message SendGrid is used. The API key for SendGrid must be provided with AppSetting "SendGridApiKey".
The email message must have be a Json document:
```
{ 
	"from": "from@mymail.com",
	"fromName": "Fullname",
	"email": "Receiver@mail.com",
	"subject": "Subject line",
	"htmlText": "Content of mail as HTML" 
}
```

