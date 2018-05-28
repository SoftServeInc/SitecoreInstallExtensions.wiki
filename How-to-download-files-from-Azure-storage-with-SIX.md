Before I explain how to download files from Azure storage, I try to answer the question "Why is worth to build storage with Sitecore files?" From my perspective and experience is several reasons why to build shared storage for the whole organization. If benefits are evident for you to skip this part, and jump [here](https://github.com/SoftServeInc/SitecoreInstallExtensions/wiki/_new#how-to-download-files-from-azure-storage).

:one: **Speed** - our tests show that downloading the file from Azure storage is much faster. Please note that Azure storage has many options that affect the speed and price. Before creating storage, read the possibilities and choose the best configurations for you or your company.

:two: **Availability** - Access to the download site has only certified developer, what if all certified developers are on SUGCON or Symposium :smile:? Azure storage doesn't have this restriction. [SLA](https://azure.microsoft.com/en-us/support/legal/sla/storage/v1_3/) covers an availability; access can be, i.e., controlled by an AD or [other available option.](https://azure.microsoft.com/en-us/support/legal/sla/storage/v1_3/)

**Do I need use Azure storage?**

Of course not, for build shared storage you can use a local server or an AWS S3 service. It depends on your company preferences, strategy, and requirements.

**How to create Azure storage?**

[On my blog is an article, how to create Azure storage and scripts how to automate creation process.](http://lets-share.senktas.net/2017/09/sitecore-on-azure-storagepreparation.html)

If you are new to Azure storage is worth to read [introduction to object storage in Azure](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)

## How to download files from Azure storage.
> I assume that you have a configured Azure storage with containers and files uploaded to containers.

[Sitecore Install Azure (SIA)](https://www.powershellgallery.com/packages/SitecoreInstallAzure/1.0.0.6), a module is part of SIX extensions project.
With this module we can:
* [manage passwords and other secrets used during Sitecore installation](https://www.powershellgallery.com/packages/SitecoreInstallAzure/1.0.0.6)
* download files from Azure storage in attended and unattended way

### Unattended way to download files from Azure storage
With the unattended approach, the Sitecore installation process can be fully automated. During the installation process, you don't need to login to Azure storage. Shared Access Signature does authorization. 
> Note: Do not commit you SAS to any public repository.

**Parameters**

A full example is shown in [example-azure-sas.json](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Configuration/example-azure-sas.json), below is download task with parameter explanation.

| Parameter | Description | Example Value |
|---|---|---|
| Url | Uri to the storage |  https://storageaccount.blob.core.windows.net/ |
| Token | Shared Access Signatures for storage or container  | ?sv=2012-02-12&se=2013-04-13T00%3A12%3A08Z&sr=c&sp=wl&sig=t%2BbzU9%%2F8MCUhTjrHyV9rDNLSe8g%3D  |
| Container | The name of container in Azure storage |  sitecore9 |
| Destination |  Folder on a local environement |  C:\sc9-install |

**Task configuration**
```json
"DownloadSitecoreFiles": {
    "Type": "DownloadBlobContent",
    "Params": {
        "Url": "[parameter('StorageUrl')]",
        "Token": "[parameter('StorageSasToken')]",
        "Container": "[parameter('Sitecore8Container')]",
        "Destination": "[parameter('Destination')]",
        "Blobs": [
            "Sitecore PowerShell Extensions-4.7 for Sitecore 8.zip",
            "Sitecore Experience Accelerator 1.6 rev. 180103 for 8.2.zip"
        ]
    }
}
```

**Script**
```powershell

$downloadSitecorePrerequisites = @{
    Path = "$PSScriptRoot\example-azure-sas.json" 
    Url = "https://yoursitecore.blob.core.windows.net"
    Token = "?sv=2017-04-17&ss=b&srt=sco&sp=rl&st=2018-05-28T21%3A34%3A31Z&se=2018-06-21T21%3A34%3A00Z&sig=xoeosodaoda"
    Destination = $PSScriptRoot\Storage"
}
Install-SitecoreConfiguration @downloadSitecorePrerequisites
```

### Attended way to download files from Azure storage
If for some reason you cannot use unattended way, this solution helps you. With the attended approach you have to add additional task _AzureLogin_ this task will prompt you for Azure subscription credentials. The good one is that login function ask you only once for credentials and script save your profile here `$env:USERPROFILE\Documents\azurecontext.json`.
Next time _AzureLogin_ task read the file and log in to Azure in an unattended way.

Full sequence scenario is shown in [example-azure.json](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Configuration/example-azure.json)

**Parameters**

| Parameter | Description | Example Value |
|---|---|---|
| ResourceGroupName |The name of Azure resource group where storage is |   |
| StorageName | The name of Azure blob storage |   |
| Container | The name of the container in Azure storage |  sitecore9 |
| Destination | Folder in a local environment |  C:\sc9-install |

**Task**
```json
"DownloadSitecoreFiles": {
    "Type": "GetBlobContent",
    "Params": {
      "ResourceGroupName": "[parameter('ResourceGroupName')]",
      "StorageName": "[parameter('StorageName')]",
      "Container": "[parameter('Sitecore8Container')]",
      "Destination": "[parameter('Destination')]",
      "Blobs": [
        "Sitecore PowerShell Extensions-4.7 for Sitecore 8.zip",
        "Sitecore Experience Accelerator 1.6 rev. 180103 for 8.2.zip"
      ]
    }
  }
```

**Script**
```powershell
$downloadSitecorePrerequisites =@{
    Path = "$PSScriptRoot\example-azure.json"   
    Destination = "$PSScriptRoot\Storage"
    SubscriptionName = ""
    ResourceGroupName = ""
    StorageName = ""
}
Install-SitecoreConfiguration @downloadSitecorePrerequisites
```