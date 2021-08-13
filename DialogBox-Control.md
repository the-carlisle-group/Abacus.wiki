The DialogBox control is a form control that displays arbitrary content with an OK and Cancel button, and allows for a callback function to be
attached to the OK button.

The argument to the DyalogBox.Run function is a namespace with the following properties:


|Name|Description|
|:-------|:---------|
|Caption|Form caption|
|Title| Title|
|Subtitle|Subtitle|
|Content|HTML DOM element to display|
|OnOK| Callback to execute when OK button pressed|
|OnCancel| Callback to execute when Cancel button is pressed|

The result of Run is 0, and should not be used for anything.

 