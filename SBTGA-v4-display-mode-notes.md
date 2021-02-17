# SBTCVM Gen 4 - SBTGA v4 display mode notes:
## 4:3
192x144     
384x288    
768x576    

## 16:9 (rounded down from a 256x144 'base')
240x144    
480x288     
960x576     


## Colorspaces (we may only support some of these in the 3D pipeline):
1, 2, 3, 4, and 6 trit indexed modes      
3, 6, 9(see A), & 12 trit RGB modes.     

A: _needed by 9-trit ARGB colorspace, regardless of how Gen 4 emulates the Gen 2 plotter modes._

## Text modes:

We need to figure out a sane text mode system, that supports things like TUI applications.

Also, we will need at least a _compatibility mode_ for Gen 2's default TTY mode.
How compatible it needs to be is debatable.

## Legacy modes:

A: run both Gen 2 plotter modes in the closest 4:3 resolutions above,
turning the plotter modes into a feature to draw basic shapes onto the framebuffers.

B: handle the plotter modes specifically. (easier by a LONG SHOT.)

Either way, compatibility doesn't need to be _perfect_ if it means better performance.