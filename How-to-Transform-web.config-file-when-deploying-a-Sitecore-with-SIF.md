### How to: Transform web.config file when deploying a Sitecore with SIF

Sitecore supports great [patching](https://doc.sitecore.net/sitecore_experience_platform/developing/developing_with_sitecore/customizing_server_configuration/use_a_patch_file_to_customize_the_sitecore_configuration) mechanism, and there is no need to modify original Sitecore configuration files. Using patch files is the best practice, but patching is only available for Sitecore settings. If you want to apply changes for web.config you should use [configuration file transformation.](https://msdn.microsoft.com/en-us/library/dd465326(v=vs.110).aspx)

The first step is to create a transform file. This file should have xdt extension.
Here is an example of an xdf file. That transformation should be applied if you want to integrate Sitecore with Dynamics CRM.
For more info see Dynamics CRM Connect 2.0.1 Installation Guide
```XML
<configuration 
	xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
	<runtime>
		<assemblyBinding 
			xmlns="urn:schemas-microsoft-com:asm.v1">
			<dependentAssembly xdt:Transform="Insert">
				<assemblyIdentity name="Microsoft.Xrm.Sdk" publicKeyToken="31bf3856ad364e35" culture="neutral" />
				<bindingRedirect oldVersion="0.0.0.0-8.0.0.0" newVersion="8.0.0.0" />
			</dependentAssembly>
			<dependentAssembly xdt:Transform="Insert">
				<assemblyIdentity name="Microsoft.Crm.Sdk.Proxy" publicKeyToken="31bf3856ad364e35" culture="neutral" />
				<bindingRedirect oldVersion="0.0.0.0-8.0.0.0" newVersion="8.0.0.0" />
			</dependentAssembly>
		</assemblyBinding>
	</runtime>
</configuration>
```

The next step is to create a [SIF](https://dev.sitecore.net/Downloads/Sitecore_Installation_Framework.aspx) 
task _TransformXmlDoc_. This task will transform all configuration files from _RootDirectoryPath_ and will apply the transformation from xdt files from _XdtDirectory_. And that's all.

```json
"Transform-WebConfig": {
    "Type": "TransformXmlDoc",
    "Params": {
        "RootDirectoryPath": "[variable('Site.PhysicalPath')]",
        "XdtDirectory": "[parameter('LocalStorage')]"
    }
}
```