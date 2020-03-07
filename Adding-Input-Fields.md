### Column base
Most of the tags that the `<configurator>` has are input columns. It automatically creates an input field from top to bottom, based on the number of ThingDefs in `<thingList>`. In other words, we only need to add an item in `<thingList>`; no need to add more columns. 

Every input column has child tags designed for customizing. However, it is still quite limited. The height of a column does not apply on every input field, but instead the whole column itself. And as for changing the range of input, certain tags does not allow it. It is possible but will cause problems. Fill for example: it can only go from 0-100.

Data type |Base column tags | Description
----------|-----------------|------------
float | `<x>`, `<y>` | coordinates of where it will display.
float| `<width>`, `<height>` | size of the column. (Height does not apply per field.)
float | `<header>` | the displayed header text on top of the column.
float |`<headerPos>` | moves to the right of the column; used to reposition the header.
bool | `<hasHeader>` | if set by false, it will not display a header.
float | `<min>`, `<max>` | the range of input a field can have.
bool | `<drawDefault>` | if set by true, it creates the default input field.

### Property Columns
The following columns are based on the set of properties a ThingDef has. Refer to [[User Guide]] for more information.

Tags | Default
-----|--------
`<labelCol>` | does not apply; must be set by modder.
`<costCol>` | header = "Cost" / headerPos = 5 / width = 40 / range = 1 ~ 9999
`<beautyCol>` | header = "Beauty" / headerPos = 2.2 / width = 48.5 / range = -99999 ~ 99999 
`<baseHPCol>` | header = "BaseHP" / headerPos = 2.2 / width = 56 / range = 1 ~ 999999
`<fillCol>` | header = "Fill" / headerPos = 6.6 / width 31 / range = 0 ~ 100 
`<pathCol>` | header = "Path" / headerPos = 5 / width = 40 / range = 0 ~ 9999
`<flammabilityCol>` | header = "Flammability" / headerPos = 2.2 / width = 85 / range = 0 ~ 100
`<workCol>` | header = "Work" / headerPos = 3.5 / width = 40 / range = 0 ~ 9999
`<passabilityCol>` | header = "Passability" / headerPos = 32.5 / width = 130
`<roofCol>` | header = "Roof" / headerPos = 22.5 / width = 75
`<linkCol>` | header = "Link" / headerPos = 24.5 /  width = 75

*Note:*
* Default only applies if `<drawDefault>` is  true.
* `<fillCol>` and `<flammabilityCol>` - never go beyond or below the range of 0-100!
* `<baseHPCol>` and `<costCol>` - never go below 0 in range.

#### Example:
```XML
<configurator>
    <li>
        <thingList>
            <li><defName>testThing0</defName></li>
            <li><defName>testThing1</defName><pos>1</pos></li>
        </thingList>
        <labelCol>
            <header>Things</header>
            <headerPos>13</headerPos>
            <width>75</width>
        </labelCol>
        <costCol>
            <drawDefault>true</drawDefault>
            <x>80</x>
        </costCol>
    </li>
</configurator>
```

**Result:**
<img src="https://i.imgur.com/nuPNXkL.png" width=700 align="center">

### Extras:
* `<resetButton>` is a tag that displays a single button that can reset the properties of every column of its parent `<configurator>`. `<drawDefault>` applies to it.

