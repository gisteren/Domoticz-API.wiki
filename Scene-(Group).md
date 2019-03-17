* [Constants](#constants)
* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Constants

| Name        | Value |
| :---        | ---:  |
| STYPE_SCENE | 0     |
| STYPE_GROUP | 1     |

## Methods

| Method         | Description                                | Example
| :---           | :---                                       | :---
| **\_\_init__** | Initializes the Scene class                | scene = dom.Scene(server, "Test", dom.Scene.STYPE_SCENE)
| **add**        | Will add the Scene to Domoticz             | scene.add()
| **delete**     | Delete the Scene in Domoticz               | scene.delete()
| **exists**     | Will check if the Scene exists in Domoticz | if scene.exists():<br/>&nbsp;&nbsp;&nbsp;&nbsp;...

## Properties

| Property         | Set   | Description
| :---             | :---: | :---
| **description**  |  ✔️  | Description of the Scene
| **favorite**     |  ✔️  | Favorite to show on Domoticz dashboard
| **idx**          |       | Gives you the Idx value as can be found on the `Devices` page in Domoticz.
| **lastupdate**   |       | Datetime scene/group last updated
| **name**         |  ✔️  | Name of the Scene
| **offaction**    |  ✔️  | Action to switch off the scene/group
| **onaction**     |  ✔️  | Action to switch on the scene/group
| **protected**    |  ✔️  | (Un)set scene/group protected
| **server**       |       | Domoticz server object where to maintain this scene/group
| **status**       |  ✔️  | Status of the scene/group. Can be ON or OFF
| **timers**       |       | 
| **type**         |  ✔️  | Type of the scene. Can be Scene.STYPE_SCENE or Scene.STYPE_GROUP
| **usedbycamera** |       | Used by camera?

