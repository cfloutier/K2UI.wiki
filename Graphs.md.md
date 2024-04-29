![image](https://github.com/cfloutier/K2UI/assets/11272483/3dca3722-767a-4d53-b4c7-992929030bbe)

# K2GraphLine

This Visual Element should be placed in a parent Visual Element container. It will fit the whole place.

## Atributes

![image](https://github.com/cfloutier/K2UI/assets/11272483/08547c7c-f0b8-49c7-9196-b605ca057e1c)

* **Min X, Max X, Min Y, Max Y** : the 2D Window of visibles values.

* **Line Color** and **Line Widh** : the line rendering

* **Test Seed** is used only in UI Builder, it will set up the lines values with a simple Perlin Noise (in the ranges x : [0-100] y [0-1])

## setPoints 

use the setPoints function to defines X,Y coordinates of the line.

----------

see the [TestGraph.cs](https://github.com/cfloutier/test_k2ui/blob/main/src/test_k2ui.Unity/test_k2ui.Unity/Assets/Runtime/Test/Graph/TestGraph.cs) class in the test_k2ui project 

# Gradients. 
 
you can find example of creating a gradient using color Lerp in this example : [TestAtmGraph.cs](https://github.com/cfloutier/test_k2ui/blob/main/src/test_k2ui.Unity/test_k2ui.Unity/Assets/Runtime/Test/Graph/TestAtmGraph.cs)