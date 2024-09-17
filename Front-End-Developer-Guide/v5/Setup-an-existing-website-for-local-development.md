IIS

Create your site in IIS at the following location:

yourdrive:\HostingSpaces\ClientSites\ClientName-gitrepo-\wwwroot.

Clone the website from GIT, if no Git Repo create a new one and copy the wwwroot down from the live webserver.

1_add_web_site.gif

Ensure you have a copy of ProteanCMS in HostingSpaces/ProteanCMS
First of all we need to run this on the cmd line in admin mode... Only once per machine
mklink /d D:\HostingSpaces\ewcommon_v5-1 D:\HostingSpaces\ProteanCMS\wwwroot\ewcommon

Map the ewcommon directory: IIS Manager for your site - View Applications - Add Applications - Alias: ewcommon - Physical path: yourdrive:\HostingSpaces\ewcommon - OK.

if we are in protean6 sites then replace ewcommon for ptn

Edit your hosts file (C:\Windows\system32\drivers\etc\hosts) in Notepad or similar and add the following on a new line to give you a local name: 127.0.0.1 clientsite.co.uk.

Or download and use the Host File Editor software to do this.

Once this is done you should be able to open the website solution in Visual studio (Admin Mode) and debug.

---

- [Back to ProteanCMS Version 5](/Front-End-Developer-Guide/v5)

---