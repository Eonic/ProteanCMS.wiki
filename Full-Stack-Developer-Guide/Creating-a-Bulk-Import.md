## Prerequsites

Make sure that you have the latest version of ProteanCMS.

Make sure that you have the latest version of the mySQL ProteanCMS provider.

---

## Adding the mySQL base provider

Add the mySQL provider to the project in visual studio.

Within web.config add the database provider like the example as shown below.
```xml
<protean>
        <databaseProviders>
	        <providers>
		         <add name="MySQL" type="Protean.Providers.Database.MySQL, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" />
	        </providers>
        </databaseProviders>
<protean/>
```

Next you're going to want to create a new 

Finally, add a reference to the new mySQL database provider to the website.

---

# Creating the Bulk Import

Within the xsl file located in the root of the project create the folder `import`.

Add an xml file in the newly created import folder with a suitable name. For example, `[bulkImportName].xsl`.

To start the newly created file let's add the following code to file.
```xml

```

You're also going to want to create a new XML file named `ImportManifest.xml` within the import folder.

Let's add the following code to the newly created `ImportMainfest.xml` to start it off.
```xml
<?xml version="1.0" encoding="utf-8"?>
<Imports>
  <ImportGroup name="Imports">
    <Import name="[BulkImportName]" xslFile="[bulkImportName].xsl" importDoc="XML">[BulkImportName]</Import>
  </ImportGroup>
</Imports>
```

You're going to want to want to replace the `[BulkImportName]` fields with suitable names that relate to the type of bulk import that you're doing.  

Now you're bulk import should be visible within ProteanCMS 