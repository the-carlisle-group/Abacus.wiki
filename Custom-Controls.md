Custom controls are delivered in a namespace with either a `New` function or a `Run` function.
Controls with a `New` function create and return an element. Examples include Grid, Ribbon, and TriDocument.
These are called **element controls**. Note that the element may be a top-level element with an 'html' tag.
Controls with a `Run` function display an HTMLRenderer form, run the `Wait` method, and return some result. Examples include MessageBox and DialogBox.
These are called **form controls**.

Element controls will generally contain CSS.

The control namespace will generally contain callbacks that respond to JavaScript events. There may be additional utility functions provided as well.
