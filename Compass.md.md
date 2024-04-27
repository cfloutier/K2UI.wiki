

# K2Compass

The Compass is used to gives and set the heading direction 

![image](https://github.com/cfloutier/K2UI/assets/11272483/48d6a9a0-8a1c-4766-a36f-55f1d9aea195)

## Attributes

* **value** : float angle. the heading value in degrees [0-360]

* **angle-range** : float angle, default is 90°. the visible angle range. We see from center andle +/- angle-range
ex : with 200° : ![image](https://github.com/cfloutier/K2UI/assets/11272483/5fe9fd4d-9528-485f-babf-ec8765a31acd)
it could be useful for larger windows

* **interactive** : boolean. if true the user can drag the compass to choose the direction. 

### uss classes 

* the buttons uses the `..k2compas` class. 
The whole list of subclasses are located into [K2Compas.uss](Runtime/USS/K2Compas.uss)

[I'm a relative reference to a repository file](../blob/master/LICENSE)

* the InlineEnum used the `.inline_enum` class



