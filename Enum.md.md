## InlineEnum.cs

This class defines a simple set of choices presented on a single line.

![image](https://github.com/cfloutier/K2UI/assets/11272483/ee7e58ee-a98d-41ba-91e6-ebfaae47d6ea)

### Attributes

![image](https://github.com/cfloutier/K2UI/assets/11272483/fe7903b1-77aa-4543-b559-608689a1c597)

* The labels can be setup using the `Labels` attribute. Values should be separated using ';' chars.

the labels can alos be st in code using the `labels` property

### Binding

The control can be bound with a `KTools.EnumSetting<TEnum>`. see [Settings](Settings.md)

ex : 
```
panel.Q<InlineEnum>("enum").Bind(settings.enum_item, "Label 1;Label 2");
```

if labels are not the the UI will use the Enum values names

### uss classes 

* the buttons uses the `.toggle_button` class
* the InlineEnum used the `.inline_enum` class


