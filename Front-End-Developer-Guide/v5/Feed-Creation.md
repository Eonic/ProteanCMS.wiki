The ability to create feeds within ProteanCMS is built in.

Various feeds are found in

`/ewcommon/feeds/`

with corresponding XSLT files found in

`/ewcommon/xsl/feeds`

Those files can be copied locally to overide them

`/xsl/feeds`


XSLT filenames are determined by ????? Yogita to complete...

?contentType=product&xsl=slifeed



The content items are returned for the website in the standard XML that ProteanCMS uses, then the XSLT file converts them into the format required for the service consuming the feed.

This can be XML, or CSV or even JSON but the output needs to be coded using the XSLT template.

We also have rewrite rules stored in /rewriteMaps.config that give simple paths to these feeds.

---

- [Back to ProteanCMS Version 5](/Front-End-Developer-Guide/v5)

---