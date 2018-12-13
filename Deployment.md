Follow these instructions to deploy the functions to Azure Functions:

* Use Visual Studio 2017 Version 15.9 or above 
* Create a Azure Function App. You might create the Function App following a Consumption Plan or inside an App Service Plan. If you have already an App Service Plan in place this option is probably the best for you. Teh Function App must be configured to run on Windows and using .NET stack.
* From Visual Studio publish the project to the Function App created before.
* If you intend to use the Microsoft Graph based functions (reading users, groups etc) you must enable the System assigned managed identity for the Azure Functions app created above. See [https://gotoguy.blog/2017/09/21/using-azure-ad-managed-service-identity-to-access-microsoft-graph-with-azure-functions-and-powershell/](https://gotoguy.blog/2017/09/21/using-azure-ad-managed-service-identity-to-access-microsoft-graph-with-azure-functions-and-powershell/) for an introduction.

The managed identity must be added to the Azure AD directory role "User Administrator". Use the following PowerShell commands (authenticate as Global Administrator)  
```PowerShell
connect-azuread
$faSpn = Get-AzureADServicePrincipal -SearchString "name of the functions app"
$faSpn | Select-Object ObjectId, ObjectType, AlternativeNames, AppId, DisplayName, ServicePrincipalType
$role = Get-AzureADDirectoryRole | Where-Object {$_.DisplayName -eq "User Account Administrator"}
Add-AzureADDirectoryRoleMember -ObjectId $role.ObjectId -RefObjectId $faSpn.ObjectId
Get-AzureADDirectoryRoleMember -ObjectId $role.ObjectId
```
For [[InviteUser]] to work the permission User.Invite.All has to be added. See [https://stackoverflow.com/questions/52557766/assigning-microsoft-graph-permissions-to-azure-managed-service-identity] for details. Use the following PowerShell commands:
```PowerShell
$graph = Get-AzureADServicePrincipal -Filter "AppId eq '00000003-0000-0000-c000-000000000000'"
$perm = $graph.AppRoles | Where-Object {$_.Value -eq 'User.Invite.All'}
$msi = Get-AzureADServicePrincipal -SearchString "{you function app Name}"
New-AzureADServiceAppRoleAssignment -Id $perm.Id -ObjectId $msi.ObjectId -PrincipalId $msi.ObjectId -ResourceId $graph.ObjectId
```
The last command returns with a "Forbidden" error, but the required permission will be added to the serivce principal. 

The following application settings ared used:
* AzureWebJobsStorage - Connection string to access the storage account associated with the Azure Functions. Needed by [[LogToDb]] and [[QueueLogToDb]]
* CosmosDBConnection - Connection to access CosmosDB, needed by [[LogToDb]]
* TranslatorApiKey - Key to be used by [[TranslateText]] for consuming Azure Cognitive Services
* SendGridApiKey - ApiKey for SendGrid, used by [[SendMail]]
* ComputerVisionApiKey - ApiKey for Azure Cognitive Services, used by [[AnalyzeImage]] and [[DescribeImage]]
