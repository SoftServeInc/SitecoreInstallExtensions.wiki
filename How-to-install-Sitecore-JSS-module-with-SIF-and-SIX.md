## How to install Sitecore JSS module in an automated way ##

Sitecore JSS is getting more and more popular. [On JSS site you can find information how to install JSS module manually.][1]
This tutorial is about - how to automate JSS installation process with SIF and SIX modules. This tutorial doesn't provide a script ready to use but explain step by step how to build SIF json file that at the end will prepare the environment to work with JSS.

### Define parameters ###
For the installation process we have to define several parameters:

* _LocalStorage_ - is a folder where we have to download files required by the installation process
* _NodeJs_ - is a parameter that defines a Node Js installation file name
* _JSS-Module_ - is a parameter that defines a Sitecore JSS package name
* _SiteName_ - is a parameter that defines a Sitecore site name where the _JSS-Module_ will be installed

The installation process requires all parameters above. Now I describe optional parameters for users who want to install JSS in an unattended way. During Sitecore installation, I'm using Azure Storage as a place where all required files are located. You can define this storage once and reuse it during all installations. There are plenty of benefits of this approach described in an article - [How to download files from Azure Storage][4].

* _StorageSas_ - "Azure Storage SAS token. [Read more.][2]
* _StorageUrl_ - Azure Storage URL, ex. http://mystorageaccount.blob.core.windows.net"
* _ToolsContainer_ - This is a name of Azure Storage container where I store all Sitecore prerequisites like for example a Node Js installer.
* _ModulesContainer_ - This is a name of Azure Storage container where I store all Sitecore modules like JSS, SXA, SPE, EXM, etc. 

### Define Variables ### 
Regarding variables, I need information about physical path where my Sitecore site is installed, and base on these information build variables for website root and packages folder.

```json
  "Variables": {
        "Site.PhysicalPath": "[webSitePath(parameter('SiteName'))]",
        "Site.PackagesPath": "[joinpath(variable('Site.PhysicalPath'),'App_Data','Packages')]",
        "Site.WebsiteFolder": "[joinpath(variable('Site.PhysicalPath'))]"
    },
```

### Download required files ###
As described in JSS installation manual we need two files, Node.js installer, and Sitecore JSS package. You can download them manually to your local environment to the location _LocalStorage_. The _LocalStorage_ parameter is a source folder for installation files.

I prefer Cloud Storage approach described in details [How to download files from Azure Storage][4] article. If you downloaded your files manually, you could skip this section.

For developers who don't want to use Azure Storage, there is a task _DownloadFile_ in SIF module. How to find a proper task? Go to [Sitecore Installation Framework Explorer][7] and for example enter Download in a search box. ![Search results][8]

Then if you find a proper task, just copy an example configuration to your JSON file and provide a proper value for a name and parameters:

```json
"Task-Name": {
	"Type": "DownloadFile",
	"Params": {
		"SourceUri": "",
		"DestinationPath": ""
	}
}
```

An example configuration to use in my example, this will download NodeJs installation from NodeJs web page to my local storage.
```json
"Download-NodeJs": {
	"Type": "DownloadFile",
	"Params": {
		"SourceUri": "https://nodejs.org/dist/v10.13.0/node-v10.13.0-x64.msi",
		"DestinationPath": "[joinpath(parameter('LocalStorage'),parameter('NodeJs')]"
	}
}
```


With this task, you can download files that are public on the Internet. 
>But, you are not able to use this task to download files from [Sitecore Downloads page][6], because you have to log in before download. This disadvantage was removed in SIF 2.0, and you can pass credentials as parameters. **That's why I prefer Azure Storage approach with SAS access, and the same way to download all files**

### Install Node.JS ###
Let's assume that Node.JS installer is located in the folder  _LocalStorage_. Node.JS installer is an MSI installer, and I need to use a _Exe_ task from a **SIX** module. The syntax for this task is shown below:

```json
"Install-Nodejs": {
            "Type": "Exe",
            "Params": {
                "ExePath": "C:\\Windows\\System32\\msiexec.exe",
                "Arguments": "[concat('/i ', joinpath(parameter('LocalStorage'), parameter('nodejs')) ,' /quiet')]"
            }
        }, 
```
As a _ExePath_ I will pass a path to msiexec file that is responsible to install MSI packages. 

### Install Sitecore Package with SIX ###

Sitecore JSS package installation is step number 3 from [Server Components Installation][1] manual, but I want to install the JSS package in an automated way. You can read more about modules installation in the article [How to install a Sitecore module with SIX][3]. 
To install Sitecore package, we have to execute the following steps:

- download module that I want to install (see above)
- copy this module to the Packages folder
- copy [PackageInstaller.asmx][5]
- execute package installation with PackageInstaller.aspx
- delete PackageInstaller.asmx

```json
"InstallJSSPackage": {
    "Type": "InstallSitecorePackage",
    "Params": {
        "HostName": "[parameter('SiteName')]",
        "PackagePath": "[joinpath(variable('Site.PackagesPath'),parameter('JSS-Module'))]"
    }
}
```

