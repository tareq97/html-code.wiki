# Welcome to the html-code wiki!

## HTML table tags covered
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
![alt text](https://github.com/tareq97/html-code/blob/master/html-table/screenshot-table/table.png)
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
![alt text](https://github.com/tareq97/html-code/blob/master/html-table/screenshot-table/caption.png)
----
> **col-group -** Used for specifying specific properties to columns of the table.
----
> **col -**- used with the attribute span(that means the number of columns you want to apply the specific property on) to apply properties selected in columns

```
  <!--table with few more advanced optional tags like col and colgroup-->
    <table border="1px">
      <caption>Table with col and colgroup</caption>
      <colgroup>
        <col span="1" style="background-color: grey;">
        <col span="1" style="background-color: yellow;">
        <col span="1" style="background-color: orange;">
      </colgroup>
      <thead>
        <tr>
          <th>Header1</th>
          <th>Header2</th>
          <th>Header3</th>
        </tr>
      </thead>
      <br>
      <tbody>
        <tr>
          <td>Value1</td>
          <td>Value2</td>
          <td>Value3</td>
        </tr>
      </tbody>
      <br>
      <tfoot>
        <tr>
          <td>Foot1</td>
          <td>Foot2</td>
          <td>Foot3</td>
        </tr>
      </tfoot>
    </table>
```
 ##### Example screenshot given below
![alt text](https://github.com/tareq97/html-code/blob/master/html-table/screenshot-table/all.png)
----
> **thead, tbody, tfoot -**  Used when you want to impose certain type of properties on the header, body or the footer of the table. For example here we have give 
thead - color red
tbody - color red
tfoot - color red

```
<!--table with few advanced tags such as thead, tfoot-->
    <table border="1px">
      <caption>Table with caption</caption>
      <thead>
        <tr>
          <th>Head row</th>
          <th>Head row</th>
        </tr>
      </thead>
      <br>
      <tbody>
        <tr>
          <td>Actual row of table</td>
          <td>Actual row of table</td>
        </tr>
      </tbody>
      <br>
      <tfoot>
        <tr>
          <td>Actual row of table</td>
          <td>Actual row of table</td>
        </tr>
      </tfoot>
    </table>
```
 ##### Example screenshot given below
![alt text](https://github.com/tareq97/html-code/blob/master/html-table/screenshot-table/head-body-foot.png)
----
> **th -** Key mapping to type of data given in td tag cell.So when we write table after th should be used and then td