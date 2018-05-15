### How to: Install Sitecore Package with SIX

First, you need to download _packageinstaller.asmx_ from Git https://gist.github.com/mskutta/c9fe547ac03895f3b087
> For Sitecore9 you have to modify the file and remove `ProxyDisabler` call

Next, you need to write a simple JSON file to perform the following tasks:
* Copy _packageinstaller.asmx_ to the web site root folder
* Configure _InstallSitecorePackage_ task
* Delete installed package
* Delete _packageinstaller.asmx_

Assumptions:
> File _packageinstaller.asmx_ shall be in _LocalStorage_ folder

> Packages are copied to _Packages_ folder in App_Data

Note:
> Remember Sitecore 8 and Sitecore 9 has a little differen folder structure.

An example of copy task:
```JSON
"CopyPackageInstaller": {
    "Type": "Copy",
    "Params": {
        "Source": [
            "[joinpath(parameter('LocalStorage'),'PackageInstaller.asmx')]"
        ],
        "Destination": [
            "[variable('Site.PhysicalPath')]"
        ]
    }
}
```

An example of InstallSitecorePackage task:
```JSON
"InstallSXAPackage": {
    "Type": "InstallSitecorePackage",
    "Skip": "True",
    "Params": {
        "HostName": "[parameter('SiteName')]",
        "PackagePath": "[joinpath(variable('Site.PackagesPath'),'Sitecore Experience Accelerator 1.6 rev. 180103 for 8.2.zip')]"
    }
},
```

A full example file is available in configuration folder [sitecore-packages.json](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Configuration/sitecore-packages.json)