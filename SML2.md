# Specification for the "Silkroad Markup Language 2"

> **Line breaks from the examples need to be removed!**

## sml2
The root element that encloses all other elements, equivalent to `<html>`

## br
Creates a line **br**eak. There is no end tag allowed here.

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/090f62bc-363e-43f3-b63a-53d6b266a1ac)


Example:
```html
<sml2>
This text<br>has<br>multiple line breaks>
</sml2>
```

## p
Defines a paragraph. 

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/c87a1092-83c2-40f0-917e-b98287b70783)


```html
<sml2>After this text<p>There is a paragraph that stands alone</p>And more text</sml2>
```

## left
Forces text to be aligned on the left.

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/e198c43d-2ab7-40b3-8989-8c4d6d18d53a)


Example:
```html
<sml2><left>This text is left aligned</left></sml2>
```

## center
Forces text to be aligned in the center

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/5d4a7091-4cfa-4761-91c5-9e80581b9eef)


Example:
```html
<sml2><center>This text is centered</center></sml2>
```

## right
Forces text to be aligned on the right

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/e94ae337-9876-4b42-9a96-477416b90b1c)

Example:
```html
<sml2><right>This text is right aligned</right></sml2>
```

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

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/fca0b617-671c-4c1b-b137-e373d86e4645)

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

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/674f90f5-4330-4a25-9a78-1745aac0f871)

```html
<sml2>
<font color="255,255,0,0">Font with red foreground</font><br>
<font color="255,0,255,0">Font with green foreground</font><br>
<font color="255,0,0,255">Font with blue foreground</font><br>
</sml2>
```

### bgcolor

Sets the background color for the font

![image](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/assets/13951844/2fbdb575-e459-49fe-85d5-f5f43621db10)


```html
<sml2>
<font bgcolor="255,255,0,0">Font with red background</font><br>
<font bgcolor="255,0,255,0">Font with green background</font><br>
<font bgcolor="255,0,0,255">Font with blue background</font><br>
</sml2>
```

## strong
<sml2><strong>This text is strong.</strong></sml2>

## table
### width
### height
### border
### bordercolor
### cellpadding
### align
left|center|right

## td
### width
### height
### colspan
### rowspan
### bgcolor
### align
left|center|right
### valign
top|middle|bottom

## tr
### height

## img
### src
### uv
### width
### height
### set_id
### abs_pos

## layer
### area
### target_id
### like_text