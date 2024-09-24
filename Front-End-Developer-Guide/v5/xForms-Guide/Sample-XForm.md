```xml
<?xml version="1.0" encoding="utf-8"?>
<Content type="xform" name="EditContent">
	<model>
		<instance>
			<tblContent>
				<nContentKey/>
				<nContentPrimaryId/>
				<nVersion/>
				<cContentForiegnRef/>
				<cContentName/>
				<cContentSchemaName>NewsArticle</cContentSchemaName>
				<cContentXmlBrief>
					<Content>
						<Headline/>
						<PublishDate/>
						<Strapline/>
						<Images>
							<img class="thumbnail"/>
						</Images>					
					</Content>
				</cContentXmlBrief>
				<cContentXmlDetail>
					<Content>
						<Headline/>
						<PublishDate/>
						<Strapline/>
						<Body/>
						<Images>
							<img class="thumbnail"/>
							<img class="display"/>
						</Images>
					</Content>
				</cContentXmlDetail>
				<nAuditId/>
				<nAuditKey/>
				<dPublishDate/>
				<dExpireDate/>
				<dInsertDate/>
				<nInsertDirId/>
				<dUpdateDate/>
				<nUpdateDirId/>
				<nStatus>1</nStatus>
				<cDescription/>
			</tblContent>
		</instance>
		<submission id="EditContent" action="" method="post" event="return form_check(this)"/>
		<bind nodeset="tblContent">
			<bind id="cContentHeadline" nodeset="cContentName" required="true()" type="string"/>

			<bind id="dPublishDate" nodeset="dPublishDate" required="false()" type="string"/>
			<bind id="dExpireDate" nodeset="dExpireDate" required="false()" type="string"/>
			<bind id="nStatus" nodeset="nStatus" required="true()" type="string"/>
			<bind id="cDescription" nodeset="cDescription" required="false()" type="string"/>
			<bind nodeset="cContentXmlBrief/Content">
				<bind id="cContentHeadline" nodeset="Headline" required="true()" type="string"/>
				<bind id="dPublishDate" nodeset="PublishDate" required="false()" type="string"/>
				<bind id="cContentStrapline" nodeset="Strapline" required="false()" type="string"/>
        <!--bind id="cContentHeadline" nodeset="Images/img[@class='thumbnail']/@alt" required="false()" type="string"/-->
				<bind id="cContentThumbnail" nodeset="Images/img[@class='thumbnail']" required="false()" type="xml-replace"/>
			</bind>
			<bind nodeset="cContentXmlDetail/Content">
				<bind id="cContentHeadline" nodeset="Headline" required="true()" type="string"/>
				<bind id="dPublishDate" nodeset="PublishDate" required="false()" type="string"/>
				<bind id="cContentStrapline" nodeset="Strapline" required="false()" type="string"/>
				<bind id="cContentThumbnail" nodeset="Images/img[@class='thumbnail']" required="false()" type="xml-replace"/>	
				<bind id="cContentDetail" nodeset="Images/img[@class='display']" required="false()" type="xml-replace"/>		
				<bind id="cContentBody" nodeset="Body" required="false()" type="string"/>
			</bind>
      <bind id="dPublishDate" nodeset="dPublishDate" required="false()" type="string"/>
		</bind>
	</model>
	<group ref="EditContent" class="2col">
		<label>Edit News Article</label>
    <group class="ContentColumn1">
		  <group ref="Settings" class="leftSettings">
			  <input bind="nContentKey" class="hidden">
				  <label>ContentId</label>
			  </input>
			  <label>Settings</label>
			  <input bind="dPublishDate" class="calendar short">
				  <label>Publish Date</label>
			  </input>
			  <input bind="dExpireDate" class="calendar short">
				  <label>Expire Date</label>
			  </input>
			  <select1 bind="nStatus" appearance="full" class="required vshort">
				  <label>Status</label>
				  <item>
					  <label>Live</label>
					  <value>1</value>
				  </item>
				  <item>
					  <label>Hidden</label>
					  <value>0</value>
				  </item>
			  </select1>
			  <input bind="cDescription" class="short">
				  <label>Change Notes</label>
			  </input>
		  </group>
      <group ref="Content" class="Content">
        <label>Images</label>
        <input bind="cContentThumbnail" class="short pickImage">
          <label>Thumbnail</label>
        </input>
        <input bind="cContentDetail" class="short pickImage">
          <label>Picture</label>
        </input>
      </group>
    </group>
    <group class="ContentColumn2">
      <group ref="Content" class="Content">
        <label>Headline *</label>
        <input bind="cContentHeadline" class="required long">
        </input>
      </group>
      <group ref="Content" class="Content">
        <label>Strapline</label>
        <textarea bind="cContentStrapline" class="TextArea xhtml" rows="6" cols="70">
        </textarea>
      </group>
      <group ref="Content" class="Content">
        <label>Main Article</label>
			  <textarea bind="cContentBody" class="TextArea xhtml" rows="15" cols="70">
		    </textarea>
      </group>
    </group>
	</group>
	<group ref="submit" class="contentSubmit">
		<submit submission="" ref="ewSubmit" class="principle">
			<label>Save News Article</label>
		</submit>
	</group>
</Content>
```

---

- [Back to xForms Guide](/Front-End-Developer-Guide/v5/xForms-Guide)

---