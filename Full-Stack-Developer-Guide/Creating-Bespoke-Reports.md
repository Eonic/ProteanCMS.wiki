##Prerequisites

You have the most recent version of ProteanCMS and your project downloaded.

##Creating the Reports Directory

Make sure that you have the directory 'Admin/xForms/Reports' created.

Copy over another report xform to use as a template into the newly created directory. For example, EmailOptOuts. 

If you have no other file to use as a template you can use this as a starting point:
```xml
<?xml version="1.0" encoding="utf-8"?>
<Content type="xform" name="EditContent">
	<model>
		<instance>
			<Query name="[ReportName]" storedProcedure="[FileName]" logActivity="true" output="csv" filePrefix="" fileUID="log"/>
		</instance>
		<submission id="[SubmissionName]" action="/ewcommon/tools/export.ashx?ewcmd=Reports&amp;ewCmd2=[ReportName]" method="post" event="return form_check(this)"/>
		<bind nodeset="Query">
			<bind id="format" nodeset="@output" required="true()" type="string"/>
		</bind>
	</model>
	<group ref="OrderDownload" class="2col">
		<label>Email Opt Outs</label>
			<group>
				<select1 bind="format" appearance="minimal" class="required">
					<label>Output Format</label>
					<item>
						<label>CSV</label>
						<value>csv</value>
					</item>
					<item>
						<label>Excel</label>
						<value>xls</value>
					</item>
					<item>
						<label>Raw XML</label>
						<value>rawxml</value>
					</item>
					<value/>
				</select1>
			</group>
	</group>
	<group ref="SubmitDownload" class="inline">
		<submit submission="" ref="ewSubmitOptOuts" class="principle">
			<label>Download OptOuts</label>
		</submit>
	</group>
</Content>
```

If you have used the template above remember to replace the names with something...

##Creating Sort Procedure

Navigate to the SQL database for the current project.

Create a new procedure, here we're going to be getting all of the columns that we're going to be exporting as a download.

Select all from the tblContent where the type of item is what you're wanting to export and isolate the columns that you want. 

In my example here I'm going to be using products. This example will only send me the 
```sql
CREATE PROCEDURE dbo.spProductExport
	-- Add the parameters for the stored procedure here
 
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;
 
        -- Insert statements for procedure here
	SELECT c.nContentKey as ID,
	c.cContentName as ProductName,
 
	a.nStatus as Active from tblContent c 
	inner join tblAudit a on c.nAuditId = a.nAuditKey
	where cContentSchemaName = 'Product'
END
GO
```

##Editing the Procedure

Next we're going to edit our procedures that we can extract all of the elements located in our XML that we want to display in our export. We do this by casting the string as an XML and use the 'local-name' to search for the correct attributes within 'cContentXmlDetail'. Finally, we set the header.

```sql
ALTER PROCEDURE dbo.spProductExport
	-- Add the parameters for the stored procedure here
 
AS
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;
 
    -- Insert statements for procedure here
	SELECT c.nContentKey as ID,
	c.cContentName as ProductName,
 
	cast(c.cContentXmlDetail as xml).value('/*[local-name()="Content"][1]/*[local-name()="StockCode"][1]', 'nvarchar(50)')  as StockCode,			
	cast(c.cContentXmlDetail as xml).value('/*[local-name()="Content"][1]/*[local-name()="Manufacturer"][1]', 'nvarchar(50)')  as Manufacturer,
	cast(c.cContentXmlDetail as xml).value('/*[local-name()="Content"][1]/*[local-name()="Prices"][1]/*[local-name()="Price" and @type="rrp"][1]', 'nvarchar(50)')  as RRP,
	cast(c.cContentXmlDetail as xml).value('/*[local-name()="Content"][1]/*[local-name()="Prices"][1]/*[local-name()="Price" and @type="sale"][1]', 'nvarchar(50)')  as Sale,
	cast(c.cContentXmlDetail as xml).value('/*[local-name()="Content"][1]/*[local-name()="ShortDescription"][1]', 'nvarchar(800)')  as Summary,
	cast(c.cContentXmlDetail as xml).value('/*[local-name()="Content"][1]/*[local-name()="Body"][1]', 'nvarchar(max)')  as Description,
	a.nStatus as Active from tblContent c 
	inner join tblAudit a on c.nAuditId = a.nAuditKey
	where cContentSchemaName = 'Product'
END
GO
```

##Testing the Report

Now that it is created, you're going to want to run your project and navigate to the admin page.

Select Reports and the report that you've just created.

Now select the type of file that you would like and select download.

Congratulations you've created you're report!

