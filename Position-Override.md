# Position Override  
For any number of loops(up to nine), position override gives you full control over where you place each individual loop along an edge.  

![](https://github.com/Jrome90/Fast-Loop-Images/blob/main/Position_Override_UI.png)
### Slots
There are nine slots. Each slot has N editable values equal to its slot number. The current slot depends on the number of loops you are inserting.  
If you are inserting a single loop then the current slot is one. If you are inserting three loops then the current slot would be three. And so on.  


### Interpolation Types:
There are two interpolation types: Percentage and distance.
Percentage places each loop at a percentage between 0-100% where 0% is at the pink dot displayed on the screen.  
Distance is relative to the pink dot on the screen. What that means is that if you have two loops. One set to 0.1m and the other set to 0.5m. 
The first one will be 0.1m from the pink dot with an edge length of 0.1m and the other will be 0.5m from the pink dot with an edge length of 0.4m.  
Each interpolation type is stored as a separate value.

### Edit
Change the position of each loop by clicking in the "Loop Positions" list and typing in a value.  
Or reset the positions back to their defaults for that Slot with the reset button. The default values for the percentage interpolation is evenly spaced (uniform) positions.
For distance the default is 0.

### Compatible Options and Sub Modes
* Flip
* Even
* Mirrored
* Perpendicular 

## Limitations
There are a couple limitations to position override.  
The first is that this only works with up to nine loops. After going above nine loops, position override is ignored.  
Secondly you must keep the list in ascending order (e.g. first in list is 10% and second is 15%). Not doing this will result in overlapped geometry.
