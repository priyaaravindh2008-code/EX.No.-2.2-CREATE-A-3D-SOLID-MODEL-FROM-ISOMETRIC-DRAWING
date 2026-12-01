# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

PROCEDURE (AUTODESK FUSION 360) 


Step 1: 

 Modeling the Base Plate 
Open Autodesk Fusion 360 and create a new design. Click on Create Sketch and select the XY Plane (Top Plane).
Use the Slot tool (or draw two circles of radius R18 connected by lines) to create the base plate profile with an overall length/width of 56 mm.  
PNG 
Inside the circular ends, sketch two concentric circles, each with a diameter of 
ϕ16 mm.  
PNG 
Click Finish Sketch. 
Press E (Extrude), select the base profile (excluding the holes), and extrude it upwards by 8 mm to form the base plate.  PNG

<img width="747" height="397" alt="image" src="https://github.com/user-attachments/assets/0b0d8e14-1997-4e21-a3f4-35f2ca2f33b4" />

Step 2: 

 Modeling the Vertical Column and Applying Chamfer (Two Distances Mode) 
Select the top face of the base plate and click Create Sketch.
Draw a rectangle for the vertical column with a width of 40 mm positioned centrally, extending up to a height/depth reference of 32 mm.  
PNG 
Click Finish Sketch. 
Press E (Extrude), select the rectangular profile, and extrude it upwards by 32 mm.  
PNG 
Apply Chamfer in Two Distances Mode: 
Go to the top toolbar and navigate to Modify > Chamfer. 
Click on the specific edge(s) of the vertical column where the chamfer needs to be applied. 
In the Chamfer dialog box, change the Type dropdown selection from Equal Distance to Two Distances. 
Enter the required Distance 1 and Distance 2 values according to your specification, and click OK.

<img width="747" height="350" alt="image" src="https://github.com/user-attachments/assets/bd6b85f1-ad6c-48fa-b358-f7a97245c9f5" />

Step 3: 

 Modeling the Central Rib (Web) 
Construct a mid-plane (or select the YZ Plane passing through the center of the model) and create a sketch on it. 
Sketch a triangular rib profile connecting the base plate and the vertical column, matching the thickness reference of 12 mm.  PNG 
Click Finish Sketch. 
Press E (Extrude), set the direction to Symmetric, and enter an overall thickness of 12 mm to create the supporting web.  PNG 

  <img width="752" height="462" alt="image" src="https://github.com/user-attachments/assets/0d0346e3-e1ec-41cd-9e8e-140cfc2b2559" />

Step 4: Modeling the Horizontal Extension Arm 

Select the front vertical face of the column and click Create Sketch.
Draw the extension arm profile with a width of 32 mm and a thickness of 10 mm, extending outward by 32 mm.  PNG 
Click Finish Sketch. 
Press E (Extrude), select the profile, and extrude it to form the connecting arm.  
PNG 


Step 5: Modeling the Top Cylindrical Boss and Through-Hole Select the top face of the horizontal extension arm and click Create Sketch. 

Draw a circle with a diameter of 
ϕ30 mm.  
PNG 
Click Finish Sketch, press E (Extrude), and extrude it upwards by 10 mm to form the cylindrical boss.  
PNG 
Select the top face of this newly created cylinder and click Create Sketch. 
Draw a concentric inner circle with a diameter of 
ϕ20 mm.  
PNG 
Click Finish Sketch, press E (Extrude), and drag the profile downward through the component to create the through-hole (Cut operation).  
PNG

Step 6: Review and Save 
Inspect the completed 3D model using the Orbit tool to ensure all dimensions, features, and the two-distance chamfer are accurately implemented.  
PNG 
Press Ctrl + S (or Cmd + S) to save your design to your Fusion 360 project folder. 


## Output:

<img width="520" height="410" alt="image" src="https://github.com/user-attachments/assets/f34886e3-9479-4d30-91e8-196d0d6373fe" />


<img width="1013" height="735" alt="Screenshot 2026-12-01 185901" src="https://github.com/user-attachments/assets/026846f8-13b4-4e3a-bc78-2ce91565d074" />


## RESULT: 
Thus, the 3D model is created from given isometric drawing.


