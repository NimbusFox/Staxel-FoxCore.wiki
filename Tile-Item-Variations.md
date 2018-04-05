# Overview
The variations system in the Fox Core mod allows content modders to make multiple variations of their content without having to go into a voxel editor to change the colors whilst also grouping tiles/items together when overriding their properties.

# palettes.json
To create color variations you will need to create a palette for the variation.

These use hexcode colors (e.g. FF0000 = Red)

E.g
```JSON
{
    "Palette name": {
        "colorToReplace": "newColor",
        "2ndColorToReplace": "2ndNewColor"
     },
     "2nd Palette": {...}
}
```
The palettes.json file can be placed anywhere in your mods folder and can be in your mods folder as many times as you want to allow you to keep your mod folder organised. But all palettes are global for your mod. So no matter where you place your palettes.json files. All variations.json files can access the palettes contained inside.

E.g
```
mod folder |
    palettes.json
    Variants |
        palettes.json
```
# variations.json
Just like the palettes.json file. This file can be placed anywhere in your mods folder and as many times as you want. 

Be aware this can break the content builder if 2 or more palettes.json contain the same variation.

To create a variation of a tile/item you will need the following layout
```JSON
{
    "Tiles": {
    },
    "Items": {
    }
}
```