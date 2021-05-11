## 0.6.x
Go [here](https://github.com/hoffstadt/DearPyGui_06/wiki/Using-Widgets).

## 0.7.x

Every input widget has a value which can be set using the **default_value** keyword when being created or at runtime by the command `set_value`.

To access the value of a widget we can use the command `get_value`.

```python
import dearpygui.core as dpg
import dearpygui.contexts as cxt
import dearpygui.simple as smpl

with cxt.window("Tutorial"):

    dpg.add_checkbox("Radio Button", default_value=False)
    print("First value of the Radio Button is: ", dpg.get_value("Radio Button"))

    dpg.set_value("Radio Button", True)
    print("Value after setting the Radio Button is: ", dpg.get_value("Radio Button"))

smpl.start_dearpygui()
```
Result:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/using_widgets_1.PNG)