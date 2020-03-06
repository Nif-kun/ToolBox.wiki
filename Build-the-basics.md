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
<img src="https://i.imgur.com/GLdzY00.png" width=700 align="center">

The `<ToolBox.SettingsDef>` creates the button and content window of your settings. 

#### Children tags
* `<defName>` - acts as identifier for your settings. It is suggested to use unique names to avoid incompatibility.
* `<label>` - the displayed name of the category button.
* `<level>` - the layer position within the category list: Top, Middle, and Bottom. (Home button is at Top.)