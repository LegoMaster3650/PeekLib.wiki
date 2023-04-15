Welcome to the PeekLib wiki!  
# Getting Started
This mod allows you to let players "peek" into your items when held.  
Both the mainhand and offhand items can be peeked into, the offhand being above the offhand slot and the mainhand opposite of that location.  
For an example of what looks like, check out the [Images](https://www.curseforge.com/minecraft/mc-mods/peeklib/screenshots) page on CurseForge.  
Javadocs are your friend! The API is fully documented to hopefully minimize your confusion besides with how bad I am at writing docs :(  
For a quick start, call `PeekLibApi.registerRenderer(Item, IPeekRenderer)` and `PeekLibApi.registerOverride(PeekRendererOverride)` in an `InterModEnqueueEvent`  
(Make sure to use the MOD event bus!)  
`ItemPeekRenderer` and `FluidPeekRenderer` are the simplest implementations, just requiring a method to give an `ItemStack`/`FluidStack`  
`SimplePeekRenderer` is a slightly more advanced one, dealing with rendering a simple background slot for your but leaving foreground and rendering conditions up to you.  
More advanced guide coming soon.

# Warning
This mod uses some wacky coordinate systems, mostly based on the coordinates you'd provide to an `ItemRenderer` so you can easily provide them to said item renderer

# Example
The mod itself has a few (disabled by default) tests so you can see the simple way it works.  
[https://github.com/LegoMaster3650/PeekLib/blob/5858a65e1db5a0605effa344f7130f54b80df246/src/main/java/io/_3650/peeklib/client/PeekLibClient.java#L66-L104](https://github.com/LegoMaster3650/PeekLib/blob/5858a65e1db5a0605effa344f7130f54b80df246/src/main/java/io/_3650/peeklib/client/PeekLibClient.java#L66-L104)

# FluidRenderer
The mod also comes with a silly fluid renderer because there's no easy way to just draw a flat fluid texture :(  
It also can display a count.