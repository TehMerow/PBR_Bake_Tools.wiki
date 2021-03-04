## It is possible to bake with multiple materials on a single object. It is only slightly faster from the default way blender does it with this add-on

1. On the first material of you object, create PBR Bake node and the textures you need with either "Generate PBR Textures Full" or "Generate PBR Textures ORM"

2. Make sure you connect all of the outputs that are connected to your Principled Shader to the PBR Bake Node

3. Copy the generated textures from step 1 to the second material, add another PBR Bake node to this material and connect outputs to PBR Bake node input, continue for each material

4. Connect the PBR Bake output for Base Color to the Material Output node on Each Material and make sure you have the Base Color Output texture selected.

5. Setup the baking scene in the PBR Bake Tools panel

6. Go to the Bake Panel in the Render Properties, change the bake mode to "Emit" and then press the Bake Button

7. Continue this for every material on the object

This process is fairly similar to the vanilla texture baking process in Blender when dealing with multiple materials. The addon speeds up the process a small amount but not by much

This is why it is recommend to use multiple textures to have multiple 'materials' in one object with vertex masking which is covered in the [Masking With Vertex Colors Tutorial](https://github.com/TehMerow/PBR_Bake_Tools/wiki/Masking-With-Vertex-colors)

Or [Baking from Selected Object to Active Object](https://github.com/TehMerow/PBR_Bake_Tools/wiki/Baking-from-one-Object-to-another-with-%22Selective-to-Active%22) Which is slightly easier than baking multiple materials on a single object

This process also allows you to bake from a higher poly object to a lower poly object and bake the normals from high poly to low poly