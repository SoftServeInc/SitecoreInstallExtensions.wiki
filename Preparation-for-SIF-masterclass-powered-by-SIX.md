# Workshop preparation for SIF masterclass powered by SIX

I want to prepare an environment for "[SIF][1] masterclass powered by [SIX][2]". As a platform for a workshop, I chose a Google Cloud Platform (GCP).

All attendees need a Virtual Machine with a Windows Server 2016 and MSSQL 2016 because we will learn how to install Sitecore 9.0.2, and next how to automate development environment setup with SIX and SIF modules.

## Prerequisites ##
To follow my example you need a Google Cloud Account. [You can create a free trial account with 300 USD credits.][3] 

## Create a bucket in Google Cloud Storage ##
I want to have sample PowerShell scripts, and I want to copy them to each VM. Workshop attendees can use them as a starting point for workshop tasks.

Because I decide to use a GCP, I will use [Cloud Storage][4] to prepare storage for sample PowerShell scripts. Cloud Storage gives me the additional benefit for free; each VM created in a Google Compute Engine will have read access to this bucket without any access configuration. [Detailed description of how to create a bucket you can find in a GCP documentation.][5] 
> Remember to create a bucket in the same region where you plan to create Virtual Machines

![my-workshop-bucket][6]

## Configure Google Cloud Project metadata ##

## Prepare a VM with a startup script ##



[1]:https://dev.sitecore.net/Downloads/Sitecore_Installation_Framework.aspx
[2]:https://github.com/SoftServeInc/SitecoreInstallExtensions/wiki
[3]:https://console.cloud.google.com/freetrial
[4]:https://cloud.google.com/storage/
[5]:https://cloud.google.com/storage/docs/creating-buckets
[6]:https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Documentation/Images/workshop-bucket.png