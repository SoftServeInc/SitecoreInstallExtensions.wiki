Solr installation is a quite easy task:
* Download and install the proper version of JRE
* Download proper version of Solr
* Unzip Solr package
* Generate SSL certificate 
* Configure Solr to use SSL
* Configure Solr to run as Windows service

You can perform all these steps manually, or use SIF and SIX to automate the process.

In repository is ready to use configuration file [solr.json](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Configuration/Solr.json) and Powershell file [solr.ps1](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/solr.ps1) 

Below is the script that:
1. Creates a working directory
2. Downloads solr.ps1 from GitHub 
3. Starts Solr 7.5.0 installation with a hostname "solr.local" and port "8983" with SSL

```powershell
$workingDirectory = "C:\\scinstall"
mkdir $workingDirectory -Force | Out-Null
cd $workingDirectory

# Download Solr installation script from master branch
$ScriptURL = "http://bit.ly/install-solr"
Invoke-WebRequest -Uri $ScriptURL -OutFile "$workingDirectory\solr.ps1"

# Invoke Solr installation with parameters
.\solr.ps1 -SolrVersion "7.5.0" -SolrHost "solr.local" -SolrPort "8983" -SSL $true -SolrInstallFolder "D:\solr"
```

## What is happen in background ##
Script _solr.ps1_ downloads solr.json from GitHub and executes Solr installation based on provided parameters.
Solr package and JRE package will be downloaded, installed and then deleted after installation.




