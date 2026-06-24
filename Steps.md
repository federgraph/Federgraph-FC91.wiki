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

Also added is code for TFederMaterial, a class that has a MaterialSource property.
We need this to color the mesh in an appropriate way to show stripes of color.
The Federgraph mesh, which we have in mind, uses horizontal stripes to show lines of same height.

## FC91X

In this step we will replace the cube with the Federgraph mesh.

![screenshot of FC91X](images/FC91X.png)

The mesh data will be loaded from the .obj file, which is now included in the repo.

Note that the TViewport3D component can accept keyboard shortcuts.
By pressing space bar the edges of the triangles can shown, toggled on or off.

Also note that you can zoom in and out with control mouse wheel.
You can pan the mesh object around with control mouse move,
and can rotate the mesh with mouse move, around x and y axis.
Right mouse move will rotate around the global z axis.

When the Federgraph project will perhaps be rebuild on another platform, another programming language,
we will probably start with an existing viewer app with a decent orbit control component,
and then use custom code to recreate the Federgraph app.

## FC91W

In this step I added a menu item and code that will allow for opening an .obj file, in particular the mesh file that was exported by a later version of the Federgraph FC91 app.

![screenshot of FC91W](images/FC91W.png)

When the app launches, a (scaled) cube will be shown, the cube from step FC91Y.
Only after successfully loading a mesh file, via the menu item, will the TCube be replaced by the Federgraph mesh.

This app serves as a preview app for Federgraph meshes.
The Federgraph mesh can vary in shape and detail, so there will be a use case for previewing them in an app.
FC91W should be saved, copied and renamed, for future use.

## FC91U

In this step I have removed the menu item for loading the data of an existing, previously exported mesh.

![screenshot of FC91U](images/FC91U.png)

Instead, I added a minimal version of FederEquation, an implementation of the Federgraph formula, as well as classes for MeshBuilder and MeshParams.

The mesh is now created in code, no need to load exported data from a file.

Note that the mesh is not closed. It only consists of the 3D surface that corresponds to the Federgraph formula, z = f(x, y).

In later steps I will add the code that is necessary to add a bottom and close the open sides.

![screenshot of FC91U2](images/FC91U2.png)

Also note that the hands are not flipped. Hands are not flipped by default. Flipping the hands, as shown in previous steps, is an odd extra, which will be added in the next step.

## FC91S

In this step I added code to the MeshBuilder, so that flipped hands are possible.

![screenshot of FC91S](images/FC91S.png)

It is good to be able to see the diff, because it may be that you are not interested in flipped hands.
The flipped hands feature is only needed for the special set of params that has been identified as the Federgraph figure.
It can be turned off, if not needed.

## RC91R

In this step I added code for SolidPart.

![screenshot of FC91R](images/FC91R.png)

SolidPart inherits form TDummy and is a group that contains meshes for the surfaced, the bottom and the sides.

![screenshot of FC91R2](images/FC91R2.png)

Also in this step I have done some refactoring, I have moved code away from the main form and into classes. Now the app begins to compare better to the later stages of the fully developed app.
Unit RiggVar.App.Main.pas and RiggVar.App.Main0.pas are important pascal units of the app. It has been decided to structure the app in this way.
Folder FB contains units that contain base classes, at least that was the intention.

The full app is much more complicated, and this step was derived by removing features one by one.
The fully developed app is FC91A. In a copy of the project, in folder FC91B, I stated to remove the first batch of features. And so on.

To be able to compare steps is important.
I have used Araxis Merge to compare directories and I can easily see what changed.
This is how I have worked so far.

A lot has been removed in order to arrive at FC91R.
The structure of the app and the naming of the files may not make sense immediately, but I hope it will when I have added more steps.

FC91R can be considered the minimal version of the app.

You see, I started the build-up with FC91Z, and have now published FC91R.

FC91R is the last step in the series of steps before it becomes complicated.
I will now add a branch FC91A, and continue there, with FC91Q.
