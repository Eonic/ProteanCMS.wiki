**Basic page creation workflow:**

A request comes from the client we use the URLRewrite to pass all page requests to the default.ashx file for the site and pass the path requested as a parameter.

We take the path and query the database to get the pageId for the page requested.

We use the pageID to return XML containing all the data for rendering on the page.

We then parse the XML against XSLT templates to translate the page into HTML.

We then return the HTML for the page in our response.


