If you are modifying an Content/directory Xform for a specific contenttype to include additional nodes in the XML schema you will need to add those additional empty nodes to the existing XML content in the database.

We have a tool to do this in the setup area.

Admin > Setup > Maintenance > Upgrade Content

You need to create an XSLT to run against each content item to perform the upgrade. Examples are found here

/ewcommon/xsl/upgrades

These are ones created in the past to upgrade earlier versions of ProteanCMS.

Select the content Type, select the Xslt file

first test using Show Xml which will display the first 50 records before and after the XSLT transform, if you are happy with this do again with the Save Changes option selected.

---

- [Back to xForms Guide](/Front-End-Developer-Guide/v5/xForms-Guide)

---
