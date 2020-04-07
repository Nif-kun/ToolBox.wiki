<img src="https://i.imgur.com/06kBl8a.jpg" align="center">

---

## Make your own mod settings!
ToolBox is an XML based framework, designed for making mod settings that allow changes to ThingDef properties. Examples: cost, hitpoints, beauty, etc. It can also be used to provide a guide or information regarding your mod. It currently has 10 property widgets that can be applied to a ThingDef, and will continue to expand in the future.

*Note: the settings will appear inside of the ToolBox settings. It does not act as an independent settings*

### Features:
* Configurable ThingDef properties 
* Customizable input fields
* Easily updatable listing of ThingDefs
* Live updates to most of the properties
* Supports images
* Auto adjusting content window
* Text based and line separator tags

### Changelog
* Minor Update (v1.0.2.2) [04/07/20]
  * Added <terrainCol> for creating TerrainAffordanceNeeded option button.
* Minor Update (v1.0.1.2) [03/10/20]
  * SettingsDef level default is now Middle.
  * Any LinkFlags that already exists will not be added in the listOptions.
  * Added `<label>` in `<thingList>`. It will replace the collected ThingDef label/name and allow custom labels.
  * `<label>` for `<textBox>` now has an option to center text: (bool)`<center>`.
  * Added `<line>` which creates a line depending on lineType: Vertical or Horizontal.
* Build update (v1.0.0.2) [03/07/20]
  * Changed the default min of beautyCol to -99999 instead of -9999.
* Build update (v1.0.0.1) [03/06/20]
  * Default header of '<flammabilityCol>' is now "Flammability" instead of "Burn". The width and header position has been adjusted.