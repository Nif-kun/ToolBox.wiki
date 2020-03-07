### Configurator tag
The primary use of ToolBox is to provide input fields to change ThingDef properties. However, ToolBox doesn't really know which ThingDef(s) we want to change. And for that, we first need to add the `<configurator>`; a child tag of `<ToolBox.SettingsDef>`. However, do note, `<configurator>` is a listing of the UI_Configurator class, meaning any of it's child tags must be inside an `<li>` tag.

```XML
<ToolBox.SettingsDef>
    <defName>TestMod</defName>
    <label>TestMod</label>
    <level>Middle</level>
    <configurator>
        <li>
            <thingList>
                <!--list of ThingDefs-->
            </thingList>
        </li>
    </configurator>
</ToolBox.SettingsDef>
```

We will then need the `<thingList>` tag to get which ThingDefs to change value. Much like the `<configurator>`, `<thingList>` is also a listing, therefore any child tag must also be inside an `<li>`.

The `<thingList>` only has two tags:
* [string]`<defName>` - the defName of the ThingDef that will have its value changed;
* [float]`<pos>` - the displayed position of the ThingDef. (lower value is displayed at top.)

*Note: `<pos>` has a default of 0.0*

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

***

#### Child tags of Configurator
Most of the tags that the `<configurator>` has are input columns. It automatically creates an input field from top to bottom, based on the number of ThingDefs in `<thingList>`. In other words, we only need to add an item in `<thingList>`; no need to add more columns. 

Every input column has child tags designed for customizing. However, it is still quite limited. The height of a column does not apply on every input field, but instead the whole column itself. And as for changing the range of input, certain tags does not allow it. It is possible but will cause problems. Fill for example: it can only go from 0-100.

