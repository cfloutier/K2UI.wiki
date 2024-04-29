I use 2 kind of toggle in K2D2 

![image](https://github.com/cfloutier/K2UI/assets/11272483/c5599501-8294-4d23-8acd-744ee8828e3c)

## K2Togggle

![image](https://github.com/cfloutier/K2UI/assets/11272483/0c386112-aef0-4220-8c6c-b1e1be067181)

An animated Slide Toggle, i've made sollowing this tuto : https://docs.unity3d.com/Manual/UIE-slide-toggle.html

it can be used like any standard Toggle.

### Binding
it can be boudn with a `Setting<bool>`

see [Settings](Settings.md)

ex : 
```cs
 panel.Q<K2Toggle>("bool_settings").Bind(settings.bool_item);
```

## ToggleButton

Toggle buton are square button that can be lit on/off

![image](https://github.com/cfloutier/K2UI/assets/11272483/91f80f7e-8555-4a1b-87bc-13a895946884)

the default "on" color is green but you can change it to yellow using the uss class : `.yellow`

### icon mode

icon mode can be used by 
* adding the icon as a child VisualElement named `#icon` ![image](https://github.com/cfloutier/K2UI/assets/11272483/59de2e70-f37f-4dcf-90fa-7211e00df564)
* adds an icon style class `.icon` to the ToggleButton
* adds either the style, depending on the button size
  * `.big` ![image](https://github.com/cfloutier/K2UI/assets/11272483/f072a8ae-5995-46b3-b3c6-3b01b0116d81)
  * `.mini-toggle` ![image](https://github.com/cfloutier/K2UI/assets/11272483/c8dbd84b-7720-4fa8-87c9-629208f75500)





 
