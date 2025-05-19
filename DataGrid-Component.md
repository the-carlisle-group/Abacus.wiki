The DataGrid component implements a high-performance, virtual HTML table.

## Design Goals

The Abacus DataGrid is primarily designed for the viewing, editing and manipulation of tables.
It is explicitly NOT designed to be a vehicle for presentation, reporting, or spreadsheets. 
This means columns are expected to be the same type and rows are all the same height. Columns
are named, rows are not. (The programmer can of course simulate row names by properly defining
the first column.) The font is uniform across all cells. Cells are never spanned.
The scroll and edit experience is designed to be as close to common spreadsheet
applications as possible.

The Abacus DataGrid is not a general purpose grid like the `⎕WC` grid, but rather a special purpose
grid that one might (indeed we have) build on top of `⎕WC` grid.

At the Carlisle Group we have two primary uses that we are coding for. The first is viewing and manipulating
relatively large database tables with millions of rows and/or hundreds, even thousands, of columns.
The second is creating, viewing and editing smaller metadata tables, like table schemas, configuration tables,
and name/value pairs.
 
The DataGrid can easily handle arbitrarily large tables, as long as the raw data values fit in memory.
Out of the box it supports editing individual cells, cell selection and cut/copy/paste. It supports inserting,
deleting, and moving rows and columns. It supports renaming columns. It supports find and replace.

Column types may be Char, Date, Int, Float, DecN, Select, MultiSelect and CheckBox. Other types will
no doubt be added in the future. Adding new types is easy - we just need a function to format the type
for display, verify the type, and possibly edit the type if it cannot be edited in-cell with a simple text string.
In fact, the programmer may effectively add a type by simply defining the appropriate handler functions (see below).   

Char columns support autocomplete.
 
## Running the Tests ##

You will need projects Rumba and Provanto to run the grid and the tests. Rumba is not an official dependency of Abacus at this point in time.
To run the tests you then do:

~~~
      )CS #.Abacus
      Main.RunTests Tests.DataGridSuite1 Main.DataGrid
~~~ 
We are still working on some race or timing issues, so sometimes a test will fail for no apparent reason.
You can start the test application but not run the tests by giving a neg 1 left arg:

~~~
      ¯1 Main.RunTests Tests.DataGridSuite1 Main.DataGrid
~~~

You can then run tests one at time:

~~~
      Tests.DataGridQuite.TestCutAndPaste 0
0
~~~

Often a failing test will run fine like this.

## Properties

**User settable properties include:**

`Values`: a matrix or in inverted form, a vector of numeric vectors.

`Columns`: a vector of column specification namespaces, containing `Name`, `Type`, etc. (See below)

`ReadOnly`: Boolean. Marks the entire DataGrid as read-only. May also be specified at the column level. 

`RowNumbers`: Boolean. Display row numbers or not.

`InsertRows`: Boolean. Allow or disallow row insertion. If allowed, then rows may also be moved and deleted.

`InsertColumns`: Boolean. Allow or Disallow column insertion. If allowed, then columns may also be moved, renamed, or deleted, unless otherwise
specified at the column level.

**There are other read-only properties:**

`IndexCell`: The row and column index into Values of the upper left corner of the visible grid. 

`ActiveCell`: The row and column index into Values of the current cell.

`WindowSize`: Number of full rows and columns visible. (Read-only)


## Column Specification Namespace

The `Columns` property is a vector of of column specification namespaces,
corresponding to the columns in the Values property. 
    
The column specification namespace contains various properties, all of which default and may be omitted.
In fact, the entire Columns property may be left unspecified, and will default, though that is unlikely to
be useful in practice. Most of the time the programmer will probably want to specify the column name, 
the column type, and perhaps a format string here or there. Otherwise the defaults should generally suffice. 

The properties of the column specification namespace are:

**`Name`**: The column name. This defaults to spreadsheet-style column names A, B, C, etc. 

`Type`: The column type. This defaults to a type inferred from the Values property. Current supported
types are Char, Int, Float, Date, Dec[1,2,3], Select, MultiSelect, and CheckBox.

`Null`: A null value. For numerics, if a null value is in the domain of the column type, then the FormatString handles how it is displayed.
For example, the Date type uses 0 for null, and formats 0s as blank. 
If the null value is `⎕NULL` or `⍬` or some other value then it will automatically be displayed as blank or empty.
Null values are also used to replace deleted cell contents. For large data sets, try to keep the null value in the domain of the column.

`Default`: A default value for use when inserting a new row. This may or may not be the same as the null value. 

`List`: A list of character vectors for Select and MultiSelect types, and for Char columns that support autocomplete.
  
