* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Methods

| Method     | Description                                  | Example
| :---       | :---                                         | :---
| **\_\_init__** | Initializes the Color class                  | color = dom.Color( ... )

## Properties

| Property  | Set   | Description
| :---      | :---: | :---
| **m**     |       | Mode: 0 ... 4 ([more...](#mode)).
| **t**     |  ✔️  | Range: 0 ... 255. Color temperature (cold/warm ratio, 0 is coldest, 255 is warmest).
| **r**     |  ✔️  | Range: 0 ... 255. Red level.
| **g**     |  ✔️  | Range: 0 ... 255. Green level.
| **b**     |  ✔️  | Range: 0 ... 255. Blue level.
| **cw**    |  ✔️  | Range: 0 ... 255. Cold white level.
| **ww**    |  ✔️  | Range: 0 ... 255. Warm white level (also used as level for monochrome white).
| **color** |       | Gives color in Domoticz format, eg.: {"m":3,"t":0,"r":0,"g":0,"b":50,"cw":0,"ww":0}.

### Mode

| Value                 | Description
| ---:                  | :---
| **COLOR_MODE_NONE**   | Illegal (None)
| **COLOR_MODE_WHITE**  | White. Valid properties: none.
| **COLOR_MODE_TEMP**   | White with color temperature. Valid properties: t
| **COLOR_MODE_RGB**    | Color. Valid properties: r, g, b.
| **COLOR_MODE_CUSTOM** | Custom (color + white). Valid properties: r, g, b, cw, ww, depending on device capabilities.

## Examples
