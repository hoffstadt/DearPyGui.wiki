| [Basics](#basics) - [0.6.x](https://github.com/hoffstadt/DearPyGui_06/wiki/Creating-Widgets) |
|-|

## Basics
DPG items can be broken down into :

* regular items (i.e. inputs, buttons)
* container items (i.e. window, popup, tooltip, child)
* layout items (i.e. group, next_column)
* Items are added with their respective add_*** commands or context managers.

***

New widget are created by calling the various add_xxxx commands or using context managers for container widgets. These commands all return a unique identifier than can be used to refer to the widget at a later time. Below is a simple example for creating a window with a few simple widgets:

```python
import dearpygui.dearpygui as dpg

with dpg.window(label="Tutorial"):

    dpg.add_button(label="Apply")
    dpg.add_same_line(spacing=10)
    dpg.add_button(label="Apply")
    dpg.add_same_line(spacing=10)
    dpg.add_button(label="Apply")
    dpg.add_spacing(count=5)

    # printing the widgets unique id
    id=dpg.add_button(label="Press me")
    print(id)

dpg.start_dearpygui() 
```

Result:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/creating_widgets_1.PNG)
