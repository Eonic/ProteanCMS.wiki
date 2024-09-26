# Widths

This section defines several variables related to the layout and styling of elements in terms of width and padding. These variables can be used to ensure consistent layout dimensions across the website.

---

### fullwidth

**Description:** This variable sets the full width of the layout, commonly used to define the overall container size in pixels.

```xml
<xsl:variable name="fullwidth" select="'960'"/>
```

---

### navwidth

**Description:** This variable sets the width of the navigation area, often used for sidebars or menus.

```xml
<xsl:variable name="navwidth" select="'200'"/>
```

---

### boxpad

**Description:** This variable defines the padding inside boxes or containers, helping to control spacing within elements.

```xml
<xsl:variable name="boxpad" select="'15'"/>
```

---

### colpad

**Description:** This variable defines the padding between columns, controlling the horizontal space between elements in a grid or layout.

```xml
<xsl:variable name="colpad" select="'20'"/>
```

---

### jqueryVer

**Description:** This variable specifies the jQuery version being used, which can be important for compatibility and ensuring the right version of the library is loaded.

```xml
<xsl:variable name="jqueryVer" select="'1.11'"/>
```

---

[Back to Functions.xsl](/Front-End-Developer-Guide/v5/XSLT-Guide/Functions.xsl)

---
