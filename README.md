# EX No.4.2. CUT SECTION OF SOLIDS
## DATE:10/11/2026
### NAME : DHARSHINI S.S
### REF NO: 26019502

## AIM: 
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1.Set Up the Sketch and Centerline
   1.Create a sketch: Click Create Sketch in the toolbar and choose a vertical plane, such as the Front (XZ) plane.
   2.Draw the centerline: Use the Line tool (L) to draw a vertical line starting at the origin (0,0) going straight up.
   3.Set the total height: Press D (Sketch Dimension) and set this vertical line to 3.520.
   4.Convert to centerline: Select the vertical line and click Centerline in the Sketch Palette on the right.
![image](https://user-images.githubusercontent.com/113594316/198826239-a3d6ffd5-d409-46b0-ba88-3312e89e9834.png)

2.Draw the Base and Stem
   1.Bottom of the base: Draw a horizontal line from the origin (0,0) to the right with a length of 1.366.
   2.Outer base edge: From that right endpoint, draw a vertical line straight up with a length of 0.123.
   3.Sloped top of the base: Draw a line angling up and to the left from the top of the 0.123 edge. Dimension its upper endpoint to be 0.148 above the bottom horizontal line and 0.123 to the right of the vertical centerline.
   4.Stem wall: From that (0.123, 0.148) corner, draw a vertical line straight up with a length

![image](https://user-images.githubusercontent.com/113594316/198826244-f377f387-16af-4f89-a57d-1808083ce178.png)

3.Draw the Bowl (Arcs and Rim)
   1.Outer bowl curve: Go to Create > Arc > 3-Point Arc and draw an arc starting at the top of the 1.501 stem line and ending near the top height of the centerline.
   2.Constrain the outer arc: Dimension the arc radius to R2.261. Make sure its top endpoint is horizontally aligned with the top of your 3.520 centerline.
Position the arc center: Dimension the center mark (+) of this arc to be 0.721 to the left of the vertical centerline, and 1.986 vertically above the top of the 1.501 stem line.
   3.Top rim: From the top endpoint of the outer arc, draw a horizontal line to the left with a length of 0.148.
   4.Inner bowl curve: Draw a second 3-Point Arc from the left end of the 0.148 rim down to the vertical centerline.
   5.Constrain the inner arc: Dimension its radius to R2.113 and use the Concentric constraint so it shares the exact same center mark (+) as the outer arc.
   6.Verify the profile: Check that the entire shape turns shaded light blue, confirming a closed loop, and click Finish Sketch

![image](https://user-images.githubusercontent.com/113594316/198826257-ccfcfd0c-040a-459e-bb9f-93c375f9177f.png)

4.Revolve into a 3D Body
    1.Open Revolve: Go to Create > Revolve in the Solid tab.
    2.Select profile and axis: Click the shaded blue glass profile. If Fusion does not automatically select your vertical centerline as the Axis, click the axis selector and choose it manually.
    3.Complete the model: Confirm the Type is set to Full (360 degrees) and click O


 
 ![image](https://user-images.githubusercontent.com/113594316/198826282-7a4844a8-0cb2-4573-8940-9a60356b7d04.png)

## INPUT:

<img width="678" height="631" alt="Screenshot 2026-12-06 140414" src="https://github.com/user-attachments/assets/229952a8-c99d-4954-8728-b9dfa1fff7c4" />

## OUTPUT:
<img width="742" height="525" alt="Screenshot 2026-12-06 140902" src="https://github.com/user-attachments/assets/e033706e-bd73-4ab2-aff4-2dff1d03d40e" />


## RESULT:
Thus, the cut section for solid model is created.


