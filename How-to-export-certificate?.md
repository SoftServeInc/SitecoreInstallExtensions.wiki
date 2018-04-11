Sitecore 9 use SSL certificates to secure communication with [xConnect](https://doc.sitecore.net/sitecore_experience_platform/setting_up_and_maintaining/sitecore_on_azure/deploying/the_client_certificate_for_sitecore_deployments) and [Solr](https://lucene.apache.org/solr/guide/6_6/enabling-ssl.html).

Sitecore Fundamentals module has a task for generating self-signed certificate and export certificate to the _crt_ file.

What if you want to export the certificate to PFX format and do this in the SIF manner?

```PowerShell
Import-Module SitecoreInstallFramework

$exportParams =@{
    Path = "C:\R\export-pfxcertificate.json"
    PfxFile = "C:\R\exported.pfx"
    CertPassword = "secret"
    CertStoreLocation = "Cert:\LocalMachine\My"
    Value = "sc90.xconnect"
}
Install-SitecoreConfiguration @exportParams -Verbose
```


