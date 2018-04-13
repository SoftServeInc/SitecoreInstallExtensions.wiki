
Sitecore 9 use SSL certificates to secure communication with [xConnect](https://doc.sitecore.net/sitecore_experience_platform/setting_up_and_maintaining/sitecore_on_azure/deploying/the_client_certificate_for_sitecore_deployments) and [Solr](https://lucene.apache.org/solr/guide/6_6/enabling-ssl.html).

## Generate a self-signed certificate
Sitecore Fundamentals module has a task for generating self-signed certificate and export certificate to the _crt_ file.
In each installation package, you can find a file _xconnect-createcert.json_ This file can be used to generate a self-signed certificate and install the certificate on the local system.

```PowerShell
#create and install certificate for Solr
$certParams = @{    
    Path = "C:\xconnect-createcert.json" 
    CertificateName = "solr.local" 
} 
Install-SitecoreConfiguration @certParams -Verbose 
```
The output from the execution of _xconnect-createcert.json_ is the following:

<img src="https://s3.eu-central-1.amazonaws.com/lets-share.senktas.net/images/GitHub/certificates.jpg" width="400">

![Certificate Storage](https://s3.eu-central-1.amazonaws.com/lets-share.senktas.net/images/GitHub/certificates1.jpg)
![Certificate Storage](https://s3.eu-central-1.amazonaws.com/lets-share.senktas.net/images/GitHub/certificates2.jpg)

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

First, we need to define parameters for our script
```JSON
 "Parameters": {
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
  }
```

Next, we have to create a one-liner script. This script:
*  will find a proper certificate in provided certification storage
*  export certificate to file and encrypt with provided password

Please notice that script is flexible `where $Property -eq $Value`. You can use any certificate property to find a proper certificate. By default _FriendlyName_ is used, but for example, you can use _Thumbprint_, _Subject_ or other properties available in certificate object.

```PowerShell
Get-ChildItem $CertStoreLocation | where $Property -eq $Value | Export-PfxCertificate -FilePath $PfxFile -Password (ConvertTo-SecureString -String $CertPassword -Force -AsPlainText) | Out-Null
```

Now, let's wrap up a script as SIF task:
```JSON
"Tasks": {
    "Export-Certificate": {
      "Type": "ScriptBlock",
      "Params": {
        "Script": "PARAM($CertStoreLocation,$Property,$Value,$PfxFile,$CertPassword) Get-ChildItem $CertStoreLocation | where $Property -eq $Value | Export-PfxCertificate -FilePath $PfxFile -Password (ConvertTo-SecureString -String $CertPassword -Force -AsPlainText) | Out-Null",
        "Arguments": [ "[parameter('CertStoreLocation')]", "[parameter('Property')]", "[parameter('Value')]", "[parameter('PfxFile')]", "[parameter('CertPassword')]" ]
      }
    }
  } 
```

The JSON file ready to download and use is available here [export-pfxcertificate.json](https://github.com/SoftServeInc/SitecoreInstallExtensions/blob/master/Configuration/export-pfxcertificate.json)

You should configure script and use as on example below:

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


