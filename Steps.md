## FC91Z

FC91Z is the first real commit in the repo.

It has a main form with a TMemo control which is configured at run time, in FormCreate.

![screenshot of FC91Z](images/FC91Z.png)

Further, there is code for a TMeshReaderOBJ class, the purpose of which is to load and parse an .obj file with mesh data for the Federgraph figure.

Test data is included.

And finally, there is a private TestBtnClick method which will be called from FormCreate.
The TestBtnClick method will use the MeshReader and print some log info to the Memo.

In a following step we will use the MeshReader to load exported data and display it on the screen. Only then will we start to build the mesh data in code and export it as an .obj file for further processing. FC91Z is a good starting point.

## FC91Y

In this step we will use a TViewport3D to display a cube.

![screenshot of FC91Y](images/FC91Y.png)

In a following step we will display the Federgraph mesh instead of a cube, but it helps to start with a cube, a place-holder.

Also added is code for TFederMaterial, a class that has a MaterialSource property. We need this to color the mesh in an appropriate way to show stripes of color. The Federgraph mesh, which we have in mind, uses horizontal stripes to show lines of same height.

## FC91X

In this step we will replace the cube with the Federgraph mesh.

![screenshot of FC91X](images/FC91X.png)

The mesh data will be loaded from the .obj file, which is now included in the repo.

Note that the TViewport3D component can accept keyboard shortcuts.
When you press space bar, the edges of the triangles will be shown, toggled on or off.

Also note that you can zoom in and out with control mouse wheel.
You can pan the mesh object around with control mouse move.
You can rotate the mesh with mouse move, around x and y axis.
Right mouse move will rotate around the global z axis.

When the Federgraph project will perhaps be rebuild on another platform, I mean another programming language, we will probably start with an existing viewer app, with a decent orbit control component, and then use custom code to create the federgraph app.

## FC91W

In this step I added a menu item and code that will allow for opening an .obj file, in particular the mesh file that was exported by a later version of the Federgraph FC91 app.

![screenshot of FC91W](images/FC91W.png)

When the app launches, a cube will be shown, the cube from step FC91Y. Only after successfully loading a mesh file, via the menu item, will the cube be replaced by the Federgraph mesh.

This app is a preview app for Federgraph meshes. The Federgraph mesh can vary in shape and detail, so there will be a use case for previewing them in an app. FC91W should be saved for future use.

## FC91U

In this step I have removed the menu item for loading the data of an existing, exported mesh.

![screenshot of FC91U](images/FC91U.png)

Instead, I added a minimal version of the FederEquation, as well as a MeshBuilder class and MeshParams class.

The mesh is now created in code, no need to load exported data from a file.

Note that the mesh is not closed. It only consists of the 3D surface that corresponds to the Federgraph formula, z = f(x, y).

In later steps I will add the code that is necessary to add a bottom and close the open sides.

Also note that the hands are not flipped. Hands are not flipped by default. Flipping the hands, as shown in previous steps, is an odd extra, which will be added later.

## FC91S

In this step I added code to the MeshBuilder, so that flipped hands are possible.

![screenshot of FC91S](images/FC91S.png)

It is good to be able to see the diff, because it may be that you are not interested in flipped hands. The flipped hands feature is only needed for the special set of params that has been identified as the Federgraph figure. But it can be turned off, if not needed.





