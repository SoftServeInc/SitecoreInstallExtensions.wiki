!!! Work in progress !!!
***

Each time when we want to deploy Sitecore we have to collect all required files and provide those file to the servers where installation process will be run. For installation, you need the following files:
* license.xml
* Solr package
* Mongo package
* Prerequisites packages
* Sitecore WDP packages
* Sitecore _SIF_ json files
* and more 

You can imagine downloading files from https://dev.sitecore.net/Downloads.aspx is not the most effective way.
That's why we decide to add support for a _common storage_ as installation files repository. It can be a local server, Azure Storage or AWS S3 Service. 

In this example, I will use Azure Storage and _Sitecore Install Azure_ module. [How to create an Azure Storage is described in my post](http://lets-share.senktas.net/2017/09/sitecore-on-azure-storagepreparation.html).
All examples in this repository follow the following structure - in the storage, we have four containers:
* sitecore8
* sitecore9
* commerce
* tools

This short video shows the Azure Storage concept.
[![Azure Storage overview](http://img.youtube.com/vi/lVljPFPV5Sc/0.jpg)](https://youtu.be/lVljPFPV5Sc)

How to create file list for download:
```Powershell
dir | % { """9u1\\$_""," }
```