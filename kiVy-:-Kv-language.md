# Kv language


## Rule context

Root rule, root attribute of the App instance:

`Widget:`

A class rule, defines how any instance of that class will be graphically represented:

`<MyWidget>:`

Rules use indentation for delimitation, as python. **4 spaces**

3 keywords specific to Kv language:

* *app* always refers to the instance of your application.
* *root* refers to the base widget/template in the current rule
* *self* always refer to the current widget

:cat:


## Special syntaxes

There are two special syntaxes to define values for the whole Kv context:

**To** access python modules and classes from kv,

```
#:import name x.y.z
#:import isdir os.path.isdir
#:import np numpy
```
is equivalent to:
```python
from x.y import z as name
from os.path import isdir
import numpy as np
```
in python.

**To** set a global value, `#:set name value` is equivalent to: `name = value` in python.


## Instantiate children

To declare the widget has a child widget, instance of some class, just declare this child inside the rule:
```
MyRootWidget:
    BoxLayout:
        Button:
        Button:
```

The example above defines that our root widget, an **instance of MyRootWidget**, which has a child that is an instance of the BoxLayout. That BoxLayout further has two children, instances of the Button class.

A python equivalent of this code could be:
```python
root = MyRootWidget()
box = BoxLayout()
box.add_widget(Button())
box.add_widget(Button())
root.add_widget(box)
```


In kv, you can set properties of the child widget directly in the rule:
```
GridLayout:
    cols: 3
```
The value is evaluated as a python expression, and all the properties used in the expression will be observed, that means that if you had something like this in python (this assume self is a widget with a data ListProperty):
```python
grid = GridLayout(cols=len(self.data))
self.bind(data=grid.setter('cols'))
```
To have your display updated when your data change, you can now have just:
```
GridLayout:
    cols: len(root.data)
```
