# Specification for the "Silkroad Markup Language 2"

> **Line breaks from the examples need to be removed!**
- - -

Internally known as PML: 
* [PML_TAG](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/wiki/PML_TAG)
* [PML_TAG_COMMAND](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/wiki/PML_TAG_COMMAND)

## sml2
The root element that encloses all other elements, equivalent to `<html>`

## br
Creates a line **br**eak. There is no end tag allowed here.

Example:
```html
<sml2>
This text<br>has<br>multiple line breaks>
</sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/090f62bc-363e-43f3-b63a-53d6b266a1ac)

## p
Defines a paragraph. 

```html
<sml2>After this text<p>There is a paragraph that stands alone</p>And more text</sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/c87a1092-83c2-40f0-917e-b98287b70783)

### line_margin

`line_margin` can be added to `p` to create spacing between text lines. Value is in pixels.

```html
<sml2>
<strong>Line Margin 5</strong>
<p line_margin="5">Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
<strong>Line Margin 10</strong>
<p line_margin="10">Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
<strong>Line Margin 25</strong>
<p line_margin="25">Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
</sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/61054f20-fe89-4c28-9980-3c39d9daffae)


### align

`align` can be added to `p` to align the paragraph on the `left`, `center` or `right`.


```html
<sml2>
<strong>Left align</strong>
<p align="left">Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
<strong>Center align</strong>
<p align="center">Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
<strong>Right align</strong>
<p align="right">Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
</sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/24b7bfec-94cc-40b4-ab8d-de2b1b61c644)


## left
Forces text to be aligned on the left.

Example:
```html
<sml2><left>This text is left aligned</left></sml2>
```


![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/e198c43d-2ab7-40b3-8989-8c4d6d18d53a)

## center
Forces text to be aligned in the center

Example:
```html
<sml2><center>This text is centered</center></sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/5d4a7091-4cfa-4761-91c5-9e80581b9eef)

## right
Forces text to be aligned on the right

Example:
```html
<sml2><right>This text is right aligned</right></sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/e94ae337-9876-4b42-9a96-477416b90b1c)

## font
Forces text to be rendered in a rich way.   

Example:
```html
<font index="1" 
      color="255,236,219,156" 
      style="bold" 
      bgcolor="255,128,128,128">Stylized font example</font>
```


### index

Sets the font index to one of the [5 cached font styles created by the client.](https://www.elitepvpers.com/forum/sro-pserver-questions-answers/4882138-client-fontsize.html#post38640203).

Example:
```html
<sml2>
<font index="0">Font Index 0</font><br>
<font index="1">Font Index 1</font><br>
<font index="2">Font Index 2</font><br>
<font index="3">Font Index 3</font><br>
<font index="4">Font Index 4</font><br>
</sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/fca0b617-671c-4c1b-b137-e373d86e4645)

### style

Sets the style of the font
> Italic seems to crash on vsro188
> Shadow, Blur, Outline, Underline and Glow don't seem to work here.


```html
<sml2>
<font style="bold">Font Style Bold</font><br>
<font style="italic">Font Style Italic</font><br>
<font style="shadow">Font Style Shadow</font><br>
<font style="blur">Font Style Blur</font><br>
<font style="outline">Font Style Outline</font><br>
<font style="underline">Font Style Underline</font><br>
<font style="glow">Font Style Glow</font><br>
<font style="shadow|bold|blur|outline|underline|glow|italic">They can be mixed together like this</font><br>
</sml2>
```

### color

Sets the color of the font

```html
<sml2>
<font color="255,255,0,0">Font with red foreground</font><br>
<font color="255,0,255,0">Font with green foreground</font><br>
<font color="255,0,0,255">Font with blue foreground</font><br>
</sml2>
```
![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/674f90f5-4330-4a25-9a78-1745aac0f871)

### bgcolor

Sets the background color for the font

```html
<sml2>
<font bgcolor="255,255,0,0">Font with red background</font><br>
<font bgcolor="255,0,255,0">Font with green background</font><br>
<font bgcolor="255,0,0,255">Font with blue background</font><br>
</sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/2fbdb575-e459-49fe-85d5-f5f43621db10)

## strong
Renders text as strong which is just shorter way of saying bold.

```html
<sml2><strong>This text is strong.</strong></sml2>
```

## table

Creates a table layout for the text.

