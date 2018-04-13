Sitecore Install Framework requires [PowerShell](https://www.microsoft.com/en-us/download/details.aspx?id=54616) 5.1.

If your target operating system is Windows 10 or Windows Server 2016 than probably PowerShell 5.1 is already installed.
For sure for Windows Server 2012R2 or Windows 8.1 you have to install a new version of Powershell.

> Notice that after PowerShell installation your server or computer will be restarted.

> PowerShell version used in this example is dedicated for Windows 8.1 and Windows Server 2012R2

```PowerShell
# Check powershell version (SIF required powershell 5.1)
if( -not ($PSVersionTable.PSVersion.Major -ge 5 -and $PSVersionTable.PSVersion.Minor -ge 1) )
{
    #install Powershell 5.1 for Windows Server 2012R2
    $Source = 'https://download.microsoft.com/download/6/F/5/6F5FF66C-6775-42B0-86C4-47D41F2DA187/Win8.1AndW2K12R2-KB3191564-x64.msu'
    $destination = Join-Path $env:TEMP -ChildPath Win8.1AndW2K12R2-KB3191564-x64.msu

    Invoke-WebRequest -Uri $Source -OutFile $destination
    Start-Process -FilePath wusa.exe -Wait -ArgumentList "$destination /quiet"
}
```

