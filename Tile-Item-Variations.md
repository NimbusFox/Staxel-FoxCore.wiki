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
> To find out a tile's TileCode please visit this website [http://staxel-db.com/](http://staxel-db.com/)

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
## Tiles
Tiles are the easier of the two in terms of variation as you only need to know the TileCode of the tile you will be making a variation of.
```
dirt = staxel.tile.dirt.Dirt
```
If the target TileCode does not exist in the game the variations will not be created and the Content Builder will continue to validate the files. There are checks in place to try and stop the Content Builder from crashing.

So let's add our TileCode to the json
```JSON
{
    "Tiles": {
        "staxel.tile.dirt.Dirt": {
        }
    }
}
```
The next layer needs to be the tile we are making the variant of
```JSON
{
    "Tiles": {
        "staxel.tile.dirt.Dirt": {
            "mods.NimbusFox.RainbowDirt.Red": {
            }
        }
    }
}
```
Now you will need to find the colors you are going to replace and create a palette which we will call rainbowRed for now.
Once you have created the rainbowRed palette we will then add it to our new variation
```JSON
{
    "Tiles": {
        "staxel.tile.dirt.Dirt": {
            "mods.NimbusFox.RainbowDirt.Red": {
                "Palettes": [
                    "rainbowRed"
                ]
            }
        }
    }
}
```
Now run the content builder and a new folder will appear once the Content builder is done and you will now have red dirt in the world of Staxel which you can spawn with `/spawnTile mods.NimbusFox.RainbowDirt.Red`

This will cause the new tile to spawn into your inventory.

Keep in mind "Palettes" is case sensitive and must have the capital P at the beginning.

Palettes can have as many palettes as you wish as long as you spell the palette name correctly as this is also case sensitive.

There is also a optional property you can add to this file. `Overrides` acts as if it is the actual tile/item file and places in properties on top of the base tile properties that get imported for the new object. This allows you to set selling prices and other such settings. I would recommend following [http://wiki.playstaxel.com/Modding](http://wiki.playstaxel.com/Modding) if you have never added in a tile/item before and any property that they offer in the wiki is available to be placed in the overrides section

```JSON
{
    "Tiles": {
        "staxel.tile.dirt.Dirt": {
            "mods.NimbusFox.RainbowDirt.Red": {
                "Palettes": [
                    "rainbowRed"
                ],
                "Overrides": {
                    "Property": "Value"
                }
            }
        }
    }
}
```

## Items
Just like the tutorial above for Tiles it is very similar

The only difference is that items requires it's config location

E.g.
```
Pickaxe = staxel/item/harvesting/Pickaxe.item
```
So taking the config above and making some minor changes we get the following
```JSON
{
    "Items": {
        "staxel/item/harvesting/Pickaxe.item": {
            "mods.NimbusFox.Red.Pickaxe": {
                "Palettes": [
                    "rainbowRed"
                ],
                "Overrides": {
                    "Property": "Value"
                }
            }
        }
    }
}
```