Example:
```html
<sml2>
<table>
  <tr>
    <td>Name</td>
    <td>Chance</td>
  </tr>
  <tr>
    <td><img src="icon\item\etc\hp_potion_01.ddj"> HP Recovery Herb</td>
    <td>15%</td>
  </tr>
  <tr>
    <td><img src="icon\item\etc\hp_potion_02.ddj"> HP Recovery Potion (Small)</td>
    <td>15%</td>
  </tr>
  <tr>
    <td><img src="icon\item\etc\hp_potion_03.ddj"> HP Recovery Potion (Medium)</td>
    <td>15%</td>
  </tr>
  <tr>
    <td><img src="icon\item\etc\hp_potion_04.ddj"> HP Recovery Potion (Large)</td>
    <td>15%</td>
  </tr>
  <tr>
    <td><img src="icon\item\etc\hp_potion_05.ddj"> HP Recovery Potion (X-Large)</td>
    <td>15%</td>
  </tr>
  <tr>
    <td><img src="icon\item\etc\hp_spotion_01.ddj"> HP Recovery Grain (Small)</td>
    <td>10%</td>
  </tr>
</table>
</sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/261a3c10-7ae2-4bca-b858-0707b9200524)

```html
<sml2>
<table border="1" bordercolor="255,100,100,200">
  <tr>
    <td bgcolor="255,63,63,150" align="center" valign="middle">Name</td>
    <td bgcolor="255,63,63,150" align="center" valign="middle">Chance</td>
  </tr>
  <tr>
    <td valign="middle"><img src="icon\item\etc\hp_potion_01.ddj"> HP Recovery Herb</td>
    <td align="right" valign="middle">15%</td>
  </tr>
  <tr>
    <td valign="middle"><img src="icon\item\etc\hp_potion_02.ddj"> HP Recovery Potion (Small)</td>
    <td align="right" valign="middle">15%</td>
  </tr>
  <tr>
    <td valign="middle"><img src="icon\item\etc\hp_potion_03.ddj"> HP Recovery Potion (Medium)</td>
    <td align="right" valign="middle">15%</td>
  </tr>
  <tr>
    <td valign="middle"><img src="icon\item\etc\hp_potion_04.ddj"> HP Recovery Potion (Large)</td>
    <td align="right" valign="middle">15%</td>
  </tr>
  <tr>
    <td valign="middle"><img src="icon\item\etc\hp_potion_05.ddj"> HP Recovery Potion (X-Large)</td>
    <td align="right" valign="middle">15%</td>
  </tr>
  <tr>
    <td><img src="icon\item\etc\hp_spotion_01.ddj"> HP Recovery Grain (Small)</td>
    <td align="right" valign="middle">10%</td>
  </tr>
</table>
</sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/a9c06ba8-6fee-4a71-99c2-a21b20652665)


### width
Width of the table in pixels

```html
<sml2><table width="100"></table></sml2>
```

### height
Height of the table in pixels

```html
<sml2><table width="300"></table></sml2>
```

### border
Border width in pixels

```html
<sml2><table border="2"></table></sml2>
```

### bordercolor
Border color

```html
<sml2><table bordercolor="255,255,0,0"></table></sml2>
```

### cellpadding
Adds padding to the inside of the cell in pixels.

```html
<sml2><table cellpadding="5"></table></sml2>
```

### align
Aligns the content of the cells `left`, `center` or `right`

```html
<sml2><table cellpadding="5"></table></sml2>
```

## td
Creates a table data cell

```html
<sml2>
   <table>
    <tr>
      <td>Column 1</td>
      <td>Column 2</td>
    <tr>
  </table>
</sml2>
```

### width
Sets the width of the cell

```html
<sml2>
   <table>
    <tr>
      <td width="50">Column 1</td>
      <td width="120">Column 2</td>
    <tr>
  </table>
</sml2>
```

### height
Sets the height of the cell

```html
<sml2>
   <table>
    <tr>
      <td height="25">Column 1</td>
      <td height="35">Column 2</td>
    <tr>
  </table>
</sml2>
```

### colspan
Sets number of columns this cell spans across

```html
<sml2>
   <table>
    <tr>
      <td">Header 1</td>
      <td">Header 2</td>
    <tr>
    <tr>
      <td colspan="2">Column</td>
    <tr>    
  </table>
</sml2>
```

### rowspan
Sets number of rows this cell spans across

### bgcolor
Sets the background color of the cell

### align
Aligns the content of the cell `left`, `center` or `right`

### valign
Aligns the content of the cell vertically `top`, `middle` or `bottom`

## tr
Creates a table row

```html
<sml2>
<table>
<tr>
  <td>Column 1</td>
  <td>Column 2</td>
<tr>
</table>
</sml2>
```

### height
Sets the height of the table row in pixels

```html
<sml2>
<table>
<tr height="25">
  <td>Column 1</td>
  <td>Column 2</td>
</tr>
</table>
</sml2>
```


## img
Adds an image to the text.

### src
**Required**   
**File has to be within Media.pk2**

```html
<sml2><img src="icon\item\etc\hp_potion_01.ddj"></sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/4ca1b7bc-2eb1-4aca-a821-0ab7931f3843)


### uv

### width
Sets the width of the image in pixels

```html
<sml2><img src="icon\item\etc\hp_potion_01.ddj" width="64" height="64"></sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/62271d38-3379-4318-bd2d-b66ea07f09ff)

### height
Sets the height of the image in pixels

```html
<sml2><img src="icon\item\etc\hp_potion_01.ddj" width="64" height="64"></sml2>
```

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/62271d38-3379-4318-bd2d-b66ea07f09ff)

### set_id
### abs_pos

## layer
### area
### target_id
### like_text