# Options  
### Select New Edge Loops
Automatically select the newly created edge loop(s).  
![](https://github.com/Jrome90/Fast-Loop-Images/blob/main/Demo_Select_New.gif)

### Even  
The shape of the inserted loop matches the shape of the loop indicated by the pink dot.  
![](https://github.com/Jrome90/Fast-Loop-Images/blob/main/Demo_Even.gif)

### Flip  
Flip is primarily used when even is active to match the shape of the other edge loop (Same behavior as blender's loop cut and slide operator).  
This can also be used to change the vertex that is used to calculate both the factor and the offset values displayed in the header.  
Or in other cases where flipping to use the other side makes sense.
   
Even And Flipped  
![](https://github.com/Jrome90/Fast-Loop-Images/blob/main/Demo_Even_Fipped.gif)

Multi Loop Offset(MLO) And Flipped  
![](https://github.com/Jrome90/Fast-Loop-Images/blob/main/Demo_MLO_Flipped.gif)

Multi Loop, Mirrored, And Flipped  
![](https://github.com/Jrome90/Fast-Loop-Images/blob/main/Demo_MultiLoop_Flipped.gif)   
When Multi Loop mode is active along with the mirrored sub mode (with MLO off), you cannot pass through to the other side without enabling flip.  
This is intentional to reduce confusion when there are multiple loops and they overlap with the mirrored loops.

### Multi Loop Offset (MLO)  
Offset the loops so that one loop is directly under the mouse.  
![](https://github.com/Jrome90/Fast-Loop-Images/blob/main/Demo_MultiLoopOffset.gif)

### Freeze Edge
Freeze the edge to stop updating the current edge when hovered over.  
If a loop is inserted while the edge is frozen, the edge is unfrozen.