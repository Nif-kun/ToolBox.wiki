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
* (string)`<defName>` - acts as identifier for your settings. It is suggested to use unique names to avoid incompatibility.
* (string)`<label>` - displayed name of the category button.
* (CategoryLevel)`<level>` - layer position within the category list: Top, Middle, and Bottom.
* (float)`<position>` - the button position within the layer. (Lower value is displayed at top.)
* (float)`<width>` and `<height>` - applies to the size of the content window.
* (bool)`<scrollbar>`