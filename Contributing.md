### How to contribute VoxelMap data
> Note that this will contain only the terrain data, and no waypoints.

- Windows: go to %appdata%\.minecraft\mods\VoxelMods\voxelMap\cache
- Mac: go to ~/Library/Application Support/minecraft/mods/VoxelMods/voxelMap/cache

Then create a `.7z`, `.zip`, or `.rar` archive containing the directory of the server, and send it to whoever manages the map data.
If it's a lot of data, you might need to upload it to a file hosting service of your choice (people seem to like [PixelDrain](http://pixeldra.in)).

When you use someone else's cache, please make sure the modification times on the `x,z.zip` files are set correctly, or your next contribution will mess up the map (draw old terrain over new for example), and this can't be mitigated. If the times are all a bit in the past, and not all the same (especially not the time you unpacked them), you're good.

### Why VoxelMap?
VoxelMap caches the visited, but not loaded parts of the worlds in a way that is very useful for drawing custom maps.
VoxelMap [stores per x/z coordinate](https://gist.github.com/Gjum/02b9555f08ac7e3c54098b23cd1c2a93) up to four kinds of blocks, the height, and both light levels, and generates the map images on the fly, making it possible to change any settings after you visited a region.

Because VoxelMap stores the rendered blocks, and not just images, it is possible to combine multiple caches into one, even if there are conflicts between them.
For example: a new contribution contains old data for a region, but the current main cache has more recent data, so we use the more recent data instead of overwriting it with the older data.

**Why not JourneyMap?** JourneyMap only saves the generated PNGs, and only for the preconfigured modes. While it is possible to combine the rendered images of VoxelMap and JourneyMap, it makes it very difficult to update the map later with more recent data.