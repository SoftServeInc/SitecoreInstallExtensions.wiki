# Workshop preparation for SIF masterclass powered by SIX

I want to prepare an environment for "[SIF][1] masterclass powered by [SIX][2]". As a platform for a workshop, I chose a Google Cloud Platform (GCP).

All attendees need a Virtual Machine with a Windows Server 2016 and MSSQL 2016 because we will learn how to install Sitecore 9.0.2, and next how to automate development environment setup with SIX and SIF modules.

## Prerequisites ##
To follow my example you need a Google Cloud Account. [You can create a free trial account with 300 USD credits.][3] 

## Create a bucket in Google Cloud Storage ##
I want to have sample PowerShell scripts, and I want to copy them to each VM. Workshop attendees can use them as a starting point for workshop tasks.

Because I decide to use a GCP, I will use [Cloud Storage][4] to prepare storage for sample PowerShell scripts. Cloud Storage gives me the additional benefit for free; each VM created in a Google Compute Engine will have read access to this bucket without any access configuration. [Detailed description of how to create a bucket you can find in a GCP documentation.][5] 
> Remember to create a bucket in the same region where you plan to create Virtual Machines

Here is an example of my bucket with two files. What is inside in files I will describe the next steps.
![my-workshop-bucket][6]

## Configure Google Cloud Project metadata ##
As you probably know, in SIX module all installation artifacts like prerequisites, Sitecore packages and modules are located in Azure Storage. You can read more about this concept in the article [How to download files from Azure storage][7]. Storing all data in cloud storage has a lot of advantages in comparison to downloading all required files form Sitecore site and Microsoft web pages, you can read about this a mentioned article previously. 

But, let's back to metadata. In a few words, project metadata are key-value pairs inherited by all VM instances [Learn more][8]. I use project metadata to configure access to Azure storage and define two keys - _AzureStorageToken_ and _AzureStorageUrl_. I will use a [shared access signatures][9] (SAS) authentication to download data from Azure storage. 
This kind of authentication allows downloading all data in an unattended way, without any interactive login to the Azure. 
Below is an example screen from my project configuration:
 
![my-project-metadata][10]

Metadata are configured, now I describe how to use this data in PowerShell script. Retrieving metadata is simple:
```PowerShell

$AzureStorageUrl = Get-GceMetadata -Path project/attributes/AzureStorageUrl
$AzureStorageToken = Get-GceMetadata -Path project/attributes/AzureStorageToken

```
We know how to create metadata and how to read metadata values. Now is time to prepare a Virtual Machine.

## Prepare a VM with a startup script ##

First I decide to create an instance template because each VM will be exactly the same. The additional benefit of instance template is that I just need to pass a template name as a parameter, instance name, and zone where VM will be created.
Below is Cloud Shell example, how to create a VM base on instance template.

```
gcloud compute instances create workshop-1 --source-instance-template workshop-template-1 --zone europe-west3-b
``` 

I can pass more instance names and create as much instances as I want with one command.

## Total costs ##
Here will be an information how much infrastructure costs. 

[1]:https://dev.sitecore.net/Downloads/Sitecore_Installation_Framework.aspx
[2]:https://github.com/SoftServeInc/SitecoreInstallExtensions/wiki
[3]:https://console.cloud.google.com/freetrial
[4]:https://cloud.google.com/storage/
[5]:https://cloud.google.com/storage/docs/creating-buckets
[6]:https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Documentation/Images/workshop-bucket.png
[7]:https://github.com/SoftServeInc/SitecoreInstallExtensions/wiki/How-to-download-files-from-Azure-storage-with-SIX
[8]:https://cloud.google.com/compute/docs/storing-retrieving-metadata?hl=en_US#projectwide
[9]:http://lets-share.senktas.net/2017/07/sitecore-on-azure-sas-token.html
[10]:https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Documentation/Images/workshop-metadata.png

