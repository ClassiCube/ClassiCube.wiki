## Information
##### Reminder: This is **not** a tutorial about how to write a physics engine. This is just to detail how ClassicalSharp's physics works, how it differs from classicube, etc.

These are some useful pages from minecraft wiki:
* [Motion of entities](http://minecraft.gamepedia.com/Entity#Motion_of_entities)
* [Transportation](http://minecraft.gamepedia.com/Transportation)
* [Bounding boxes](http://wiki.vg/Entities#Mobs)

***
## Physics cases
##### Ice sliding
| Image | Description |
| ------------- | ------------- |
| ![An image](https://docs.google.com/uc?id=0B3-MgrLED0ggVmdUZTBMcHNWOGs) | **ClassiCube** The client only appears to directly check if the block underneath is ice. This means it does not slide off ice into air, like the image. <br/> <br/> **ClassicalSharp** Duplicates the behaviour of ClassiCube.</p> |

Proper ice sliding into air can be achieved by changing the check from ```BlockUnderFeet == Block.Ice``` to:
```CSharp
BoundingBox bb = CollisionBounds;
bb.Min.Y -= 0.01f; bb.Max.Y = bb.Min.Y; 
if( TouchesAny( bb, b => b == (byte)Block.Ice )
```
***
##### Triple block jumps
(insert screenshot)

ClassiCube:

ClassicalSharp:
***
##### Liquid 'climbing'
(insert screenshot)

ClassiCube:

ClassicalSharp:
***
##### Liquid 'bouncing/bobbing'
(insert screenshot)

ClassiCube:

ClassicalSharp:
***