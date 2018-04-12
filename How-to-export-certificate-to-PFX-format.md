Sitecore 9 use SSL certificates to secure communication with [xConnect](https://doc.sitecore.net/sitecore_experience_platform/setting_up_and_maintaining/sitecore_on_azure/deploying/the_client_certificate_for_sitecore_deployments) and [Solr](https://lucene.apache.org/solr/guide/6_6/enabling-ssl.html).

## Generate self-signed certificate
Sitecore Fundamentals module has a task for generating self-signed certificate and export certificate to the _crt_ file.
In each installation package, you can find a file _xconnect-createcert.json_ this file can be used to generate a self-signed certificate and install the certificate on the local system.

```PowerShell
#create and install certificate for Solr
$certParams = @{    
    Path = "C:\xconnect-createcert.json" 
    CertificateName = "solr.local" 
} 
Install-SitecoreConfiguration @certParams -Verbose 
```
The output from the execution of _xconnect-createcert.json_ is the following:

## Export the certificate to PFX file
What if you want to export the certificate to PFX format?
You can put this code somewhere between certificate generation and certificate usage:

```Powershell
$solrHost = "solr.local"
$password = "secret"
$certificateStore = "C:\Solr6.6.2\\server\\etc\\solr-ssl.keystore.pfx" 
$cert = Get-ChildItem Cert:\LocalMachine\Root | where FriendlyName -eq "$solrHost"
$certPwd = ConvertTo-SecureString -String $password  -Force -AsPlainText
$cert | Export-PfxCertificate -FilePath $certificateStore -Password $certpwd | Out-Null
```

You can also convert this code to use as SIF task.


## Create a SIF task to the export certificate to PFX file

First we need to define parameters for our script
` "Parameters": {
    // An example of CertStoreLocation Cert:\LocalMachine\My
    "CertStoreLocation": {
      "Type": "String",
      "Description" : "Specifies the path of the store from which certificates will be exported."
    },
    // Property and value are used to choose certificate from CertStoreLocation
    // By defaul FriendlyName is used to find certificate to export, 
    // but you can specify other property available in certificate ex. Subject
    "Property": {
      "Type": "String",
      "DefaultValue" : "FriendlyName"
    },
    "Value": {
      "Type": "String"
    },
    "PfxFile": {
      "Type": "String",
      "Description" : "Specifies the path for the PFX file."
    },
    "CertPassword": {
      "Type": "String",
      "Description" : "Specifies the password for the exported PFX file."
    }
  }`

```PowerShell
Import-Module SitecoreInstallFramework

$exportParams =@{
    Path = "C:\export-pfxcertificate.json"
    PfxFile = "C:\exported.pfx"
    CertPassword = "secret"
    CertStoreLocation = "Cert:\LocalMachine\My"
    Value = "solr.local"
}
Install-SitecoreConfiguration @exportParams -Verbose
```
JSON file ready to download and use is available here [export-pfxcertificate.json](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Configuration/export-pfxcertificate.json)

