# Dates

```xml
<xsl:variable name="today" select="/Page/Request/ServerVariables/Item[@name='Date']/node()"/>
<xsl:variable name="currentYear" select="substring($today,1,4)"/>
<xsl:variable name="currentMonth" select="substring($today,6,2)"/>
<xsl:variable name="currentDay" select="substring($today,9,2)"/>
```
---

[Back to Functions.xsl](/Front-End-Developer-Guide/v5/XSLT-Guide/Functions.xsl)

---
