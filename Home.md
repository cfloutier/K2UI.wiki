This set of controls is used by the K2D2 Kerbal Space Program 2 mod

You can use this repo as an example of use of the controls.
https://github.com/cfloutier/test_k2ui 

----------
## UI Builder

Creates a new `Visual Tree Asset` 

all controls are available in the UI Builder :

![image](https://github.com/cfloutier/K2UI/assets/11272483/fe3969e5-a7e7-49f6-be18-3b60e73935a2)

## .uss

all uss files are located in the `K2UI/Runtime/Controls/USS` folder
use The main K2UI.uss as it includes all others uss files

## Controls

* [Labels](Labels.md)

## Labels (Labels.cs)

### `Console`  : a Label used as a console. 

**class** : `.console`

The control adds a simples `Set` and `Add` functions that clear the content and add a new line.

![image](https://github.com/cfloutier/K2UI/assets/11272483/bcb6fd03-1edf-4626-aa99-f3f7b9ca3b38)

### `StatusLine` : label that can change it's color using an Enumerate

usefull control used as the K2D2 pilot current status.

**class** : `.k2-status-line` and `.k2-status-line--normal` / `.k2-status-line--warning` / `.k2-status-line--error`

a simple label with a variable used to setup a status color

![image](https://github.com/cfloutier/K2UI/assets/11272483/eaa4787a-0339-40cf-a7e6-5fe5bbe574b4)
![image](https://github.com/cfloutier/K2UI/assets/11272483/6f1e5c69-34d9-4cb5-9d23-b4455b7176c7)

update the line with 
```cs
void Set(string text, Level level)
```



