**IIS**

Create your site in IIS at the following location: 

yourdrive:\HostingSpaces\ClientSites\ClientName-gitrepo-\wwwroot.

![1_add_web_site.gif](/.attachments/1_add_web_site-57ffd0f2-6c0b-4681-9095-62d0ba040ec5.gif)

We recommending using the following mappings to ease the setup of common mappings

First of all we need to run this on the cmd line in admin mode... Only once per machine

mklink /d D:\HostingSpaces\ewcommon_v5-1 D:\HostingSpaces\ProteanCMS\wwwroot\ewcommon

Map the ewcommon directory: IIS Manager for your site - View Applications - Add Applications - Alias: ewcommon - Physical path: yourdrive:\HostingSpaces\ewcommon - OK.

Edit your hosts file (C:\Windows\system32\drivers\etc\hosts) in Notepad or similar and add the following on a new line to give you a local name: 127.0.0.1 clientsite.co.uk.

SQL
In SQL 2008, create a database username and password with SQL authentication.

Point your web browser to http://clientsite.co.uk/ewcommon/setup.  Fill in any fields not automatically populated and click Continue to set up the database and copy files into place (this may take a few moments).

Open the properties of the SQL login you just created, select the User Mapping page, and tick the box next to the name of the database that was just created.  Tick the box next to the db_owner role.

Finish
Click Continue on the next page of the eonicweb 5 setup to populate the database.

Copy (Don't Map) the ewThemes directory to the wwwroot directory (and fix references) (might be copied automatically by setup?).

Log in to eonicweb with the username 'admin' and password 'buster'.  If login succeds the installation has been completed successfully.

---

- [Back to ProteanCMS Version 5](/Front-End-Developer-Guide/v5)

---

