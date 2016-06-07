
## [[Blender]]

## Importing

Models can be imported by dragging them into the Unity Assets pane/folder.   When a model is imported it becomes a prefab.  From my experience the best way to work with one is to create an empty _GameObject_ and then drag the model onto it as a child.  By working with the parent object you can adjust its transform directly.  


It is important to note the Unity X/Y/Z axes and the model's may not be the same.  For example obj models created in Blender will have an X axis that maps to Unity's Z axis.  

For my usage I rotate the model by 90 around Blender X and 270 around Blender Z before exporting the models. This loads in the correct orientation for a camera facing toward the negative X direction in Unity.
