### Configurator tag
The primary use of ToolBox is to provide input fields to change ThingDef properties. However, ToolBox doesn't really know what ThingDef(s) we want to change. And for that, we first need to add `<configurator>`; a child tag of `<ToolBox.SettingsDef>`. 

```XML
<ToolBox.SettingsDef>
    <defName>TestMod</defName>
    <label>TestMod</label>
    <level>Middle</level>
    <configurator>
        <thingList>
            <!--list of ThingDefs-->
        </thingList>
    </configurator>
</ToolBox.SettingsDef>
```

We will then need the `<thingList>` tag to get which ThingDefs to change value. Keep in mind, `<thingList>` is a listing of ThingProp class, meaning any of it's child tags must be inside an `<li>` tag.

The `<thingList>` has only two tags:
* [string]`<defName>` - the defName of the ThingDef that will have its value changed;
* [float]`<pos>` - the displayed position of the ThingDef. (lower value is displayed at top.)

*Note: `<pos>` has a default of 0.0*

```XML
<configurator>
    <thingList>
        <li><defName>testThing0</defName></li>
        <li><defName>testThing1</defName><pos>1</pos></li>
    </thingList>
</configurator>
```

result: