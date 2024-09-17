If the site does not have an admin/adminmenu.xml file create it with the following:

```
<AdminMenu>
	<MenuItem name="Admin Home" cmd="AdmHome" display="true">
		  <Module name="Trade Applications For Approval" template="SingleMetric" jsonURL="/ewapi/Cms.Admin/QueryValue?query=TradeApplications" url="/?ewCmd=ListUsers&amp;parid=2902"/>
        </MenuItem>
</AdminMenu>
```
Where "Trade Applications For Approval" is the name of the box on the dashboard and "TradeApplications" is the name of a protean.cms.config setting that contains the name of a stored procedure. We do not want to pass the name of a stored procedure through for security reasons.

The stored procedure should return a single value.

The URL contains a direct shortcut to the relevant page within the CMS.

The following stored proceedure returns the number of users in a group with an ID of 2902


```
CREATE PROCEDURE spTradeApplications 
AS
BEGIN
	SET NOCOUNT ON;
	SELECT count(nDirParentId) from tblDirectoryRelation where nDirParentId = 2902
END
GO
```

---

- [Back to ProteanCMS Version 5](/Front-End-Developer-Guide/v5)

---