`FormatString`: A format string (left arg to `⎕FMT`) to be used by the `OnFormat` function. Applicable only to numeric values and dates. Usual use case is that a format string might be specified for Int and Float columns.

`FirstFormatString`: For the first visible row only.  

`OnFormat`: A function that formats the column for display in HTML. The default value uses the `FormatString` with `⎕FMT`, when appropriate, to format the value. The right argument provided to the function is the vector of column values to be formatted. The left argument is the column specification namespace.  This should rarely need to be specified, as 
setting `FormatString` should handle most cases. However, there may be times when complete control is desired.  

`OnParse`: A function that parses the text entered when editing a cell, and converts it to the appropriate data type.
This function takes a simple text string as its right argument, and the column specification namespace as its left argument.
It must return a 3-item vector containing a boolean to signify success (1) or failure (0), the parsed value, and an error message. Like `OnFormat`, this should rarely need to be specified. It may be needed if `OnFormat` is specified in such a way 
that the default parsing insufficient. If it is specified, there is the opportunity here to modify
the value, say removing all blanks, uppercasing, or moving a decimal place.    

`OnValidate` A function that provides additional validation to the `OnParse` function. This function takes the parsed result
as its right argument and the column specification namespace as its left argument, and then produces a result 
in the form as `OnParse`. This handler is designed more for common usage than `OnFormat` or `OnParse`. It is applied after OnParse is called, and we know that we have a valid type for the column. It allows for both validation and for possible
modification of the value (like `OnParse`), like uppercasing or scaling. 

## Column Types

Column types are fully defined by the `OnFormat`, `OnParse`, and `OnValidate` handler functions. This means that you can define new types by simply defining these functions. For example, we can make up a type named `RGB` which will be stored as a 3 item numeric vector of integers from 0 to 255 by defining:

~~~
OnFormatRGB←{
     {1↓,' ','ZI3'⎕FMT ⍵}¨⍵
 }

OnParseRGB←{
     b v←⎕VFI ⍵
     0=≢b:1 v''
     (v≡⌊v)∧(b≡3⍴1)∧∧/(v≥0)∧v≤255:1 v''
     0 0 'Value must be 3 integers from 0 to 255.'
 }
~~~

## Methods

Currently there are no methods, but we may need some. Properties are NOT covered by getters and setters, so we may need
methods to take action. For example we may want to set the current, active cell or index cell (these are already settable on startup, but not while
the DataGrid is up). On the other hand it may be possible to avoid implementing any methods by simply re-specifying some properties and running a `Refresh` function. This will probably not be any less efficient, as most changes will require a refresh anyway.

## Events

The DataGrid supports events. Event handlers may be attached to events:

~~~
      g.OnCellChange←'MyFoo'  
~~~

Events always fire and report the state of things after the event has taken place,
unless the event is named Before[event]. For example there is a `CellChange` event and
a `BeforeCellChange` event.  Note that events are events are explicitly NOT named in the past tense 
in an attempt to signify that they fire after the event has taken place.  

The left argument passed to the event handler is a reference
to the DataGrid. The right argument is the event message namespace. This namespace contains
the name of the event and other values of interest. In some cases there are no other values
of interest as the reference to the DataGrid itself has everything you need to know.

If the event is a "before" event
then the event handler may modify the event message (to a limited extent),
and thus alter aspects of the event that will take place. For example, on a `BeforeCellChange`
event, we may want to force the entered text to be uppercase, or have no spaces.
Furthermore, the result of a "before" event handler may return a `0` to let the event occur,
or a `1` to prevent the event. 

Events include:

`Refresh`: Any visible aspect of the DataGrid has changed. This could be editing a cell, scrolling, clicking to move the active cell, selecting cells,
renaming a column, inserting row etc. (We may want a way to throttle this event)

`ActiveCellChange`: The current cell location has changed.
  
`Scroll`: The DataGrid has been scrolled in some way. The visible rows and columns have changed. The CellIndex property has changed.

`Resize`: The DataGrid has been resized.  

`CellValueChange`: The value of a cell (the Values property) or range of cells has been changed by in-cell editing or cut/copy/paste.

`BeforeCellValueChange`: A cell or range of cells is about to be changed by in-cell editing or cut/copy/paste.

`ColumnRename`: A column as been renamed. 

`BeforeColumnRename`: A column is about to renamed.'

`InsertRow`: A new row has been inserted (or added by scrolling down below the last row).

`BeforeInsertRow:` A new row is about to be inserted.

`DeleteRow`: A row has been deleted.

`BeforeDeleteRow`: A row s about to be deleted.

`InsertColumn` A new column has been inserted.

`BeforeInsertColumn`: A new column is about to be inserted.

`DeleteColumn`: A column has been deleted.
 
`BeforeDeleteColumn`: A column is about to be deleted.






 
  