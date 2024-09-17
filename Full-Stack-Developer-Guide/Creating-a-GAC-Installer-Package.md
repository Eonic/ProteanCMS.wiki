First install the Wix installer addon for visual studio

https://wixtoolset.org/


Ensure that the development team are happy with the latest committed build, 
and have tested all new features locally.

Open the ProteanCMS/ProteanCMSInstaller.sln solution in visual studio.

Make sure you have got the latest PULL from GIT

Open V5Demo or ProteanCMS project locally and ensure the project builds and everything looks OK.

Back to the ProteanCMSInstaller project you need to update the version numbers to 6.0.X.0 where X is the new version in the following files:

- Protean.Providers.Messaging.CampaignMonitor / Properties Pages / Assembly Information (this is usually the new version already as does not autoincrement)

- Protean.Tools / Properties Pages / Assembly Information

- Protean.Tools.Csharp / Properties Pages / Assembly Information

- ProteanCMS / Properties Pages / Assembly Information

- ProteanCMS.Installer > Product.wsx

- ProteanCMS.Intaller.Actions > CustomAction.vb

There should be 6 files update and please ensure they are all saved.

Swicth from Debug to Release mode.

At Solution right click and go BUILD SOLUTION

Check it completes without errors. (Should show 6 succeeded because 6 would need to be recompiled as 6 have changes)

AppStart and ReplaceProvider do not need to change.


Now we run the installer locally.

D:\HostingSpaces\DevOpsGit\GACInstaller\bin\Release

Check the version number is updated.
In
C:\Windows\Microsoft.NET\assembly\GAC_MSIL\ProteanCMS

Run a local site and check the version number

<meta name="generator" content="ProteanCMS, Version=6.0.22.0, Culture=neutral, PublicKeyToken=0e5e11efc3341916">

Because the installer should override all eariler version numbers in local projects, to debug code you will now need a later version than the installer version.

If all is good we can install on live.

OK now to Commit and Push to GIT.

Upload via FTP to server.

Run on Server

Check the version of newtonsoft in the machine .config is 8.0.0.0

Recently needed to copy up ProteanCMS files

---

- [Back to Full Stack Developer Guide](/Full-Stack-Developer-Guide)

---