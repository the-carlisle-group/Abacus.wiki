The HTML project contains a light framework for working with the HTML Renderer.
In the following code, H is reference to the HTML API (`#.HTML.MAIN`),
and `HR` is reference to the HTMLRenderer API (`#.HTML.HTMLRenderer`)

A new instance of the HTMLRenderer is created using the `HR.New` function:

~~~
hr←p HR.New ''  
~~~

The left argument is the parent.  No callback should be assigned to the HTMLRenderer's HTTPRequest method.
Instead, assign APL functions to the OnClick property (or other events) of HTML elements: 

~~~
      ...
      b←h H.New 'button'
      b.id←'b1'
      b.OnClick←'MyAPLFoo'
~~~

When this button is clicked, `MyAPLFoo` will be called in APL. Note that this `OnClick` property is part of the framework,
and should not be confused with the `onclick` attribute which would be handled directly by JavaScript. Note that either `OnClick`
or `onclick` should be used, but not both.

The callback assigned to OnClick receives a namespace as a right argument containing the following properties:

|Property|Description|
|:-----------------|:-----------|
|HTMLRenderer  | The object instance|
|Event         | The name of the event (e.g.: click)|         
|Tag           | The element type 'div', 'p' etc.| 
|Id            | The id of the element|
|Name          | The name of the |
               
The callback function may directly make changes to the HTML page by calling the `HTMLRenderer.ExecuteJavaScript` method,
or any of a variety of utility cover functions including `HR.SetClassById`, `HR.SetInnerHTMLbyId`, `HR.DeleteElementById`, etc.  

The callback function must return a result of either 0 or namespace.
If the result is 0, or an empty namespace, no action will be taken by JavaScript in the browser when the response is sent.
The result may contain zero or more of the following variables, which will trigger associated action back on in the browser:  

|Name|Description|Action|
|:-----|:---------|:------|
|InnerHTML | Name value pair(s) of CSS selector and HTML | Sets innerHTML of specified elements |  
|OuterHTML | Name value pair(s) of CSS selector and HTML | Sets outerHTML of specified elements |

Thus there are two ways for the callback to make changes to the document in the browser: directly using ExecutJavaScript,
or via the callback function result which is sent as the response to the browser, and then handled by javascript.   
 




  


 

  
 




