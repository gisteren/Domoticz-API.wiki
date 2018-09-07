* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Methods

| Method     | Description                                  | Example
| :---       | :---                                         | :---
| \_\_init__ | Initializes the Color class                  | color = dom.Color( ... )

## Properties

| Property | Set                | Description
| :---     | :---               | :---
| m        |                    | Mode: 0 ... 4 ([more...](#mode)).
| t        | :heavy_check_mark: | Range: 0 ... 255. Color temperature (cold/warm ratio, 0 is coldest, 255 is warmest).
| r        | :heavy_check_mark: | Range: 0 ... 255. Red level.
| g        | :heavy_check_mark: | Range: 0 ... 255. Green level.
| b        | :heavy_check_mark: | Range: 0 ... 255. Blue level.
| cw       | :heavy_check_mark: | Range: 0 ... 255. Cold white level.
| ww       | :heavy_check_mark: | Range: 0 ... 255. Warm white level (also used as level for monochrome white).
| color    |                    | Gives color in Domoticz format, eg.: {"m":3,"t":0,"r":0,"g":0,"b":50,"cw":0,"ww":0}.

### Mode

| Value                 | Description
| ---:                  | :---
| 0                     | Illegal (None)
| 1                     | White. Valid properties: none.
| 2                     | White with color temperature. Valid properties: t
| 3                     | Color. Valid properties: r, g, b.
| 4                     | Custom (color + white). Valid properties: r, g, b, cw, ww, depending on device capabilities.

## Examples
