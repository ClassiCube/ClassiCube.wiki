Analysis is based on the decompiled source of the classic c0.30_01c client.

# Minecraft Map Generator Summary
**Parameters:**
* creator's name
* level width
* level depth
* level height

**Returns:**
* Minecraft level object

# Terms 

**Perlin Noise** is a noise function where the return value smoothly varies between input values close together <https://en.wikipedia.org/wiki/Perlin_noise>. It is implemented in a class with a method to create a noise distribution using a given pseudo-random number generator. After being initialised the noise function can be measured with a compute method which takes a 2D coordinate as input and returns a float which varies from -1 to 1 (inclusive?) Input can be a float or integer and the compute method will always return the same value given the same inputs.

**Octave Noise** is the summation of multiple noise functions where each function has differing frequency and amplitude. When computed it produces a series of results with smoothly varying noise at multiple scales, similar to a fractal or real world terrain height-maps. The implementation in Classic Minecraft is a class which takes as argument to its constructor an integer number of Perlin noise functions to compute and sum together. Each successive noise function/octave has twice the amplitude and half the frequency. This means that an Octave noise function of octave 8 will, when computed for a given 2D position, return a value from -128 to 128.

**Combined Noise** is used in Classic Minecraft to create a noise function where the rate of change of the returned value can vary over the 2D plane, eg. some valleys will be particularly steep while others have gentle slopes. This is achieved by taking one noise function and using its result to modify the arguments to a second noise function. The class prototype takes two noise functions as arguments, either Perlin or Octave noise functions. its compute method returns:
```
noise1.compute( x + noise2.compute(x,y), y)
```
Where x, y are the given 2D coords and noise1, noise2 are the two noise functions.

# Analysis
Generation of a Classic Minecraft map, as seen on the sadly defunct browser-embedded version of creative mode that used to be hosted on the main Minecraft site, goes through a sequence of generation steps each time a new map is created:
* choose map size
* create height-map, _"Raising..."_
* create strata, _"Soiling..."_
* carve out caves, _"Carving..."_
* create ore veins
* flood fill-water, _"Watering..."_
* flood fill-lava, _"Melting..."_
* create surface layers, _"Growing..."_
* create plants, _"Planting..."_

## Choose map size

The players is prompted to choose from 3 default sizes; small medium or large. Small is 128 by 128 blocks in x,z coordinates (width and depth), medium is 256 by 256 and large is 512 by 512. All of the options have a height of 64 blocks with a water level at height/2 = 32. The entire map is created at once on generation and the edges of the map are impassible with a bedrock seabed two blocks below the water level.

## Create height-map

Using:
* heightMap, a 2D array of size width X depth
* waterLevel, a constant of 32
* noise1, a combined noise function with two octave noise functions (of octave 8) as input.
* noise2, a combined noise function with two octave noise functions (of octave 8) as input.
* noise3, an octave noise function (of octave 6)

For each column in the x,z plane assign an elevation value to heightMap computed from:
```
Let heightLow be noise1.compute( x*1.3, z*1.3) / 6 - 4
Let heightHigh be noise2.compute( x*1.3, z*1.3) / 5 + 6

if noise3.compute(x,z) /8 > 0 {
    set heightResult to heightLow
} else {
    set heightResult to the maximum of heightLow and heightHigh
}

if heightResult < 0 {
    set heightResult to 8/10 its value
}

heightMap(x,z) is then set to the integer component of heightResult + waterLevel.
```

## Create strata

Using:
* blocks, a 3D array of size width x height x depth
* noise, an octave noise function (of octave 8)

For each column in the x,z plane populate blocks in array with stone-to-dirt and dirt-to-air transitions:
```
Let dirtThickness be noise.compute(x,z) / 24 - 4
Let dirtTransition be heightMap(x,z)
Let stoneTransition be dirtTransition + dirtThickness

for y in height {
    Let blockType be AIR
    if y equals 0 then blockType is LAVA
    else if y <= stoneTransition then blockType is STONE
    else if y <= dirtTransition then blockType is DIRT

    set block(x,y,z) to blockType
}
```
By doing so the block array is populated with lava at height 0, stone along with a variable thickness layer of dirt up to the heightMap elevation for that column and then air above.

## Carve out caves

This step involves creating multiple snaking caves of variable length which vary in direction and radius along their length. The total number of caves is given by width x height x depth / 8192

