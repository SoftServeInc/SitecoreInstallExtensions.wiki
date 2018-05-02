Each time when we want to deploy Sitecore we have to collect all required files and provide those file to the servers where installation process will be run.

You can imagine downloading files from https://dev.sitecore.net/Downloads.aspx is not the most effective way.
That's why we decide to add support for a _common storage_ as installation files repository. It can be a local server, Azure Storage or AWS S3 Service. 


How to create file list for download:
```Powershell
dir | % { """9u1\\$_.Name""," }
```