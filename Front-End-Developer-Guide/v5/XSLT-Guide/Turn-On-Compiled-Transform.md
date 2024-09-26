# Compiled Transform Overview

The compiled transform process takes all XSLT files, including any referenced or included files, and compiles them into a DLL for improved performance.

## Important Considerations

There are a few nuances to be aware of, as compiled transforms handle certain aspects of HTML differently—especially self-closing tags.

For instance, the following HTML:

`<div></div>`

will be compiled into:

`<div/>`

This can break HTML structure, so we need to ensure that the XSLT compensates by inserting a space inside empty tags. You can resolve this issue by using either of the following in your XSLT:

`<div>&#160;</div>`  (Non-breaking space)

or

`<div><xsl:text> </xsl:text></div>`  (Explicit space)

These will compile correctly as:

`<div> </div>`

and prevent any issues with malformed HTML.

## Testing Best Practices

Always thoroughly test your XSLT changes locally before deploying them. Any changes to `/ewcommon` or `/ptn` directories should be tested in compiled mode prior to going live.

When testing, view the source code and search for `/>`. You can safely ignore tags like `<img/>` and `<br/>`, but other self-closing tags may indicate a problem that needs fixing.

## Recompiling Steps

To recompile XSLTs, follow these steps:

1. In `protean.web.config`, locate the `compiledTransform` setting and set it to **off**.
2. Touch the `web.config` file to restart the app.
3. Navigate to the `/xsltc` folder and delete all its contents.
4. Go back to `protean.web.config` and set the `compiledTransform` setting to **on**.
5. Touch the `web.config` file again to restart the app.
6. Optionally, run a rebundle for good measure.

## Recompiling Locally

When testing locally, you can force a recompile by appending `/?recompile=true` to your URL. However, be aware that this will revert back to the original XSLT when the app pool is reset, so avoid using this method on live environments.

---

- [Back to XSLT Guide](/Front-End-Developer-Guide/v5/XSLT-Guide)

---
