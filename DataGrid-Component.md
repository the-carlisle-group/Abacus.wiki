The DataGrid component implements a high-performance, virtual HTML table.

## Design Goals

The DataGrid is primarily designed for the viewing, editing and manipulation of tables.
It is explicitly NOT designed to be a vehicle for presentation, reporting, or spreadsheets. 
This means columns are expected to be the same type and rows are all the same height. Columns
are named, rows are not. (The programming can of course implement row names by properly defining
the first column.) The scroll and edit experience is designed to be as close to common spreadsheet
applications as possible.

At the Carlisle Group we have two primary uses that we are coding for. The first is viewing and manipulating
relatively large database tables with millions of rows and/or hundreds, even thousands, of columns.
The second is creating, viewing and editing smaller metadata tables, like table schemas, configuration tables,
and name/value pairs.   
 
The DataGrid can easily handle arbitrarily large tables, as long as the data values fit in memory.
Out of the box it supports editing individual cells, cell selection and cut/copy/paste. It supports inserting,
deleting, and moving rows and columns. It supports renaming columns. It supports find and replace.

Column types may be Char, Date, Int, Float, DecN, Select, MultiSelect and CheckBox. Other types will
no doubt be added in the future. Adding new types is easy - we just need a function to format the type
for display, verify the type, and possibly edit the type if it cannot be edited in-cell with a simple text string.
Char columns support autocomplete.
 


## Properties

**User settable properties include:**

`Values`: a matrix or in inverted form, a vector of numeric vectors.

`Columns`: a vector of column specification namespaces containing `Name`, `Type`, `Readonly`, `Items`, `FormatString`, `ValidationFunction`, `ErrorMessage`

`ReadOnly`

`RowNumbers`: Display row numbers or not.

`InsertRows`: Allow or disallow row insertion. If allowed, then rows may also be moved and deleted.

`InsertColumns`: Allow or Disallow column insertion. If allowed, then columns may also be moved, renamed, or deleted.

**There are other read-only properties:**

`IndexCell`: The row and column index into Values of the upper left corner of the visible grid. 

`CurrentCell`: The row and column index into Values of the current cell.

`WindowSize`: Number of full rows and columns visible.

## Methods

Currently there are no methods, but we will probably want them. Properties are NOT covered by getters and setters, so we will need
methods to take action. For example we may want to set the current cell or index cell (these are already settable on startup, but not while
the DataGrid is up)

## Column Specification Namespace

The `Columns` property is a vector of of column specification namespaces, corresponding to the columns of the Values
property. Each column  It is optional, 
    
The column specification namespace contains various properties, all of which default and may be omitted.
In fact, the entire Columns property may be left unspecified, and will default, though that is unlikely to
be useful in practice. Most of the time, the programmer will probably want to specify the column name, 
the column type, and perhaps a format string. 

The properties of the column specification namespace are:

`Name`: The column name. This defaults to spreadsheet-style column names A1, A2, etc.

`Type`: The column type. This defaults to a type inferred from the Values property. 

`List`: A list of character vectors for Select and MultiSelect types, and Char columns that support autocomplete.
  
`FormatString`: A format string to be used by the `OnFormat` function. It is most likely that the default value
will be overwritten for `Int` and `Float` columns.

`OnFormat': A function that formats the column for display in HTML. The default value uses the `FormatString`, when appropriate to format the value. The right argument provided to the function is the vector of column values to be formatted.
The left argument is the column specification namespace.  

`OnParse`: A function that parses the text entered when editing a cell, and converts it to the appropriate data type.
This function takes a simple text string as its right argument, and the column specification namespace as its left argument.
It must return a 3-item containing a boolean to signify success (1) or failure (0), the parsed value, and an error message.   

`OnValidate` A function that provides additional validation to the `OnParse` function. This function takes the parsed result
as its right argument and the column specification namespace as its left argument, and then produces a result 
in the form as `OnParse`.



## Events

The DataGrid supports a few events. Event handlers may be attached to events:

~~~
      g.OnCellChange←'MyFoo'  
~~~

Events always fire and report the state of things after the event has taken place,
unless the event is named Before[event]. For example there is `CellChange` event and
a `BeforeCellChange` event. The left argument passed to the event handler is a reference
to the DataGrid. The right argument is the event message namespace. This namespace contains
the name of the event and other values of interest. 

If the event is a "before" event
then the event handler may modify (to a limited extent), the event message,
and thus alter aspects of the event that will take place. For example, on a `BeforeCellChange`
event, we may want to force the entered text to be uppercase, or have no spaces.
Furthermore, the result of a "before" event handler may return a `0` to let the event occur,
or a `1` to prevent the event. 

Events include:

`Change`: A change has occurred to the Values or Names property.
  
`CellChange`: A cell or range of cells has been changed by in-cell editing or cut/copy/paste.

`BeforeCellChange`: A cell or range of cells is about to be changed by in-cell editing or cut/copy/paste.

`CellMove`: The current cell location has changed.

`Scroll`: The DataGrid has been scrolled in some way. The visible rows and columns have changed. The CellIndex property has changed.

`Resize`: The DataGrid has been resized.  

`InsertRow`: A new row has been inserted (or added by scrolling down below the last row).

`BeforeInsertRow:` A new row is about to be inserted.

`DeleteRow`: A row has been deleted.

`InsertColumn` A new column has been inserted.

`BeforeInsertColumn`: A new column is about to be inserted.

`DeleteColumn`: A column has been deleted.
 






 
  