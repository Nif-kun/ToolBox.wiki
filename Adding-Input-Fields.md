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
`<costCol>` | header = "Cost" / headerPos = 5 / width = 40 / min & max = 1-9999
