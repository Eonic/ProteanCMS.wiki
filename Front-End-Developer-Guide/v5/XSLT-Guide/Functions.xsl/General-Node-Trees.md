# General Node Trees

---

## pages
```xml
<xsl:variable name="page" select="/Page"/>
```

---

## pageId
```xml
<xsl:variable name="pageId" select="/Page/@id"/>
```

---

## artId
```xml
<xsl:variable name="artId" select="number(concat(0,/Page/Request/QueryString/Item[@name='artid']))"/>
```

---

## appPath
```xml
<xsl:variable name="appPath">
	<xsl:choose>
		<xsl:when test="/Page/Request/ServerVariables/Item[@name='APPLICATION_ROOT']/node()!=''">
			<xsl:value-of select="/Page/Request/ServerVariables/Item[@name='APPLICATION_ROOT']/node()"/>
		</xsl:when>
		<xsl:otherwise>
			<xsl:text>/</xsl:text>
		</xsl:otherwise>
	</xsl:choose>
</xsl:variable>
```

---

## menu
```xml
<xsl:variable name="menu" select="/Page/Menu"/>
```

---

## cart
```xml
<xsl:variable name="cart" select="/Page/Cart"/>
```

---

## cartPage
```xml
<xsl:variable name="cartPage" select="/Page/Cart[@type='order']/Order/@cmd!=''"/>
```

---

## adminMode
```xml
<xsl:variable name="adminMode" select="/Page/@adminMode"/>
```

---

## currentPage
```xml
<xsl:variable name="currentPage" select="/Page/Menu/descendant-or-self::MenuItem[@id=/Page/@id]"/>
```

---

## sectionPages
```xml
<xsl:variable name="sectionPage" select="/Page/Menu/MenuItem/MenuItem[descendant-or-self::MenuItem[@id=/Page/@id]]"/>
<xsl:variable name="subSectionPage" select="/Page/Menu/MenuItem/MenuItem/MenuItem[descendant-or-self::MenuItem[@id=/Page/@id]]"/>
<xsl:variable name="subSubSectionPage" select="/Page/Menu/MenuItem/MenuItem/MenuItem/MenuItem[descendant-or-self::MenuItem[@id=/Page/@id]]"/>
<xsl:variable name="subSubSubSectionPage" select="/Page/Menu/MenuItem/MenuItem/MenuItem/MenuItem/MenuItem[descendant-or-self::MenuItem[@id=/Page/@id]]"/>
<xsl:variable name="subSubSubSubSectionPage" select="/Page/Menu/MenuItem/MenuItem/MenuItem/MenuItem/MenuItem/MenuItem[descendant-or-self::MenuItem[@id=/Page/@id]]"/>
```

---

## Match Height Tree Type
```xml
<xsl:variable name="MatchHeightType" select="'matchHeight'"/>
```

---

## Gutter Widths
```xml
<xsl:variable name="GutterWidth" select="'20'"/>
<xsl:variable name="GutterWidthLg" select="'30'"/>
```

---

## Responsive Image Sizes
```xml
<xsl:variable name="responsiveImageSizes">off</xsl:variable>
```

## SiteURL
```xml
<xsl:variable name="siteURL">
	<xsl:variable name="baseUrl">
		<xsl:call-template name="getXmlSettings">
			<xsl:with-param name="sectionName" select="'web'"/>
			<xsl:with-param name="valueName" select="'BaseUrl'"/>
		</xsl:call-template>
	</xsl:variable>
	<xsl:variable name="cartSiteUrl">
		<xsl:call-template name="getXmlSettings">
			<xsl:with-param name="sectionName" select="'cart'"/>
			<xsl:with-param name="valueName" select="'SiteURL'"/>
		</xsl:call-template>
	</xsl:variable>
	<xsl:choose>
		<xsl:when test="$cartSiteUrl!=''">
			<xsl:value-of select="$cartSiteUrl"/>
		</xsl:when>
		<xsl:otherwise>
			<xsl:choose>
				<xsl:when test="$baseUrl!=''">
					<xsl:value-of select="$baseUrl"/>
				</xsl:when>
				<xsl:otherwise>
					<xsl:value-of select="/Page/Request/ServerVariables/Item[@name='SERVER_NAME']"/>
					<xsl:if test="/Page/Request/ServerVariables/Item[@name='SERVER_PORT'] != '80' and  /Page/Request/ServerVariables/Item[@name='SERVER_PORT'] != '443'">
						<xsl:text>:</xsl:text>
						<xsl:value-of select="/Page/Request/ServerVariables/Item[@name='SERVER_PORT']"/>
					</xsl:if>
				</xsl:otherwise>
			</xsl:choose>
		</xsl:otherwise>
	</xsl:choose>
</xsl:variable>
```

---

## Site Name
```xml
<xsl:variable name="sitename">
	<xsl:choose>
		<xsl:when test="$siteURL=''">
			<xsl:text>http</xsl:text>
			<xsl:if test="$page/Request/ServerVariables/Item[@name='HTTPS']='on'">s</xsl:if>
			<xsl:text>://</xsl:text>
			<xsl:value-of select="$page/Request/ServerVariables/Item[@name='SERVER_NAME']"/>
		</xsl:when>
		<xsl:otherwise>
			<xsl:value-of select="$siteURL"/>
		</xsl:otherwise>
	</xsl:choose>
</xsl:variable>
```

---

## href
```xml
<xsl:variable name="href">
	<xsl:choose>
		<xsl:when test="/Page/ContentDetail">
			<xsl:apply-templates select="/Page/ContentDetail/Content" mode="getHref"/>
		</xsl:when>
		<xsl:otherwise>
			<xsl:apply-templates select="$currentPage" mode="getHref"/>
		</xsl:otherwise>
	</xsl:choose>
</xsl:variable>
```

---

## Script Version
```
<xsl:variable name="scriptVersion" select="'2'"/>
```

---

## ewCmd
```xml
<xsl:variable name="ewCmd" select="/Page/Request/QueryString/Item[@name='ewCmd']/node()"/>
```

---

[Back to Functions.xsl](/Front-End-Developer-Guide/v5/XSLT-Guide/Functions.xsl)

---