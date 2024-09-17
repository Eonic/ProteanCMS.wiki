Compiled transform take all of the XSLT files and takes all of the included files and compiles it in to a DLL that runs fast.

There are a few gotchas because compiled transform works slightly differently in terms of closing tags.

`<div></div>`

will compile to 

`<div/>`

which breaks html therefore we need to ensure XSLT allows for this and always inserts a space so

`<div>&#160;</div>` or `<div><xsl:text> </xsl:text></div>`

will compile to 

`<div> </div>`

which will not break the html.

Always test locally before going live when having made any XSLT changes. Any changes to /ewcommon or /ptn should be tested in compiled mode prior to deployment.

Whilst testing view source and look for "/>" you can ignore `<img/>` and `<br/>` tags but others will highlight issues.

To recompile follow these steps:

1. go to protean.web.config and find compiledTransform, change it to off.

1. go to web.config and touch the file to restart the app.

1. go to the /xsltc folder and delete all of the contents.

1. go to protean.web.config and find compiledTransform, change it to on.

1. go to web.config and touch the file to restart the app.

1. do a rebundle for good measure.


To recompile locally whilst testing you can use /?recompile=true however this will revert to the original XSLT when the app pool is reset so do not use this on live.

---

- [Back to XSLT Guide](/Front-End-Developer-Guide/v5/XSLT-Guide)

---
