Field Class Tree & Validation Functions
===================

The plugin was built with extensions in mind. This allows you to create your own custom fields displays and validation methods.

### Current Core Class Tree

Everything extends from the `fieldBase` class. 

 - [fieldBase](#fieldBase)
   - [fieldTextarea](#fieldTextarea)
   - [fieldInputText](#fieldInputText)
   - [fieldInputFile](#fieldInputFile)
     - [fieldInputFileImage](#fieldInputFileImage)
   - [fieldOptionsList](#fieldOptionsList)
     - [fieldSelect](#fieldSelect)
     - [fieldInputRadioCheckbox](#fieldInputRadioCheckbox)

### <a name="fieldBase"></a>fieldBase

**Extends:** N/A

**Field Types:** N/A

**Template:** N/A

**Validation: is valid type**

Checks to see if the type of the value submitted is an array or string.

This check is normally impossible to fail during normal use. If this fails, it is most likely a hack attempt.

**Validation: is filled in**

Checks to see if the field is empty.

**Note:** This check is only run if the required parameter on the field is true.

### <a name="fieldTextarea"></a>fieldTextarea

**Extends:** [fieldBase](#fieldBase)

**Field Types:** textarea

**Template:** textarea.tpl.php

### <a name="fieldInputText"></a>fieldInputText

**Extends:** [fieldBase](#fieldBase)

**Field Types:** text, email, password, anything `<input>` that is not file, radio or checkbox. Check [input types] for a full list

**Template:** input_text.tpl.php

**Validation: max length**

Checks to see if the submitted value exceeds the number of characters allowed.

**Note:** This check is only run if the maxlength parameter on the field is set.

**Validation: email format**

Runs value through `filter_var($value, FILTER_VALIDATE_EMAIL)` to check for basic email structure.

**Note:** This check is only run if the type parameter on the field is set to email.

### <a name="fieldInputFile"></a>fieldInputFile

**Extends:** [fieldBase](#fieldBase)

**Field Types:** file

**Template:** input_file.tpl.php

**Validation: file exists**

Checks the server to see if the file is actually there.

**Validation: maxsize**

Checks to see if the filesize is bigger than allowed.

**Note:** This amount is in bytes. 1MB = 1048600 bytes.

**Validation: file extension**

Checks if the file uploaded has the correct extension.

<i class="icon-attention"></i>**Warning:** This only checks the filename extension. This **does not** check if the file is actually the specified type. A exe file renamed to a txt extension can bypass this check. If you allow the general public to upload, you will need further checks.

### <a name="fieldInputFileImage"></a>fieldInputFileImage

**Extends:** [fieldInputFile](#fieldInputFile)

**Field Types:** file

**Template:** N/A (Inherit)

**Validation: is image**

Checks to see if the file is an image.

This runs the file through `exif_imagetype` so you can be relatively sure that it is an actual image file. 

### <a name="fieldOptionsList"></a>fieldOptionsList

**Extends:** [fieldBase](#fieldBase)

**Field Types:** N/A

**Template:** N/A

**Validation: is allowed value**

Cross-references the submitted value with the original list of options.

**Note** If you're adding more options using JavaScript, this check may fail. In this situation, I recommend you enter in the entire pool as options at the start and use JavaScript to remove the options you need to hide.

### <a name="fieldSelect"></a>fieldSelect

**Extends:** [fieldOptionsList](#fieldOptionsList)

**Field Types:** select

**Template:** select.tpl.php

### <a name="fieldInputRadioCheckbox"></a>fieldInputRadioCheckbox

**Extends:** [fieldOptionsList](#fieldOptionsList)

**Field Types:** radio, checkbox

**Template:** input_radio_checkbox.tpl.php

[input types]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input#Form_%3Cinput%3E_types