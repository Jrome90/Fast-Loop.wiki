# Version 0.0.9
## New Features  
### Fast Loop:  
Insert loops into triangle fans.  
<img src="https://github.com/Jrome90/Fast-Loop-Images/blob/main/Triangle_Fan_Insert.gif" width="256" height="256">  
Results vary depending on the face the mouse cursor is over. One side of an edge will give expected result, while the other gives bad results.


Position Override:
[Click here for more Info](https://github.com/Jrome90/Fast-Loop/wiki/Position-Override)

New submode: Perpendicular. Insert loops perpendicular to the edge. Toggle Hotkey(/)  
<img src="https://github.com/Jrome90/Fast-Loop-Images/raw/main/Demo_Perpendicular.gif" width="256" height="256">

Edge Slide:  
  Edge Constrained Translation:  
    Hold shift down while ECT is active to disable constrain to bounding edges.

## Changes:
Preferences:  
option to not draw lines that are behind geometry  
option to toggle edge slide with spacebar to accommodate maya style nav users.  
option to not draw lines that are behind geometry.  

### 0.0.9b:
* Added a display settings tab.
* moved option to not draw lines that are behind geometry to the display settings tab. 
* Change the size of the preview lines in pixels.
* Customize the colors of the preview lines.
* Draw the points that make up the loops.
* Change their size and customize their color.
* Enable occlusion of the points behind geometry.

### 0.0.9c
* Custom keymapping for Fast Loop. Modifier keys are not supported. 

Fast Loop:  
W to toggle change scale (Hold shift while changing scale for better precision)  
C to toggle midpoint insertion  
O to toggle multi loop offset
 
ctrl+left left click to select a loop  
ctrl+shift+left click to remove loops  

Changed Lock points hotkey to X Key   

Mirrored mode is now a sub mode. It works with both single and multi loop.  

Turning on the set flow button in the pie menu or set flow options makes it so that every loop inserted has the flow set.  
Holding shift while it is active inverts that behavior.

Added an Option to select the newly created edge loop(s) Toggle Hotkey(Q)  

  Right Click pie menu:  
	Activate Edge slide by switching the mode to edge slide in the pie menu.  

### 0.0.9c  
* Pressing the , key Freezes the edge to stop the current edge from changing when hovering over other edges. Inserting a loop while an edge is frozen automatically unfreezes the edge.
* Switch back to Fast Loop by pressing the keys 1-9 while edge slide is active. Only works when activated by spacebar or the pie menu.
* Hotkeys displayed in the status bar are text only. Icons were removed. 

### 0.0.9d 
* When an edge is frozen, Loop preview lines are now drawn when the mouse is not hovering over geometry.
* If an edge is frozen, and position override is active, the loop preview will update in real time when changing values in the list.

## Bug Fixes:
The advanced variant didn't swap left and right click when the option to do so was enabled.  
Drawing lines had one too many indices resulting in a line going from the last point to the origin.  

Undoing while the tool is active caused multiple instances of the modal operator to run simultaneously.  
To fix this I needed a way to prevent it from running again. But now if it errors then The running state will get stuck on true.
To remedy this I added a button in the user prefs to reset the state.
**This is only needed if you used the Active tool**