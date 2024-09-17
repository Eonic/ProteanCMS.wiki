# <group>
A group is a handy way of separating your xform in to sections so that they have headings, and overall by using them they improved the layout of forms, class attributes get passed through and can be used for CSS styling and layout see the bootstrap classes included in this example.

```
<group class="row">
    <label>Edit News Article</label>
    <group class="col-md-4">
	<group>
           <label>Settings</label>
	    ...
        </group>
    </group>
    <group class="col-md-8">
 	<group>
           <label>Content</label>
		...
        </group>
    </group>
</group>
```
Groups can have labels and the <label> tag is rendered as a group title


# Simple text Input

```
<input bind="cContentHeadline" class="required long">
     <label>Headline</label>
</input>
```

# Hidden Input

 
```
<input bind="nContentKey" class="hidden"/>
```

IF you required a input to be hidden just give the class = hidden and the control with not display to screen
 
# Date Input with Calendar Selector
This allows a user to input the date by using a pop up screen when clicked in the input area, Note by adding the class=”calendar” it turns the input from a plain text box to a calendar picker.

```
<input bind="dExpireDate" class="calendar short">
	<label>Expire Date</label>
</input>
```
This is a variation that helps the user pick a Date of Birth, Note class="DOBcalendar"

 
Date Of Birth Picker

DOBcalendar


Input:ColorPicker

This allows the user to pick a colour of their choice Note class="colorPicker"

 


          Colour Picker

 

Add image ColourPicker

 

Input:imgVerification

This allows the user to add some Verification by entering some text they see from an image

 


      imgVerificationa tag

 

 

Add image imgverifitcation

Input:PickImage

 This allows the user to pick an image from the resources library


        Pick Image

 

Input:PickDocument

This allows the user to pick a Document from the resources library

  

        Pick Document

 

 

Input:PickMedia

This allows the user to pick media from the resources library


        Pick Media

 

 

Input:AreaTag

 

TextArea

 This allows the user to entre text, it given a bigger area to work with than an input control.

</p>
<p>        <label>Label for the textarea</label></p>
<p>

 

Add image textareaSimple

 

You can change the starting amount of rows and columns by adding rows="Number" cols="Number" inside the textarea control like so

 

</p>
<p>        <label>Label for the textarea</label></p>
<p>

 

 

TextArea:xhtml

This allows the user to entre text with a text editor function, Note the  class="TextArea xhtml"

</p>
<p>        <label>This text area</label></p>
<p>

 

Range

 This allows the user to pick an option from within a predetermined range. You need to make sure that the range has start="0" end="9000" has values or this will not work, the step=”” is optional.

        Animation Start

 

 

Upload

 This allows the user to upload a file from their PC

      upload

 

Repeat

 

RelatedContent

---

- [Back to xForms Guide](/Front-End-Developer-Guide/v5/xForms-Guide)

---