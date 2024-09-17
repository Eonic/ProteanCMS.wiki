Form Validation

http://formvalidation.io/

http://formvalidation.io/validators/

Add Bootstrapbase.less

```
@import url("../../../ewcommon/js/jquery/formvalidation/dist/css/formValidation.min.css");
```

This section needs to go in the standard.xsl in the bundele.js section

```
<xsl:text>~/ewcommon/js/jquery/formvalidation/dist/js/formValidation.min.js,</xsl:text>       
<xsl:text>~/ewcommon/js/jquery/formvalidation/dist/js/framework/bootstrap.min.js,</xsl:text>
```

 
In Themespecific.js add the following

```
$('#RequestQuote.validate-clientside').formValidation()
```
 
Add class="validate-clientside" to the submission line 
```
<submission method="post" action="/" id="RequestQuote" event="return form_check(this);"  class="validate-clientside"/>
```
Then it’s a case of add the correct data-fv  attribute to the input line:

```
<input bind="Email" class="required" 
data-fv-notempty="true" 
data-fv-notempty-message="The email is required" 
data-fv-emailaddress="true" 
data-fv-emailaddress-message="The input is not a valid email address">
    <label>Email</label>
</input>
```

---

- [Back to xForms Guide](/Front-End-Developer-Guide/v5/xForms-Guide)

---
