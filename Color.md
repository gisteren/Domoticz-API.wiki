* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Methods

| Method     | Description                                  | Example
| :---       | :---                                         | :---
| \_\_init__ | Initializes the Color class                  | color = dom.Color( ... )

## Properties

| Property              | Description
| :---                  | :---
| m                     | Mode [*](#mode)
| t:                    | Range: 0 .. 255, Color temperature (warm / cold ratio, 0 is coldest, 255 is warmest)
| r:                    | Range: 0 .. 255, Red level
| g:                    | Range: 0 .. 255, Green level
| b:                    | Range: 0 .. 255, Blue level
| cw:                   | Range: 0 .. 255, Cold white level
| ww:                   | Range: 0 .. 255, Warm white level (also used as level for monochrome white)

### Mode

| Value                 | Description
| ---:                  | :---
| 0                     | Illegal (None)
| 1                     | White. Valid fields: none.
| 2                     | White with color temperature. Valid fields: t
| 3                     | Color. Valid fields: r, g, b.
| 4                     | Custom (color + white). Valid fields: r, g, b, cw, ww, depending on device capabilities.