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