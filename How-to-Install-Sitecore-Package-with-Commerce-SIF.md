## How to: Install Sitecore Package with Commerce SIF

[Here is described a simpler solution](https://github.com/SoftServeInc/SitecoreInstallExtensions/wiki/How-to-Install-Sitecore-Package-with-SIX), but maybe you can prefer a native Sitecore solution.

### Overview Commerce SIF package
First, you have to go to [Siecore Commerce page](https://dev.sitecore.net/Downloads/Sitecore_Commerce/90/Sitecore_Experience_Commerce_90_Update1.aspx) and download big commerce package. This package contains among others, SIF package **SIF.Sitecore.Commerce.1.1.4.zip**. Inside the package is interesting folder `SiteUtilityPages` with:
* InstallModules.aspx
* InstallPackages.aspx

![SiteUtilityPages Folder](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Documentation/Images/commerce-sif.jpg)

The names are self-describing, and we have ready to use functionality for install Sitecore packages and updates.
Files are the first required element; the next is SIF task that can use those files.
In the same package in `Modules\SitecoreUtilityTasks\SitecoreUtilityTasks.psm1` there are two tasks:
* Invoke-InstallModuleTask registered as InstallModule
* Invoke-InstallPackageTask registered as InstallPackage

> Module means Sitecore module zip file, package means Sitecore update package.

The last element is a configuration JSON. Luckily example files are in the Commerce SIF package in folder `Configuration\SitecoreUtilities`.
* InstallModule.json
* InstallPackage.json

Now is time to merge all blocks in on Powershell script and create a configuration file.
From Sitecore Commerce SIF package we only need `SitecoreUtilityTasks.psm1` file and `SiteUtilityPages` folder, the green one on the image below.
![Script settings](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Documentation/Images/script-settings.jpg)

## Configure script

Next, we have to configure our tasks [configuration JSON](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Configuration/install-packages-with-commerce.json). In configuration there are three tasks:
* Copy SiteUtilityPages to the Sitecore root folder
* Install Sitecore Powershell Module
* Remove SiteUtilityPages

Generally, all parameter names are self-descriptive, but I would like to pay attention to two parameters:
1. In JSON file, please update path to `SitecoreUtilityTasks.psm1`
```JSON
 "Modules":
    [ 
     "C:\\SC9-install\\SitecoreUtilityTasks.psm1",
     "SitecoreInstallExtensions"
    ],
```
2. `SiteName` parameter is used to build PhysicalPath to the Sitecore web site
```JSON
"Site.PhysicalPath": "[joinpath(environment('SystemDrive'), 'inetpub', 'wwwroot', parameter('SiteName'))]",
```

```PowerShell
Import-Module SitecoreInstallFramework
$installModule = @{
    "Path" = "$PSScriptRoot\\install-packages-with-commerce.json"
    "ModuleFullPath" = "$PSScriptRoot\\Storage\\Sitecore PowerShell Extensions-4.7.2 for Sitecore 8.zip"
    "BaseUrl" = "http://sc9u1.local/SiteUtilityPages"
    "SiteName" = "sc9u1.local"
    "SiteUtilitiesSrc" = "$PSScriptRoot\\SiteUtilityPages"
}
Install-SitecoreConfiguration @installModule
```

## Execute Script

If you configure script properly, you should see an output similar to an example below.

![Script execution results](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Documentation/Images/script-execution-results.jpg)
