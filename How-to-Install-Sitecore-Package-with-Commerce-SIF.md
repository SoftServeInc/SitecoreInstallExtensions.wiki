### How to: Install Sitecore Package with Commerce SIF

First, you have to go to [Sitecore Commerce page](https://dev.sitecore.net/Downloads/Sitecore_Commerce/90/Sitecore_Experience_Commerce_90_Update1.aspx) and download big commerce package. This package contains among others, SIF package **SIF.Sitecore.Commerce.1.1.4.zip**. Inside the package is interesting folder `SiteUtilityPages` with:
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

Now is time to merge all blocks in on Powershell script. 

!!! Soon :) !!!