Custom controls are delivered in a namespace with either a `New` function or a `Run` function.
Controls with a `New` function create and return an element. Examples include Grid, Ribbon, and TriDocument.
These are called **element controls**. Note that the element may be a top-level element with an 'html' tag.
Controls with a `Run` function display an HTMLRenderer form, run the `Wait` method, and return some result. Examples include MessageBox and DialogBox.
These are called **form controls**.

Element controls will generally contain CSS.

The control namespace will generally contain callbacks that respond to JavaScript events. There may be additional utility functions provided as well.

## Preventing Default Event Behavior
It is often necessary to prevent the default behavior of an intercepted event. This may be done by setting the PreventDefault property
of an element to a vector of char vectors. Each char vector is a comma delimited list containing four items:


|Item|Description|
|:-----------|:----------|
|Class|Class name of target element|
|Tag|Tag of current target element|
|Event|Event name|
|Key|Name of key pressed, if relevant, else empty|
 
Note carefully that the class and tag components may refer to two different elements.

For example:

~~~
      t←NewElement 'table'
      t.class←'tcgrid'
      ... 
      t.PreventDefault←⊂'tcgrid,TD,keydown,ArrowRight'
      t.PreventDefault,←⊂'tcgrid,TD,keydown,ArrowLeft'
 
~~~
 
Note that attaching the PreventDefault property to a specific element is for convenience only. The prevent default values fully specify..... maybe it should not be this way....


