Solr installation is a quite easy task:
* Download and install the proper version of JRE
* Download proper version of Solr
* Unzip Solr package
* Generate SSL certificate 
* Configure Solr to use SSL
* Configure Solr to run as Windows service

You can perform all these steps manually, or use SIF and SIX to automate the process.

In repository is ready to use configuration file [solr.json](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Configuration/Solr.json) and Powershell file [solr.ps1](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/solr.ps1) 

This configuration _json_ can work with to scenarios:
* Solr and JRE packages are downloaded to a local folder (parameter **LocalStorage**) during the installation process
* Solr and JRE packages are in a local folder (parameter **LocalStorage**) 

If you want to make download a part of the installation process you should set parameter UseLocalFiles to $false.
In _Solr.json_ file there are two tasks 'DownloadJRE' and 'DownloadSolr' responsible for download Solr and JRE package from the internet.

```PowerShell
$LocalStorage = "$PSScriptRoot\Storage"
$GitHubRoot = "https://raw.githubusercontent.com/SoftServeInc/SitecoreInstallExtensions/master/Configuration/"


#for Solr installation
$SolrHost = "solr.local"
$SolrPort = "8983"
# internally in 'solr.json', installation path is build like $SolrInstallFolder\solr-parameter('SolrVersion')
$SolrInstallFolder = "C:\solr"
$SolrService = "PSSolrService"

Invoke-WebRequest -Uri "$GitHubRoot/Solr.json" -OutFile "$PSScriptRoot\Solr.json"
$installSolr =@{
    Path = "$PSScriptRoot\Solr.json"   
    LocalStorage = "$LocalStorage"
    
	SolrHost = $SolrHost
    SolrPort = $SolrPort
    SolrServiceName = $SolrService
    InstallFolder = $SolrInstallFolder

	# For SSL certificate generation
    CertPassword = "secret"
    CertStoreLocation = "Cert:\LocalMachine\My"
    CertificateName = $SolrHost
    
    # For SSL certificate export
    Property = "Subject"
    Value = "CN=$SolrHost"
	
	# if you want to download JRE and Solr check JREDownloadUrl and SolrDownloadUrl in solr.json
	# and switch to $false
    UseLocalFiles = $false
}

Install-SitecoreConfiguration @installSolr -Verbose
```
