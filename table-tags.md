# Welcome to the html-code wiki!

## Tags covered
> **table -** Creates a 2 D table with elements.
##### Example tags code given below
```
<table border="1px">
  <tr>
    <td>First</td>
    <td>First</td>
  </tr>
  <tr>
    <td>Second</td>
    <td>Second</td>
  </tr>
</table>
```
> **tr -** Represents a row in table. 
----
> **td -** Represents a cell in table for a particular column.This is actual data in the row.
##### Example screenshot given below
![alt text](https://github.com/tareq97/html-code/blob/master/screenshot-table/table.png "table-tag-example")
----
> **caption -** gives a name to table. by default the position of caption is in center top.
```
<table border="1px">
  <caption>This is Table1 example.</caption>`
  <tr>
    <td>First</td>
    <td>First</td>
  </tr>
  <tr>
    <td>Second</td>
    <td>Second</td>
  </tr>
</table>
```
##### Example screenshot given below
![alt text](https://github.com/tareq97/html-code/blob/master/screenshot-table/table.png "caption-tag-example")
----
> **col-group -** Used for specifying specific properties to columns of the table.
----
> **col -**- used with the attribute span(that means the number of columns you want to apply the specific property on) to apply properties selected in columns 
----
> **thead, tbody, tfoot -**  Used when you want to impose certain type of properties on the header, body or the footer of the table. For example here we have give 
thead - color red
tbody - color red
tfoot - color red
----
> **th -** Key mapping to type of data given in td tag cell.So when we write table after th should be used and then td
----