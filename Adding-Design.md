### Design tag
Before adding any texts, images, or textboxes, `<design>` tag must first be created; a child tag of `<ToolBox.SettingsDef>`.

```XML
<ToolBox.SettingsDef>
    <defName>TestMod</defName>
    <label>TestMod</label>
    <level>Middle</level>
    <design>
        <!--label, image, textbox tags-->
    </design>
</ToolBox.SettingsDef>
```

#### Design base
Much like the columned input fields, `<design>` has tags that inherits from the same class.

Data type |Tags | Description
----------|-----------------|------------
float | `<x>`, `<y>` | coordinates of where it will display.
float| `<width>`, `<height>` | size of the column. (Height does not apply per field.)

#### Label tag
`<label>` list acts as a paragraph. It displays texts and wraps it based on the given width, textbox, or content window.

```XML
<design>
    <label>
        <li>
            <text>Hello Rimworld!</text>
        </li>
    </label>
</design>
```

**Result:**
<img src="https://i.imgur.com/h0HiWMZ.png" width=700 align="center">

`<label>` has two unique tags which are:
* [string] `<text>` - displays the string inside of the tag.
* [GameFont] `<fontSize>` - changes the size of the text: Medium, Small, Tiny. (Small is default.)
* [bool] `<center>` - places the text on the center of the container.

*Note: `<center>` only functions inside the `<textBox>`*

#### Image tag
`<image>` list displays images that can be found inside the Textures folder of a mod. 

```XML
<design>
    <image>
        <li>
            <path>ExampleImage</path>
            <width>100</width>
            <height>100</height>
        </li>
    </image>
</design>
```

`<image>` has two unique tags which are:
* [string] `<path>` - the location and/or name of the image. It must also be a png.
* [float] `<scale>` - overall size of the image. (1 is equivalent to full image.)

**Result:**
<img src="https://i.imgur.com/mWD7cmW.png" width=700 align="center">

#### Line tag
`<line>` acts as a divider for your content window. It simply creates a straight line.

```XML
<design>
    <line>
        <li>
            <length>100</length>
            <y>20</y>
        </li>
    </line>
</design>
```

`<line>` has two unique tags which are:
* [float] `<length>` - the size of the line, beginning from x or y.
* [LineType] `<lineType>` - the direction of the line: Horizontal or Vertical. (Horizontal as default)

*Note: `<length>` automatically adapts its size when inside a `<textBox>`, but can still be changed.*

**Result:**
<img src="https://i.imgur.com/w5SM5Xy.png" width=700 align="center">

#### Textbox tag
`<textBox>` creates a container for sectioning text or images in a content window. It does not contain any unique tags and only contains `<label>`, `<image>`, `<line>`, and the base tags of Design class.

```XML
<textBox>
    <li>
        <width>350</width>
	<height>105</height>
	<image>
	    <li>
	        <path>ToolboxIconWithLabel</path>
		<width>100</width>
		<height>100</height>
	    </li>
	</image>
        <line>
            <li>
                <lineType>Vertical</lineType>
                <y>106</y>
            </li>
        </line>
	<label>
	    <li>
		<text>Hello Rimworld</text>
		<fontSize>Medium</fontSize>
		<x>105</x>
	    </li>
	</label>
    </li>
</textBox>
```

**Result:**
<img src="https://i.imgur.com/nDEZBlK.png" width=700 align="center">