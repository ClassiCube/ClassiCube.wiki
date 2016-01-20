This page demonstrates the process of reverse engineering the lava animation from MineCraft classic.

First, a plot of the R, G, and B components of randomly selected pixel.
![Graph of R, G, B, components of a randomly selected pixel.](https://cloud.githubusercontent.com/assets/6509348/12446024/c8cccc7c-bfbb-11e5-8846-760fbd9e332b.png)

It can be clearly seen from this that all the components use the same basic algorithm, except that they are offset and scaled by different values.