# Replace String    
```
<xsl:call-template name="replace-string">
   <xsl:with-param name="replace">-</xsl:with-param>
   <xsl:with-param name="with">_</xsl:with-param>
   <xsl:with-param name="text">
     <xsl:value-of select="$ref"/>
   </xsl:with-param>
</xsl:call-template>
```
