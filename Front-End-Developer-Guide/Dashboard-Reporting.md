If the site does not have an admin/adminmenu.xml file create it with the following:

```
<AdminMenu>
	<MenuItem name="Admin Home" cmd="AdmHome" display="true">
		  <Module name="Trade Applications For Approval" template="SingleMetric" jsonURL="/ewapi/Cms.Admin/QueryValue?query=TradeApplications" url="/?ewCmd=ListUsers&amp;parid=2902"/>
        </MenuItem>
</AdminMenu>
```
Where "TradeApplications" is the name of a protean.cms.config setting that contains the name of a stored proceedure. We do not want to pass the name of a stored proceedure through for security reasons.

The stored proceedure should return a single value.

The URL contains a direct shortcut to the relevent page within the CMS.
