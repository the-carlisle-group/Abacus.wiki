Special functions are provided for constructing HTML tables. 

The [`NewTable`](https://github.com/the-carlisle-group/HTML/blob/master/APLSource/Main/NewTable.aplf)
function takes a matrix of cell values (text vectors) and optional header and footer values, and produces a table:

~~~
      d←2 3⍴'One' 'Two' 'Three' 'Four' 'Five' 'Six'
      h←'Col1' 'Col2' 'Col3'
      t←H.NewTable d h
      DOM2HTML t
<table>             
  <thead>           
    <tr>            
      <th>Col1</th> 
      <th>Col2</th> 
      <th>Col3</th> 
    </tr>           
  </thead>          
  <tbody>           
    <tr>            
      <td>One</td>  
      <td>Two</td>  
      <td>Three</td>
    </tr>           
    <tr>            
      <td>Four</td> 
      <td>Five</td> 
      <td>Six</td>  
    </tr>           
  </tbody>          
</table>            
Saved: #.HTML.Main.DOM2HTML
~~~ 

Once the table is created as a DOM object, additional helper functions may be used to extract sets of cell (`td` and `th`) elements: 

~~~
      b← BodyCells t
      ⍴b
2 3
      b.class←(⍴b)⍴'left' 'right' 'right'
~~~

Helper functions include [`Cells`](https://github.com/the-carlisle-group/HTML/blob/master/APLSource/Main/Cells.aplf)
, [`BodyCells`](https://github.com/the-carlisle-group/HTML/blob/master/APLSource/Main/BodyCells.aplf)
, [`HeaderCells`](https://github.com/the-carlisle-group/HTML/blob/master/APLSource/Main/HeaderCells.aplf)
, and [`FooterCells`](https://github.com/the-carlisle-group/HTML/blob/master/APLSource/Main/FooterCells.aplf).
 These functions all return matrices of `td` and `th` elements. 

> Header and footer cells, usually specified as vectors rather than matrices, will always return matrices.