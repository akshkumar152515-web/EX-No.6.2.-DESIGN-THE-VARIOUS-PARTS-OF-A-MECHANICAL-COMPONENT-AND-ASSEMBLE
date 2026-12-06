# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:06-12-2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
1.Create the Chair Legs: Go to Solid, click Create, and select Create Sketch on the Bottom (X-Y) Plane. Select Sketch, click Create, choose Rectangle, and select 2-Point Rectangle to draw a 6 x 6 square. Click Finish Sketch. Go to Solid, click Create, select Extrude, enter a height of 40, and click OK. Save as Chair_Leg.


2.Go to File and select New Design. Create a sketch on the Bottom (X-Y) Plane using 2-Point Rectangle to draw a 47 x 49 rectangle. Click Finish Sketch. Go to Solid, click Create, select Extrude, enter a thickness of 6, and click OK.

3.Create the Backrest Posts: Go to File and select New Design. Create a sketch on the Right (Y-Z) Plane. Use Sketch, Create, Line to draw the angled post rising 56 units above the seat with a base depth of 64 units. Use Sketch, Modify, Fillet to add top radii of 2 and 3. Click Finish Sketch, extrude by 6 units, and save 

4.Go to File and select New Design. Create a sketch on the Front (X-Z) Plane using 2-Point Rectangle to draw a 35 x 4 rectangle. Click Finish Sketch, extrude by 2 units.
<img width="512" height="615" alt="Screenshot 2026-12-06 140809" src="https://github.com/user-attachments/assets/0f7ed785-fb29-45f4-a402-482395c476ad" />


5.Go to File and select New Design, then save as Chair_Assembly. Open the Data Panel on the left, right-click Seat, and select Insert into Current Design. Click OK, then right-click Seat in the Browser tree and select Ground.

6.Right-click Chair_Leg in the Data Panel and select Insert into Current Design four times. Go to Assemble and select Joint. Match the top corner of each leg to the bottom corner of the Seat using a Rigid joint and click OK.

7.Insert Backrest_Post twice from the Data Panel. Go to Assemble, select Joint, and join the bottom face of each post to the rear corners of the Seat. Use Flip if needed and click OK.

8.Insert Backrest_Slat twice from the Data Panel. Go to Assemble, select Joint, and join the first slat between the posts 20 units above the seat. Join the second slat 16 units above the first slat.

9.Click the Design switcher in the top-left corner, go to Drawing, and select From Design. Choose your sheet size and click OK. Use Drawing Views, Base View to place the Front View, then use Drawing Views, Projected View to place the Side and Isometric views. Use Dimensions, Dimension to label the measurements.

10.Click from design and mark dimensions.

<img width="263" height="538" alt="Screenshot 2026-12-06 161046" src="https://github.com/user-attachments/assets/e1d1f3f3-c177-4050-b7e2-dc5d64ceab24" />

## INPUT: 

<img width="983" height="690" alt="Screenshot 2026-12-06 174045" src="https://github.com/user-attachments/assets/75c6d43e-6453-42fe-8dbe-7d96698e8f4a" />


## OUTPUT:

<img width="727" height="866" alt="Screenshot 2026-12-06 173405" src="https://github.com/user-attachments/assets/2a21a5e1-82dc-48cb-97cc-7acb6b7539e3" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
