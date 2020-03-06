### SettingsDef
Before we start adding any tags that displays input fields or texts, we'll first need to create the main def that makes the settings itself: <ToolBox.SettingsDef>

```XML
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
    <ToolBox.SettingsDef>
        <defName>TestMod</defName>
	<label>TestMod</label>
    </ToolBox.SettingsDef>    
</Defs>
```

Result:
<img src="https://i.imgur.com/SY5PMKl.png" width=700 align="center">

The `<ToolBox.SettingsDef>` creates the button and content window of your settings. 

#### Children tags
Data type | Tags | Description | Default
----------|------|-------------|--------
string | `<defName>` | acts as identifier for your settings. It is suggested to use unique names to avoid incompatibility. | null
string | `<label>` | displayed name of the category button. | null
CategoryLevel  | `<level>` | layer position within the category list: Top, Middle, and Bottom. | Middle
float | `<position>` | the button position within the layer. (Lower value is displayed at top.) | 0.0
float | `<width>`,`<height>` | applies to the size of the content window. | 0.0 (*auto adapts*)
bool | `<scrollbar>` | either shows or hide the scrollbar of the content window. However, scrollbars will only appear if the size of the window is bigger than the default. | true