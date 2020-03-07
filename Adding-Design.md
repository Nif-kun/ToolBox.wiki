### Design tag
Before we add any texts, images, or textboxes, we first need to build the parent tag that will allow this. That tag would be `<design>` list, a child tag of `<ToolBox.SettingsDef>`.

```XML
<ToolBox.SettingsDef>
    <defName>TestMod</defName>
    <label>TestMod</label>
    <level>Middle</level>
    <design>
        <li>
            <!--label, image, textbox tags-->
        </li>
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
`<label>` list acts as a paragraph. It displays text and wraps it based on the given width, textbox, or content window.

