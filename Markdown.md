The `MD2DOM` function converts markdown (as a vector of vectors) to an array of HTML objects:

~~~
      m← '# My Title' '' 'A paragraph' 'with code:`{⍋⍋⍵}`'
      d←H.MD2DOM m
      d       
 #.HTML.Main.[Namespace]  #.HTML.Main.[Namespace] 
      ⍴¨m d
 4  2  
~~~

These HTML objects may then be added as content to another HTML object:

~~~
      a←H.New 'article' d 
      H.DOM2HTML a
<article>                                                                                              
  <h1>My Title</h1>                                                                                    
  <p>                                                                                                  
    A paragraph with code:                                                                             
    <code>{⍋⍋⍵}</code>                                                                                 
  </p>                                                                                                 
</article>   
~~~  

