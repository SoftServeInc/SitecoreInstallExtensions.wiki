SIX module provides a functions to  generate [password](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Documentation/Invoke-GeneratePasswordConfigFunction.md) with specified lenght and [generate a random string in a hexadecimal format.](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Documentation/Invoke-RandomHexConfigFunction.md)

The example how to use _password_ and _randomHex_ config function is shown below:

```JSON
"Variables": {
    "SitecoreAdminPassword": "[password('8')]",
    "SqlAdminPassword": "[password('16')]",
    "EXMCryptographicKey": "[randomHex('32')]",
    "EXMAuthenticationKey": "[randomHex('32')]"
  },
```

The example Powershell script to run _secrets-example.json_
```Powershell
Import-Module SitecoreInstallFramework

$folderRoot = Split-Path -Path $MyInvocation.MyCommand.Source -Parent

$secretParams =@{
    Path = "$folderRoot\secrets-example.json"
    DeploymentId = "1244"
    AzureKeyVaultName = "<put your own keyvault name>"
    SubscriptionName = "<put your own subscription name>"
}

Install-SitecoreConfiguration @secretParams -Verbose
```