**First bonus**
SIX implements a config function that provides a physical path to the Sitecore site base on site name in IIS. An example of how to use this function:

```
  "Site.PhysicalPath": "[webSitePath(parameter('SiteName'))]",
```

**Second Bonus** after package installation is proper to wait till Sitecore is up and running. Below is an example of how to implement this feature. This task tries to GET _SiteName_ site ten times and then give up, and don't execute the next task.

```json
"WaitForSitecore": {
    "Type": "WebRequest",
    "Params": {
        "Uri": "[parameter('SiteName'))]",
        "RetryCount": "10",
        "RetryDelay": "15000",
        "RequestTimeout": "30000"
    }
}
```

### Execute package post-installation tasks ###
>**Note: This step is not required for JSS package that will be released with Sitecore 9.1**

This is step number 4 from [Server Components Installation][1] manual.
>Add the following element to the bottom of the system.webServer/handlers >section of the Sitecore Web.config:
>```
> <add verb="*" path="sitecorejss_media.ashx" type="Sitecore.JavaScriptServices.Media.MediaRequestHandler, Sitecore.JavaScriptServices.Media" name="Sitecore.JavaScriptServices.Media.MediaRequestHandler" />
>```

To implement step 4 I can use task _SetXml_ from **SIF** module. SetXml task sets values in an XML document.

```json
"AddSitecoreJssHandler": {
    "Type": "SetXml",
    "Params": {
        "FilePath": "[joinpath(variable('Site.WebsiteFolder'), 'Web.config')]",
        "XPath": "//configuration/system.webServer/handlers",
        "Element": "add",
        "Attributes": [
            {
                "name": "Sitecore.JavaScriptServices.Media.MediaRequestHandler",
                "verb": "*",
                "path": "sitecorejss_media.ashx",
                "type": "Sitecore.JavaScriptServices.Media.MediaRequestHandler, Sitecore.JavaScriptServices.Media"
            }
        ]
    }
}
```

### Verify if JSS is installed properly ###
This is step number 5 from [Server Components Installation][1] manual.

> Verify your server components install worked, by visiting http://your-sitecore-instance/sitecore/api/layout/render/jss?item=/&sc_apikey=TEST. You should receive HTTP Error 400.0 - API key is not valid if it is working correctly.

There is the best practice to be sure that JSS works well, after installation. For this task, it seems that the best choice is _HttpRequest_ task from **SIF** because I want to check the response status.

```json
"Test-JSS-API": {
    "Type": "HttpRequest",
    "Params": {
        "Uri": "[concat(parameter('SiteName'),'/sitecore/api/layout/render/jss?item=/&sc_apikey=TEST')]",
        "ExpectedStatusCode": "400"
    }
}
```
> Note: Unfortunatelly you cannot use _HttpRequest_ task, for test purpose becasue PowerShell has an issue when the response has 5xx or 4xx status. This task will throw an exception, even status 400 is expected. 

No worries, we are still able to verify JSS API, just after installation, with a regular PowerShell. Here as example code snippet to execute after Install-SitecoreConfiguration.

```Powershell
try 
{
    $response = Invoke-WebRequest -Method 'get' -Uri "http://$sitecoreSiteName/sitecore/api/layout/render/jss?item=/&sc_apikey=TEST" -ErrorAction Stop
}
catch
{
    if( $_.Exception -match "Bad Request" )
    {
        Write-Host "JSS API works, please configure an API KEY" -ForegroundColor Green
    }
    else
    {
        Write-Error "Connection to JSS API doesn't work"
    }
}
```


### Next steps ###
This article does not cover couple steps:
* setting path to node.exe in the PATH variable
* creating API KEY
* script optimization

## Where is the full script? ##
This tutorial describes an example task that is a part of workshop "Sitecore Installation Framework masterclass powered by SIX". This an example to show how we are trying to teach developers to use both frameworks to elevate Sitecore installation experience and provide reusable code for all developers in the company.

## Issues, questions, feedback? ##
If you find any issues or want to ask a question - you can find me on Twitter @RobsonAutomator or Sitecore Slack.


[1]:https://jss.sitecore.net/docs/getting-started/jss-server-install
[2]:https://docs.microsoft.com/en-us/azure/storage/common/storage-dotnet-shared-access-signature-part-1"
[3]:https://github.com/SoftServeInc/SitecoreInstallExtensions/wiki/How-to-Install-Sitecore-Package-with-SIX
[4]:https://github.com/SoftServeInc/SitecoreInstallExtensions/wiki/How-to-download-files-from-Azure-storage-with-SIX
[5]:https://gist.github.com/mskutta/c9fe547ac03895f3b087
[6]:https://dev.sitecore.net/Downloads.aspx
[7]:http://lets-share.senktas.net/sif-explorer.html
[8]:https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Documentation/Images/how-to-explore-SIF.png?raw=true
