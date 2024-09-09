# Creating Bespoke Modules

Modules are features within the CMS that can be placed on blocks within pages.

Every module is organised into a folder and they can have several locations within the system.

/ptn/core/modules - These are essential modules every website must use

/ptn/modules - These are optional modules that every website has access to by default but these can be cherry picked for performance on larger projects

/modules/ - Where you can place local bespoke modules or modules you have overridden.

Module folders will contain the following files

manifest.xml - XML containing the configuration details of the module and contentTypes it uses.

form.xml - XForms for the module/content type usually named after the content type and specified in the manifest.xml

module.xsl - An xsl containing the handling of the data that is being passed through via the xForms within the same module. Usually named after the content type

style.scss - Any css required for the module

Any Images or javascript used within the module

---

## Prerequisites
Make sure that you have the latest version of ProteanCMS.

## Creating the Bespoke Module
Create a modules folder in the root of the website and create another folder within with the name of the bespoke module that you're creating.

The fastest way to start with the creation of a bespoke module is to copy an existing module that we have already created.

So to kick this off in this example let's copy the contents of the faq module located in `ptn\modules\faqs` and add it to the newly created folder within your imports as it is the simplest.

This should include:
- faq-list.xml
- FAQ.xml
- FAQList.xsl
- faqs.scss
- manifest.xml

After they have been copied into the folder that you have created you're going to want to start editing all these files and replacing any reference to `FAQ` to a related name that you've called you're bespoke module.

You're also going to want to make the changes to the file that is necessary for the information that's going to be imported.

As a warning, you're going to need to keep the name of `manifest.xml` but there will be names within that you will need to be changed to reflect the new naming scheme for the other files.

After you've made all of the necessary changes that you need you will need to navigate to the `InstalledModules.xsl` file so that the new module that you've created has been included. It should look something like this:
```xml
<xsl:import href="../modules/[BespokeModuleName]/[BespokeModuleName].xsl"/>
``` 

## Adding The Bespoke Module to The Page

Now that the module has been created it's time to add it to a page and test it. 

Firstly you're going to want to run your project and navigate to the page that you would like to add the module to. 

Once your on the page, in the main area you are going to want to select the edit button which will display all of the different items that you can add to your page. 

You now are going to select the bespoke module that you just created and add it to the page.

Congratulations you have now created and added a bespoke module to you web page!

---

# Editing Your Bespoke Module

## Templates

You can create templates in the xsl file of your document that you can then
