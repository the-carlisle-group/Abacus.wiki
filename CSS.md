The following code assumes the HTML API is instantiated as H, that is:

~~~
      H←#.HTML.Main 
~~~

The `NewRule` function creates a new CSS rule:

~~~
     r1←H.NewRule 'h1'
     r2←H.NewRule 'p'
~~~

Declarations are made by simply assigning values to properties:

~~~
      r1.border←0
      r1.padding_top←'2rem'
~~~ 

Properties with dashes, illegal in APL names, should be specified with underscores. Values may be numeric or text vector.

Rules are composed using the `ComposeRules` function:

~~~
      ComposeRules:



       