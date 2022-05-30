Modules are features within the CMS that can be placed on blocks within pages.

Every module is organised into a folder and they can have several locations within the system.

/ptn/core/modules - These are essential modules every website must use

/ptn/modules - These are optional modules that every website has access to by default but these can be cherry picked for performance on larger projects

/modules/ - Where you can place local bespoke modules or modules you have overridden.

Module folders will contain the following files

manifest.xml - XML containing the configuration details of the module and contentTypes it uses.

form.xml - XForms for the module/content type usually named after the content type and specified in the manifest.xml

style.scss - Any css required for the module

Any Images or javascript used within the module

