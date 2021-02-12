Every input widget has a value which can be set using the **default_value** keyword when being created or at runtime by the command `set_value`.

To access the value of a widget we can use the command `get_value`.

```python
from dearpygui.core import *
from dearpygui.simple import *

with window("Tutorial"):
    add_checkbox("Radio Button", default_value=False)
    print("First value of the Radio Button is: ", get_value("Radio Button"))
    set_value("Radio Button", True)
    print("Value after setting the Radio Button is: ", get_value("Radio Button"))

start_dearpygui()
```
Result:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/using_widgets_1.PNG)