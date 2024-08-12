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
