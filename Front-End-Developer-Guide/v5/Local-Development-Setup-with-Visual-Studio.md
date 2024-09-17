First Clone ProteanCMS to D:/HostingSpaces/ProteanCMS
and 
ProteanCMS-AddOns to D:/HostingSpaces/ProteanCMS-AddOns

Open ProteanCMS.Sln in Visual Studio.

In the package manager console run...

`Update-Package -reinstall`

This will get all the lastest 3td Party Packages.



Now you can create the solution

In Visual Studio create a blank solution file and save in 

D:\HostingSpaces\YourClients\clientname

Add website to to Solution

Add Existing Project: 

- D:\HostingSpaces\ProteanCMS\Assemblies\Protean.Tools

- D:\HostingSpaces\ProteanCMS\Assemblies\Protean.Tools.Csharp

- D:\HostingSpaces\ProteanCMS\Assemblies\ProteanCMS
 
Add any Providers found in e.g.

- D:\HostingSpaces\ProteanCMS Addons\Providers\Messaging\CampaignMonitor

Add References to the website

Project Dependencies (wwwroot dependent on ewCommon) (ewcommon depends on Tools/CMS) (CMS on Tools)

Build

Commit the solution and the files.

If you want to reinstall the packages to the same versions as were previously installed then you can use the -reinstall argument with Update-Package command.
Update-Package -reinstall
You can also restrict this down to one project.
Update-Package -reinstall -Project YourProjectName

---

- [Back to ProteanCMS Version 5](/Front-End-Developer-Guide/v5)

---
