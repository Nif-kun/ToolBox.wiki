### ThingDef Properties
Mods that uses ToolBox will have default ThingDef properties and is labeled based on what is it is. However, there may be instances when a mod has relabeled the widgets. Example: Fill is labeled as Cover. There are also varying update types to a property, such as Cost requiring a game restart while Beauty updates after change. Reload required changes are updated live, however, it will not function fully as intended. Reloading the save would fix those issues.

*Note: Label simply displays. It cannot be changed. (Not yet that is.)*

Properties | Description | Update Type
-----------|-------------|------------
Label | the name of the ThingDef | Does not apply
Cost | amount of resources needed to construct. | Restart required
Beauty | rate of how enjoyable an object is to look at. | Live change
BaseHP | base MaxHP of an object, multiplied with the material. | Live change
Fill | percent of cover an object provides. | Live change
Path | reduction of movement to pass through an object. | Live change
Flammability | rate of how likely and strong an object burns. | Live change
Work | time it takes to build an object based on gameticks. 60 ticks is one second. | Live change
Passability | an object's state of being passable: Impassable, PassThroughOnly, or Standable. | Live change
Roof | an object's roofing mode: Auto, Manual, or None | Reload required
Link | type of link an object can connect to. There are 16 core linkFlags. | Reload required
Terrain | an object's terrain requirement: Light, Medium, Heavy. | Live change