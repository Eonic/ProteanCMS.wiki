In ewcommon/xsl/tools/Functions.XSL XSLT we have the following templates that take a comma separated list of .CSS .LESS or .SASS files (unlike BundleJS we only support a single file the .less or .sass files specify other files so multiple files is not needed here)

IE8 Mode splits the CSS files into multiple files to deal with outdated legacy browsers which limit the .CSS file size.

  
```
  <xsl:template name="bundle-css">
    <xsl:param name="comma-separated-files"/>
    <xsl:param name="bundle-path"/>
    <xsl:call-template name="render-css-files">
      <xsl:with-param name="list" select="ew:BundleCSS($comma-separated-files,$bundle-path)"/>
      <xsl:with-param name="ie8mode">
        <xsl:if test="(contains($userAgent, 'MSIE 7.0') or contains($userAgent, 'MSIE 8.0') or contains($userAgent, 'MSIE 9.0'))">
          <xsl:text>1</xsl:text>
        </xsl:if>
      </xsl:with-param>
    </xsl:call-template>
  </xsl:template>

  <xsl:template name="render-css-files">
    <xsl:param name="list" />
    <xsl:param name="ie8mode"/>
    <xsl:variable name="seperator" select="','"/>
    <xsl:variable name="newlist" select="concat(normalize-space($list),$seperator)" />
    <xsl:variable name="first" select="substring-before($newlist, $seperator)" />
    <xsl:variable name="remaining" select="substring-after($newlist, $seperator)" />
    <xsl:if test="$first!=''">
      <xsl:choose>
        <xsl:when test="(contains($userAgent, 'MSIE 7.0') or contains($userAgent, 'MSIE 8.0') or contains($userAgent, 'MSIE 9.0'))">
          <xsl:if test="$ie8mode='1'">
            <link rel="stylesheet" type="text/css" href="{$first}" />
          </xsl:if>
          <xsl:call-template name="render-css-files">
            <xsl:with-param name="list" select="$remaining" />
            <xsl:with-param name="ie8mode" select="'1'" />
          </xsl:call-template>
        </xsl:when>
        <xsl:otherwise>
          <link rel="stylesheet" type="text/css" href="{$first}{$bundleVersion}" />
        </xsl:otherwise>
      </xsl:choose>
    </xsl:if>
  </xsl:template>
```

This calls BundleCSS in ProteanCMS / Tools / xnltools.xsltextensions which contains bespoke XSLT functions created for ProteanCMS.

BundleCSS returns the filename and path of the complied .Less or .Sass as a CSS file.

If the site is in DEBUG mode we simply return the .less or .sass file to be processed via IIS handlers. Allowing for rapid degugging or changes to the .less / .sass.

If NOT in DEBUG mode
We check the application variables to see if this file has been created, if the filename is stored in the application variable we simply return the path and to the XSLT for rendering in html.

If the application variable is yet to save the filename of the .css file then we process the .less file.

Firstly we are using impersonation to ensure we can save to the file.

We have a csswebclient that calls the .less file and returns the .css which we save in the target location.

We then save the path in the applicationvariable ready for the next page request so we don't need to repeatingly call .less

---

- [Back to Bespoke XSLT Functions](/Full-Stack-Developer-Guide/Bespoke-XSLT-Functions)

---


