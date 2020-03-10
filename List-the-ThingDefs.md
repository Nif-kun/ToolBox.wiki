### Configurator tag
The primary use of ToolBox is to provide input fields to change ThingDef properties. However, ToolBox doesn't really know which ThingDef(s) to modify. And for that, the `<configurator>` must first be added; a child tag of `<ToolBox.SettingsDef>`. However, do note, `<configurator>` is a list, meaning any of it's tags must be inside an `<li>` tag.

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

`<thingList>` will then be added, to get which ThingDefs to change value. Much like the `<configurator>`, `<thingList>` is also a listing, therefore any tags must also be inside an `<li>`.

The `<thingList>` only has three tags:
* [string]`<defName>` - the defName of the ThingDef that will have its value changed;
* [string]`<label>` - replaces the default label of the selected ThingDef.
* [float]`<pos>` - the displayed position of the ThingDef. (lower value is displayed at top.)

*Note: `<pos>` has a default of 0.0*

```XML
<configurator>
    <li>
        <thingList>
            <li><defName>testThing0</defName></li>
            <li><defName>testThing1</defName><pos>1</pos></li>
        </thingList>
    </li>
</configurator>
```