For each cave:
```
Let cavePos be a random point (x,y,z) within the (width,height,depth) space.
Let caveLength be randomFloat() * randomFloat() * 200

//cave direction is given by two angles and corresponding rate of change in those angles,
//spherical coordinates perhaps?
Let theta be randomFloat() * Pi * 2
Let deltaTheta be 0
Let phi be randomFloat() * Pi * 2
Let deltaPhi be 0

Let caveRadius be randomFloat() * randomFloat() 

for len in caveLength {
	set cavePos.x to previous value + sin(theta) * cos(phi)
	set cavePos.y to previous value + cos(theta) * cos(phi)
	set cavePos.z to previous value + sin(phi)
	
	set theta to deltaTheta * 0.2
	set deltaTheta to (previous value * 0.9) + randomFloat() - randomFloat()
	set phi to previous value/2 + deltaPhi/4
	set deltaPhi to (previous value * 0.75) + randomFloat() - randomFloat()
	
	if randomFloat >= 0.25 {
		Let centerPos be a new point with each component equal to
                cavePos.n + (randomInteger(4) - 2) * 0.2
		// eg. centerPos.x = cavePos.x + (randomInteger(4) - 2) * 0.2
		
		Let radius be (height - centerPos.y) / height
		set radius to 1.2 + (previous value * 3.5 + 1) * caveRadius
		set radius to previous value * sin(len * Pi / caveLength) 
		
		fillOblateSpheroid( centerPos, radius, AIR)	
	}
}
```

where fillOblateSpheroid is a method which takes a central point, a radius and a fillBlockID to use on the block array. 

For each entry (x,y,z) within -radius to +radius in the block array:
```
dx = x - center.x
dy = y - center.y
dz = z - center.z

if (dx^2 + 2 * dy^2 + dz^2) < radius^2 and point (x,y,z) falls within level bounds {
	if block(x,y,z) is STONE then replace block(x,y,z) with fillBlockID
}
```
Due to the multiplication of dy^2 by 2 this results in spaces which are wider than they are high.

## Create ore veins

The ore veins of coal, iron and gold are created in a similar manner to the caves, each is given an abundance value which affects the number of veins, vein length and radius of each vein. Abundances are;
0.9 for coal, 0.7 for iron and 0.5 for gold.

Number of veins is given by width x height x depth x abundance / 16384

For each ore vein:
```
Let veinPos be a random point (x,y,z) within the (width,height,depth) space.
Let veinLength be randomFloat() * randomFloat() * 75 * abundance

Let theta be randomFloat() * Pi * 2
Let deltaTheta be 0
Let phi be randomFloat() * Pi * 2
Let deltaPhi be 0

for len in veinLength {
	set veinPos.x to previous value + sin(theta) * cos(phi)
	set veinPos.y to previous value + cos(theta) * cos(phi)
	set veinPos.z to previous value + sin(phi)
	
	set theta to deltaTheta * 0.2
	set deltaTheta to (previous value * 0.9) + randomFloat() - randomFloat()
	set phi to previous value/2 + deltaPhi/4
	// unlike deltaPhi for caves, previous value is multiplied by 0.9 instead of 0.75
	set deltaPhi to (previous value * 0.9) + randomFloat() - randomFloat()
	
	// simpler derivation of radius here than for caves
	Let radius be abundance * sin(len * Pi / veinLength) + 1
	
	fillOblateSpheroid( veinPos, radius, oreBlockID)	
}
```
## Flood-fill water

Water is flood-filled into the map, spreading horizontally and down vertically, from the x,z edges of the map at a height of water level - 1. 

Some underground water sources are then added to the block array to create flooded caves. The number seeded is:
width x depth / 800

For each water source a random x and z coordinate value is chosen and the y coordinate is set to water level - 1, or water level - 2. If this position in the block array is AIR then the water flood-fills out and downwards.

## Flood-fill lava

The lowest layer of the block array is always lava, having been set so during strata generation. A few lava flooded caves might form. Only width x depth / 20,000 lava sources will be seeded.

For each lava source a random x and z coordinate value is chosen and the y coordinate is set to (water level - 3) x randomFloat() x randomFloat(). If the position is AIR then lava is flood-filled from that point.

## Create surface layers
// Todo
## Create plants
// Todo
# Final adjustments to returned object
// Todo