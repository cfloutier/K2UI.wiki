# K2ProgressBar

![image](https://github.com/cfloutier/K2UI/assets/11272483/a54dc4f0-8c97-4f0a-994b-8a354b87898b)

## Attributes

* **label** : the center label
* **value** : value between min and max
* **centered** : if centered the green rectangle is drawned from the center of the control. useful for ranges like [-10 10].
![image](https://github.com/cfloutier/K2UI/assets/11272483/43d2e453-f662-465c-882a-f2b16a5fa1ff)
* **min** and **max** : the range
* **set-label-to-value** : print the value to the center label : print the value to the label
* **postfix** : postfix text. ex : "%" or "km"

## uss

`.k2-progress-bar` is the main class. 

divided with the `#frame`, `#progress` and `#label` named elements

the 4 classes are located in the [K2UI.uss](../blob/master/Runtime/USS/K2UI.uss#L221)

The width is adapted to parent Element and the Height can be set up freely. The text will remain centered and the height of the inner bar is adapted.

## What is inside the K2ProgressBar..

I've wrote a brand new progress bar because the standard one was far too complex and difficult to setup it's behavior and look. 

It's my first compenent coded from scratch. A simple but good exercice.