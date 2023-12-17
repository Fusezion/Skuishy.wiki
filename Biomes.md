# Making a biome
Tutorial for making a biome
In order to make a biome, you need to use the SecCreateBiome section.
## Syntax:
```livescript
(create|make) [a] [new] biome for %world%:
    name: %string% # not optional
    temperature: %integer% # not optional
    temperature modifier: %tempmod% # not optional
    downfall: %integer% # not optional 
    sky color: %color% # not optional
    fog color: %color% # not optional
    water color: %color% # not optional
    water color fog: %color% # not optional
    grass color: %color% # not optional
    foliage color: %color% # not optional
    grass color modifier: %grassmod% # not optional
```
### Section:
```livescript
(create|make) [a] [new] biome for %world%:
```
The section that makes the biome (world specific).
### Name:
```livescript
    name: %string% # not optional
```
The name of the biome, will show the biome as skuishy:name.
### Temperature:
```livescript
    temperature: %integer% # not optional
```
The temperature of the biome, don't really know what this does, likely relating to how mobs can spawn.
### Temperature Modifier:
```livescript
    temperature modifier: %tempmod% # not optional
```
The temperature modifier of the biome, don't really know what this does, likely relating to how mobs can spawn.
### Downfall:
```livescript
    downfall: %integer% # not optional
```
The downfall of the biome, relating to the rate of the random fire extinction.
### Sky Color:
```livescript
    sky color: %color% # not optional
```
The color of the sky in the biome, will show the sky as the specified color.
### Fog Color:
```livescript
    fog color: %color% # not optional
```
The color of the fog in the biome, will show the fog as the specified color.
### Water Color:
```livescript
    water color: %color% # not optional
```
The water color in the biome, will show the water as the specified color.
### Water Fog Color:
```livescript
    water fog color: %color% # not optional
```
The water fog color in the biome, will show the water fog as the specified color when you are underwater.
### Grass Color:
```livescript
    grass color: %color% # not optional
```
The grass color in the biome, will show the grass as the specified color.
### Foliage Color:
```livescript
    foliage color: %color% # not optional
```
The foliage color in the biome, will show the foliage (a.k. leaves) as the specified color.
### Grass Color Modifier:
```livescript
    grass color modifier: %grasscolormod% # not optional
```
The grass color modifier of the biome, don't really know what this does.
## Example:

```livescript
some event:
    create a new biome for player's world:
        name: "test"
        temperature: 0
        temperature modifier: none
        downfall: 0
        sky color: red
        fog color: white
        water color: yellow
        water fog color: orange
        grass color: purple
        foliage color: blue
        grass color modifier: none
```
## Output:
![Biome Showcase](https://github.com/aabssmc/Skuishy/assets/53542804/34217c1f-fe2c-4911-88b2-e6667ab0c3d0)

## Tutorial:
1. Create the biome with SecCreateBiome.
2. Reload the skript/script and execute the event to make the biome.
3. Restart your server.
4. Use worldedit or a secondary plugin to set the biome of a area.
5. Relog.