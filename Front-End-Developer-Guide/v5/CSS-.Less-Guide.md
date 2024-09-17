The CSS for a ProteanCMS website is divided into two areas.

The CSS required for the site and the CSS required for the admin system.

Both are using bootstrap 3 and .less

For more information go to 

https://lesscss.org/

https://getbootstrap.com/docs/3.3/

ProteanCMS and the XSLT have a built in .Less processor.

In debug the website runs a .Less file through a server side handler that take the .Less file and outputs the CSS result in real time.

In Live the system checks if a cached .css file exists that is not too old and if not then it will process the less and save it as css. This is an XSLT bespoke function.

The XSLT function name is BundleCSS.

The CSS for the website theme is in

/ewthemes/themefolder/css/bootstrapbase.less

This contains all the references to the Bootstrap files and any bespoke .less required for this theme.

/ewthemes/themefolder/css/variables.less

Is a copy of the bootstrap variables file to allow us to have theme settings for this theme.

---

- [Back to ProteanCMS Version 5](/Front-End-Developer-Guide/v5)

---

