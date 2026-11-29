# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.

## AIM
 To sketch the given drawing with dimensions using fusion 360 tool.
 
## REQUIREMENTS
 1. Autodesk fusion 360
 2. Windows 10
 3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
 
 ## PROCEDURE
Step 1: Document Setup & Initial Center Reference
1. Open Autodesk Fusion 360 and create a New Design.
2. Ensure active units are set to mm (Millimeters).
3. Select Create Sketch from the toolbar and choose the XY Plane (Top Plane).
4. Draw centerlines through the origin (0, 0):
○ Draw a vertical centerline passing through the origin.
○ Draw a horizontal centerline passing through the origin

<img width="720" height="790" alt="Screenshot 2026-10-09 215923" src="https://github.com/user-attachments/assets/02e59f01-9637-496e-9560-b8377a678c44" />


Step 2: Create Central Concentric Features
1. Central Hole:
○ sSelect the Circle tool (𝐶).
○ Draw a circle centered at origin (0, 0) with radius 𝑅 = 15𝑚𝑚 (Diameter
= 30𝑚𝑚).
2. Inner Ring Boundary:
○ Draw a concentric circle at (0, 0) with radius 𝑅 = 16𝑚𝑚 (Diameter = 32𝑚𝑚).
3. Mid Ring Boundary:
○ Draw a concentric circle at (0, 0) with radius 𝑅 = 21𝑚𝑚 (Diameter = 42𝑚𝑚).
4. Intermediate Outer Ring Boundary:
○ Draw a concentric circle at (0, 0) with radius 𝑅 = 32𝑚𝑚 (Diameter = 64𝑚𝑚).
5. Outer Main Hub Boundary:
○ Draw a concentric circle at (0, 0) with radius 𝑅 = 40𝑚𝑚 (Diameter = 80𝑚𝑚).
<img width="907" height="647" alt="Screenshot 2026-10-09 220532" src="https://github.com/user-attachments/assets/9727d39a-2522-48b5-b029-b3209b7c8ba2" />

Step 3: Create Central Slot Pattern & Vertical Web Gap
1. Vertical Slot Gap:
○ Offset the vertical centerline by 3𝑚𝑚 on both left and right sides to create a
central vertical channel of width 6𝑚𝑚.
2. Spoke Slots:
○ Create radial lines at intervals (typically 60 or symmetry across the web
◦
45
◦
ring between 𝑅16, 𝑅21, and 𝑅32).
○ Use the Trim tool (𝑇) to clean up unnecessary arc segments to leave six
distinct open circular slot profiles as shown in the central wheel.

<img width="1142" height="647" alt="Screenshot 2026-10-09 221032" src="https://github.com/user-attachments/assets/f9c12242-ab63-4f9e-8705-cfbdf998b706" />

Step 4: Locate Outer Boss Centers & Draw Circles
1. Top Right & Bottom Right Bosses:
○ Locate center point at 𝑋 = 50𝑚𝑚, 𝑌 = 60𝑚𝑚.
○ Draw inner hole: Radius 𝑅 = 15𝑚𝑚 (Diameter = 30𝑚𝑚).
○ Draw outer boss boundary: Radius 𝑅 = 21𝑚𝑚 (Diameter = 42𝑚𝑚).
○ Mirror or draw same concentric circles at 𝑋 = 50𝑚𝑚, 𝑌 =− 60𝑚𝑚.
2. Top Left & Bottom Left Bosses:
○ Locate center point at 𝑋 =− 50𝑚𝑚, 𝑌 = 60𝑚𝑚.
○ Draw inner hole: Radius 𝑅 = 15𝑚𝑚 and outer boss 𝑅 = 21𝑚𝑚.
○ Locate center point at 𝑋 =− 50𝑚𝑚, 𝑌 =− 60𝑚𝑚 and draw the same pair of
concentric circles.
3. Mid-Left & Mid-Right Outer Bosses:
○ Locate center point at 𝑋 =− 70𝑚𝑚 (50𝑚𝑚 + 20𝑚𝑚), 𝑌 = 0𝑚𝑚 on the
horizontal axis.
○ Draw inner hole: Radius 𝑅 = 15𝑚𝑚 and outer boundary radius 𝑅 = 20𝑚𝑚.
○ Locate center point at 𝑋 = 70𝑚𝑚, 𝑌 = 0𝑚𝑚 on the horizontal axis.
○ Draw inner hole: Radius 𝑅 = 15𝑚𝑚 and outer boundary radius 𝑅 = 20𝑚.

<img width="572" height="625" alt="Screenshot 2026-10-09 221809" src="https://github.com/user-attachments/assets/dcd0cac5-6bf3-4af6-bcce-bde368147cb5" />

Step 5: Add Connecting Fillets & Tangent Arcs
1. Top and Bottom Outer Arc Tangents:
○ Add a fillet / tangent arc with radius 𝑅 = 16𝑚𝑚 connecting the top central hub
(𝑅40) and top outer bosses (𝑅21).
○ Add a fillet / tangent arc with radius 𝑅 = 20𝑚𝑚 at the bottom outer
connection points as indicated.
2. Side Outer Tangent Lines & Arcs:
○ Draw straight tangent lines connecting the outer arcs of top-left (𝑅21) to
mid-left (𝑅20) bosses.
○ Draw straight tangent lines connecting bottom-left (𝑅21) to mid-left (𝑅20)
bosses.
○ Repeat symmetrically for the right-hand side bosses


<img width="248" height="372" alt="Screenshot 2026-10-05 223812" src="https://github.com/user-attachments/assets/d4752b6b-5b53-40d8-bfb6-6bf0d2b65c33" />

<img width="498" height="581" alt="Screenshot 2026-10-09 222046" src="https://github.com/user-attachments/assets/6a3e0a52-2d4e-415e-b5c0-251761a82b15" />

Step 6: Final Trim, Constraint Verification & Finish Sketch
1. Select the Trim tool (𝑇) to remove all overlapping arc construction segments and
internal unwanted geometries.
2. Apply Tangent and Coincident constraints to ensure smooth continuity across all arc
connections.
3. Verify all dimensions match the diagram (60𝑚𝑚 Y-offsets, 50𝑚𝑚 X-offsets, 20𝑚𝑚
outer extensions, 6𝑚𝑚central gap width).
5. Click Finish Sketch.
   
<img width="931" height="637" alt="Screenshot 2026-10-09 222523" src="https://github.com/user-attachments/assets/f13160e0-8d77-4c8e-9427-528e32cc61b0" />

<img width="662" height="272" alt="WhatsApp Image 2026-10-07 at 10 25 49 PM" src="https://github.com/user-attachments/assets/dd9e539a-d640-48c1-be1a-645d9ec72fb8" />





 ## OUTPUT
 ![Uploading Screenshot 2026-10-08 223354.png…]()

 
 ## RESULT
 Thus the given sketch is drawn and drafted using fusion 360 tool.
