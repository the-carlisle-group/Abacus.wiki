The following code assumes the HTML API is instantiated as H, that is:

~~~
      H←#.HTML.Main 
~~~

The `NewRule` function creates a new CSS rule for a selector:

~~~
     r1←H.NewRule 'h1'
     r2←H.NewRule 'h2,h3'
~~~

Declarations are made by simply assigning values to properties:

~~~
      r1.border←0
      r1.padding_top←'2rem'
      r2.font_size←'1.5rem'
~~~ 

Properties with dashes, illegal in APL names, should be specified with underscores. Values may be numeric or text vector.

Rules are composed using the `ComposeRules` function:

~~~
      H.ComposeRules r1 r2
h1 {                                                                            
    border: 0;                                                                  
    padding-top: 2rem;                                                          
}                                                                               

h2,h3 {                                                                         
    font-size: 1.5rem;                                                          
}                    
~~~

       