Each field is its own object in the form, with its own set of parameters. These have to be passed to the form object at initialization as a multi-dimensional array.

```
$fields = array();

$fields['name'] = array(
	'label'    => 'Name',
	'type'     => 'text',
	'required' => true,
	'name'     => 'name',
);

$fields['email'] = array(
	'label'    => 'Email',
	'type'     => 'email',
	'required' => true,
	'name'     => 'email',
);

$fields['body'] = array(
	'label'    => 'Message',
	'type'     => 'textarea',
	'required' => true,
	'name'     => 'body',
);
```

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

| Parameter | Accepted Values | Default |  Functionality | Notes |
| ------ | ------ | ------ | ------ | ------ |
| name | string | empty | Name attribute of field |  |
| required | boolean | false | Require data for field |  |
| label | string | empty | Label for field |  |
| classes | array | empty | Array of classes to add to the **wrapper div** |  |
| f_classes | array | empty | Array of classes to add to the **input element** |  |
| attributes | array | empty | Extra attributes to add to the input element | Array item key is the attribute name. Array item value is the attribute value. |
| default_value | string or array | empty | Default value of field | Form submissions are saved in the `$_SESSION` superglobal in case of errors. You can loop those previous values to set as default. |
| description | string | empty | Helpful description text that displays beside the field |  |
| multiple | boolean | false | Allow multiple values for submission | For input elements, the length of default value array is the number of input elements displayed. |
| type | text | select, textarea, or any of the [input types] |  |  |

### <a name="fieldTextarea"></a>fieldTextarea

**Extends:** [fieldBase](#fieldBase)

**Field Types:** textarea

**Template:** textarea.tpl.php

### <a name="fieldInputText"></a>fieldInputText

**Extends:** [fieldBase](#fieldBase)

**Field Types:** text, email, password, anything `<input>` that is not file, radio, checkbox, or submit

**Template:** input_text.tpl.php

| Parameter | Accepted Values | Default |  Functionality | Notes |
| ------ | ------ | ------ | ------ | ------ |
| maxlength | integer | false | Maximum number of characters in submitted value |  |

### <a name="fieldInputFile"></a>fieldInputFile

**Extends:** [fieldBase](#fieldBase)

**Field Types:** file

**Template:** input_file.tpl.php

| Parameter | Accepted Values | Default |  Functionality | Notes |
| ------ | ------ | ------ | ------ | ------ |
| maxsize | integer | 8388608 (8MB) | Max filesize of uploaded file | This amount is in bytes. 1MB = 1048600 bytes. |
| allowed_extensions | array | false | Allowed file extensions | This only checks the extension. **Not sufficient for security without additional checks.** |

### <a name="fieldInputFileImage"></a>fieldInputFileImage

**Extends:** [fieldInputFile](#fieldInputFile)

**Field Types:** file

**Template:** N/A (Inherit)

### <a name="fieldOptionsList"></a>fieldOptionsList

**Extends:** [fieldBase](#fieldBase)

**Field Types:** N/A

**Template:** N/A

| Parameter | Accepted Values | Default |  Functionality | Notes |
| ------ | ------ | ------ | ------ | ------ |
| deep | array | false | Array of values for pre-built list | The array key is the field value. The array value is the field label. |

### <a name="fieldSelect"></a>fieldSelect

**Extends:** [fieldOptionsList](#fieldOptionsList)

**Field Types:** select

**Template:** select.tpl.php

### <a name="fieldInputRadioCheckbox"></a>fieldInputRadioCheckbox

**Extends:** [fieldOptionsList](#fieldOptionsList)

**Field Types:** radio, checkbox

**Template:** input_radio_checkbox.tpl.php

[input types]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input#Form_%3Cinput%3E_types
