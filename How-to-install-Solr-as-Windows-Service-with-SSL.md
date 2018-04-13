Solr installation is a quite easy task:
* Download proper version of Solr
* Unzip Solr package
* Generate SSL certificate 
* Configure Solr to use SSL
* Configure Solr to run as Windows service

You can perform all these steps manually, or use SIF and SIX to automate the process.

In repository is ready to use configuration file [solr.json](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Configuration/Solr.json)

This configuration file assumes that Solr package is downloaded If you want to make download a part of the installation process you can use DownloadFile task from SIF module.

```PowerShell
$folderRoot = Split-Path -Path $MyInvocation.MyCommand.Source -Parent

# Generate and install SSL certificate for Solr 
$certParams = @{    
    Path = "$folderRoot\xconnect-createcert.json" 
    CertificateName = "solr.local" 
} 
Install-SitecoreConfiguration @certParams -Verbose 

#region "Install Solr with SSL"
$installSolr =@{
    Path = "$folderRoot\Solr.json"   
    LocalStorage = "$folderRoot\Storage"
    CertPassword = "secret"
    CertStoreLocation = "Cert:\LocalMachine\My"
    Property = "Subject"
    Value = "CN=solr.local"
}


Install-SitecoreConfiguration @installSolr -Verbose
#endregion
```

TODO: Merge certificate generation with solr.json
