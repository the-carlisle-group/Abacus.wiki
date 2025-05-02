The DataGrid component implements a high-performance, virtual HTML table.

## Design Goals

The DataGrid is primarily designed for the viewing, editing and manipulation of tables.
It is explicitly NOT designed to be a vehicle for presentation, reporting, or spreadsheets. 
This means columns are expected to be the same type and rows are all the same height. Columns
are named, rows are not. (The programming can of course implement row names by properly defining
the first column.) The scroll and edit experience is designed to be as close to common spreadsheet
applications as possible.

At the Carlisle Group we have two primary uses that we are coding for. The first is viewing and manipulating
relatively large database tables with millions of rows and/or hundreds, even thousands of columns.
The second is creating, viewing and editing, smaller metadata tables, like table schemas, configuration tables,
name/value pairs, etc.   
 
The DataGrid can easily handle arbitrarily large tables, as long as the data values fit in memory.
Out of the box it supports editing individual cells, cell selection and cut/copy/paste. It supports inserting,
deleting, and moving rows and columns. It supports renaming columns.

Column types may be Char, Date, Int, Float, DecN, Select, MultiSelect and CheckBox. Other types will
no doubt be adding in the future. Adding new types is easy - we just need a function to format the type
for display, verify the type, and possibly edit the type if it cannot be edited in-cell with a simple text string.
Char columns support autocomplete.
 


## Properties

`Values`: - a matrix or in inverted form, a vector of numeric vectors

`Names`: a vector of names corresponding to the column in values.

`Types`: a vector of Types corresponding to the columns in values 

  