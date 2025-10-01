The software that you should install:
1. Matlab - to run MotorXP Geometry Editor
2. Solidworks - to export the motor dxf file to FEMM
3. FEMM - to run the electromagnetic FE analysis

The files provided should be placed in your PC (anywhere of your preference). The files and folders are:
1. The proposal "Proposal SPMSM Inset PM - Masters" - Read to understand the context of the project (Link to the doc: https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fazrihizami%2FBach.-Thesis---Nasya%2Frefs%2Fheads%2Fmain%2FProposal%2520SPMSM%2520Inset%2520PM%2520-%2520Masters.docx&wdOrigin=BROWSELINK)
2. Folder "MotorXP_PM_v1.2_MATLAB" - The tools to create motor geometry (The link to the folder: https://1drv.ms/f/c/2d43719106f0b86a/ErqZQSjFQPlLhjSZ7OcvenMBTMwWadijPlxh3RGvWH6Lbg?e=1m1i5j)


Steps: (Watch video recordings: https://screenrec.com/share/xm58W4oDvE)

A. CREATING THE MOTOR GEOMETRY
1. Open Matlab.
2. Go to the folder "MotorXP_PM_v1.2_MATLAB"
3. Type motorxp in the command window
4. In MOtorXP-PM windows, create new project or open file
5. Click geometry button
6. Modify the parameters you want to study. There are stator and rotor geometry.
7. To modify stator geometry, click "Edit stator on the left panel". Modify, then click "Exit stator editor"
8. To modify rotor geometry, click "Edit rotor on the left panel". Modify, then click "Exit rotor editor"
9. In Geometry Editor, clcik the button "Export to DXF". Save your DXF file.


B. GENERATING THE FEMM MOTOR GEOMETRY FROM DXF.
Note: The dxf from MotorXP cannot be rendered properly directly by FEMM, therefore an intermideate step involving Solidworks to create an updated dxf file is necessary
1. Open Solidworks
2. File > Open > Choose your dxf file
3. Select "Import to a new part as: 2D sketch" > Next. 
4. Select mm as units and Import all layers. Then click "Next" and "Finish"
5. Select all the points in the geometry. Click File > Save as > save as type: dxf. Name your new dxf file.
6. You can check the new dxf file by opening it directly
7. Now, open FEMM
8. Clcik the button "New". Select "Magnetics Problem" from the drop down menu
9. Clcik Problem from the top, Select "Planar" in Problem Type and "mm" in Length units. Then OK
10.Click File > Import DXF. Select the dxf you created from Solidworks, then OK
11. Select non-continuous points and delete them. Select by right click of the mouse.
12. Click Zoom natural button from the left pane. Save the FEMM file.
13. To check if the geometry is well created, clcik "Mesh" button from the top
14. A pop windows should tell you that the mesh is created and no error mesage appears.  


Additional Note: 
1. Basic tutorial on how to use FEMM can be found here: https://www.femm.info/wiki/MagneticsTutorial
