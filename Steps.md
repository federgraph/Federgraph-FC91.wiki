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

![screenshot of FC91Z](images/FC91Y.png)

In a following step we will display the Federgraph mesh instead of a cube, but it helps to start with a cube, a place-holder.

Also added is code for TFederMaterial, a class that has a MaterialSource property. We need this color the mesh, in an appropriate way to show stripes of color. The Federgraph mesh, which we have in mind, uses horizontal stripes to show lines of same height.

## FC91X


 


