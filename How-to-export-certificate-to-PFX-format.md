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
What if you want to export the certificate to PFX format and do this in the SIF manner?
You can put this code somewhere between certificate generation and certificate usage but you can also convert this code to use as SIF task.


## Create a SIF task to the export certificate to PFX file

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


