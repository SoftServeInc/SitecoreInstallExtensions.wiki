The reason why to change a hash algorithm for password encryption you can find in a [Sitecore documentation](https://doc.sitecore.net/sitecore_experience_platform/setting_up_and_maintaining/security_hardening/configuring/change_the_hash_algorithm_for_password_encryption)

In SIX the whole process is built from two tasks:
1. Change the hash algorithm for password encryption
2. Reset Sitecore administrator password

```json
"Set-HashAlgorithmType": {
      "Description": "Change the hash algorithm for password encryption",
      "Type": "SetXml",
      "Params": {
        "FilePath": "[joinpath(webSitePath(parameter('SiteName')),'web.config')]",
        "XPath": "//configuration/system.web/membership",
        "Attributes": [
          {
            "hashAlgorithmType": "SHA512"
          }
        ]
      }
    }
```

```json
"SetSitecoreAdminPassword": {
      "Description": "Reset Sitecore administrator password",
      "Type": "SetSitecoreAdminPassword",
      "Params": {
        "SqlServer": "[parameter('SqlServer')]",
        "SqlAdminUser": "[parameter('SqlAdminUser')]",
        "SqlAdminPassword": "[parameter('SqlAdminPassword')]",
        "SqlDb": "[variable('Sql.Database.Core')]",
        "SitecoreAdminPassword": "[parameter('SitecoreAdminPassword')]"
      }
    }
```

The final step is an excute tasks with Sitecore Install Framwework

```powershell
Import-Module SitecoreInstallFramework

$params = @{
    Path = "$PSScriptRoot\\security-hardening.json"
    SiteName = "sc90.local"
    SqlServer = $env:COMPUTERNAME
    SqlAdminUser = "sa"
    SqlAdminPassword = "password"
    SqlDbPrefix = "sc90"
}

Install-SitecoreConfiguration @params
```