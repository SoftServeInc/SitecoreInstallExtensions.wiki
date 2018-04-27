Solr installation is a quite easy task:
* Download and install the proper version of JRE
* Download proper version of Solr
* Unzip Solr package
* Generate SSL certificate 
* Configure Solr to use SSL
* Configure Solr to run as Windows service

You can perform all these steps manually, or use SIF and SIX to automate the process.

In repository is ready to use configuration file [solr.json](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Configuration/Solr.json) and Powershell file [solr.ps1](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Solr.ps1) 

This configuration _json_ can work with to scenarios:
* Solr and JRE packages are downloaded to a local folder (parameter **LocalStorage**) during the installation process
* Solr and JRE packages are in a local folder (parameter **LocalStorage**) 

If you want to make download a part of the installation process you should set parameter UseLocalFiles to $false.
In _Solr.json_ file there are two tasks 'DownloadJRE' and 'DownloadSolr' responsible for download Solr and JRE package from the internet.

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
    # Uncomment this for download files
    #UseLocalFiles = $false
}

Install-SitecoreConfiguration @installSolr -Verbose
#endregion
```

TODO: Merge certificate generation with solr.json
