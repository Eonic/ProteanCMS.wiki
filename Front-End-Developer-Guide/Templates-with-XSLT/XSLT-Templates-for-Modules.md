So there are 3 key templates for displaying code related to modules

<xsl:template select="Content[moduleType='xxx']" mode="displayBrief">

... the code to display the html for the module

</xsl:template>

<xsl:template select="Content[moduleType='xxx']" mode="headerOnlyContentJS">

... the code to display anything related in the header like preload instructions

</xsl:template>

<xsl:template select="Content[moduleType='xxx']" mode="ContentJS">

... the code to display javascript for the module this will either show in the header or footer depending on other settings.

</xsl:template>