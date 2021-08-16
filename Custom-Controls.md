Custom controls are delivered in a namespace with either a `New` function or a `Run` function.
Controls with a `New` function create and return an element. Examples include Grid, Ribbon, and TriDocument.
These are called **element controls**. Note that the element may be a top-level element with an 'html' tag.
Controls with a `Run` function display an HTMLRenderer form, run the `Wait` method, and return some result. Examples include MessageBox and DialogBox.
These are called **form controls**.

Element controls will generally contain CSS.

The control namespace will generally contain callbacks that respond to JavaScript events. There may be additional utility functions provided as well.

## Preventing Default Event Behavior
It is often necessary to prevent the default behavior of an intercepted event. This may be done by setting the PreventDefault property
of the associated element.  This element should have an assigned class.  The prevent default property is vector of zero or more elements, where each element contains three items:  


|Item|Description|
|:-----------|:----------|
|Tag|Tag name of target element|
|Event|Event name|
|[Key]|Name of key pressed, provided only for keydown event|
 
For example:

~~~
      t←NewElement 'table'
      t.class←'tcgrid'
      t.Onkeydown←'OnKeyDown'
      ... 
      t.PreventDefault←⊂'TD' 'keydown' 'ArrowRight'
      t.PreventDefault,←⊂'TD' 'keydown' 'ArrowLeft'
~~~

Note that the tag value corresponds to the target element, while the PreventDefault property is specified on the element that contains the event handler.
In the above example, the event handler is attached to the table element, but we are preventing the default behavior of the arrow keys only on the td elements.    

Any of the three items may be nested to make multiple declarations at a single time, so the above may be written as:

~~~
     t.PreventDefault←⊂'TD' 'keydown' ('ArrowRight' 'ArrowLeft')
~~~

All possible combinations are prevented: 

~~~
     t.PreventDefault←⊂('TD' 'TH') 'keydown' ('ArrowRight' 'ArrowLeft')
~~~

