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
 
![image](https://github.com/cfloutier/K2UI/assets/11272483/0d4030e1-9576-4200-bb34-ef2a5df491a5)

you can find example of creating a gradient using color Lerp in this example : [TestAtmGraph.cs](https://github.com/cfloutier/test_k2ui/blob/main/src/test_k2ui.Unity/test_k2ui.Unity/Assets/Runtime/Test/Graph/TestAtmGraph.cs)

Creates a Texture2D and use it a a Visual Element's backgroundImage 
```cs
gradient = new VisualElement();
gradient.AddToClassList("gradient");
gradient.style.backgroundImage = gradient_Texture;
```

use the same texture to define colors 
```cs

    float maxAltitude = 100;
    public void UpdateAtmoTexture(Texture2D texture)
    {
        float scale = maxAltitude / texture.height; //meters per pixel

        for (int y = 0; y < texture.height; y++)
        {
            float alt = scale * y;

            float low_ratio = alt / low_density_h;  
            float high_ratio = alt / high_density_h;  

            var c = Color.Lerp(color_planet, color_background, low_ratio) ;
            var atm_alpha = 0.5f*Mathf.Clamp01(1-high_ratio);
            var atm_color = new Color(atm_alpha, atm_alpha, atm_alpha, 1);
            c += atm_color;//Color.Lerp(color_atm, c , high_ratio/2) ;

            for (int x = 0; x < texture.width; x++)
            {
                texture.SetPixel(x, y, c);
            }
        }

        texture.Apply();
    }

```