The following code assumes the HTML API is instantiated as H, that is:

~~~
      ⍉⍉⌽⍋⍉⊖⍟⍱⍺⍵
      H←#.HTML.Main 
~~~

The `NewRule` function creates a new CSS rule for a selector:

~~~apl
      ⍉⍉⌽⍋⍉⊖⍟⍱⍺⍵
      r1←H.NewRule 'h1'
     r2←H.NewRule 'h2,h3'
~~~

Declarations are made by simply assigning values to properties:

~~~apl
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

The result of `ComposeRules` is ready to be written to file or embedded in an HTML page.

Rules may be nested by providing the parent rule as a left argument to `NewRule`:

~~~
      pr←H.NewRule '@media print'
      r←pr H.NewRule 'p' 
      r.font+size←'10px'
      H.ComposeRules pr 
@media print {                                            

    p {                                                   
        font-size: 10px;                                  
    }                                                     
} 
~~~ 

Child rules may also be directly assigned:

~~~
      pr←H.NewRule '@media screen'
      pr.Rules←r1 r2 r3
      H.ComposeRules pr 
@media screen {           
                          
    h1 {                  
        border: 0;        
        padding-top: 2rem;
    }                     
                          
    h2,h3 {               
        font-size: 1.5rem;
    }                     
                          
    p {                   
        border: 0;        
    }                     
}            
~~~


I shamelessly ignore my oft-stated opposition to embedded assignment and reusing variable names when constructing style sheets, typically doing something like:

~~~
   CreateStyleSheet←{
     s←⍬
     s,←r←NewRule 'p' 
     r.padding←'1em 2em' 
     s,←r←NewRule 'code'
     r.font_family←'APL385 Unicode'
     r.background_color←⍵.CodeBackgroundColor
     s
}
~~~

Often the right argument to a function like this will be a namespace containing, say, a theme, which is then used to specify many of the property values in the style sheet.

A style sheet may be embedded in an HTLM document by specifying a `Style` property in the `html` element of the DOM. The Style property may 
be specified as a string (usually the result of `ComposeRules`) or an array of rule objects. The DOM2HTML function will compose the array of styles and create a style element under the head element when composing the HTML:

~~~
     H←#.HTML.Main
     r1←H.NewRule 'p'
     r1.Border←0
     r2←H.NewRule 'Body'
     r2.padding←0
     d←H.New 'html'
     h←d H.New 'head'
     b←d H.New 'body'
     p←b H.New 'p' 'Hello world!'
     d.Style←r1 r2 
     H.DOM2HTML d
<!DOCTYPE html>        
<html>                 
  <head>               
    <style>            
      p {                    
          border: 0;         
      }                      
      body {                 
          padding: 0;        
      }                      
    </style>
  </head>    
  <body>               
    <p>Hello world!</p>
  </body>              
</html> 
~~~ 



       