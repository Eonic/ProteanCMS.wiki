# Cart 

---

## Currency
```xml
<xsl:variable name="currency">
	<xsl:choose>
		<xsl:when test="/Page/Cart">
			<xsl:value-of select="/Page/Cart/@currency"/>
		</xsl:when>
		<xsl:otherwise>GBP</xsl:otherwise>
	</xsl:choose>
</xsl:variable>
```

---

## Currency Code
```xml
<xsl:variable name="currencyCode">
	<xsl:choose>
		<xsl:when test="/Page/Cart">
			<xsl:value-of select="/Page/Cart/@currency"/>
		</xsl:when>
		<xsl:otherwise>GBP</xsl:otherwise>
	</xsl:choose>
</xsl:variable>
```

---

## Currency Symbol
```xml
<xsl:variable name="currencySymbol">
	<xsl:choose>
		<xsl:when test="/Page/Cart">
			<xsl:value-of select="/Page/Cart/@currencySymbol"/>
		</xsl:when>
		<xsl:otherwise>£</xsl:otherwise>
	</xsl:choose>
</xsl:variable>
```

---

## Query Symbol
```xml 
<xsl:variable name="querySymbol">
	<xsl:choose>
		<xsl:when test="/Page/@adminMode">&amp;</xsl:when>
		<xsl:otherwise>?</xsl:otherwise>
	</xsl:choose>
</xsl:variable>
```

---

## Page Language
```xml
<xsl:variable name="pageLang">
	<xsl:choose>
		<xsl:when test="/Page/Contents/Content[@name='XmlLang']">
			<xsl:value-of select="Contents/Content[@name='XmlLang']"/>
		</xsl:when>
		<xsl:when test="@userlang and @userlang!=''">
			<xsl:value-of select="@userlang"/>
		</xsl:when>
		<xsl:otherwise>
			<xsl:value-of select="@translang"/>
		</xsl:otherwise>
	</xsl:choose>
</xsl:variable>
```
---

[Back to Functions.xsl](/Front-End-Developer-Guide/v5/XSLT-Guide/Functions.xsl)

---