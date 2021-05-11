## 0.6.x
Go [here](https://github.com/hoffstadt/DearPyGui_06/wiki/Creating-Widgets).

## 0.7.x

DPG items can be broken down into :

* regular items (i.e. inputs, buttons)
* container items (i.e. window, popup, tooltip, child)
* layout items (i.e. group, next_column)
* Items are added with their respective add_*** commands or context managers.

***

New widget are created by calling the various add_xxxx commands or using context managers for container widgets. These commands all return a unique identifier than can be used to refer to the widget at a later time. Below is a simple example for creating a window with a few simple widgets:

```python
import dearpygui.core as dpg
import dearpygui.contexts as cxt
import dearpygui.simple as smpl

with cxt.window(label="Tutorial"):

    dpg.add_button(label="Apply")
    dpg.add_same_line(spacing=10)
    dpg.add_button(label="Apply")
    dpg.add_same_line(spacing=10)
    dpg.add_button(label="Apply")
    dpg.add_spacing(count=5)

    # printing the widgets unique id
    id=dpg.add_button(label="Press me")
    print(id)

smpl.start_dearpygui() 
```

Result:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/creating_widgets_1.PNG)

***

Container items are used to hold other items and are implemented using the corresponding container's context manager.

When container items are "added", they are pushed onto the container stack. Any item added after will belong to the container on the top of the stack.

```python
import dearpygui.core as dpg
import dearpygui.contexts as cxt
import dearpygui.simple as smpl

with cxt.window(label="Tutorial"):
    dpg.add_text("This is some text on window 2")

smpl.start_dearpygui() 
```

Result:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/creating_widgets_2.PNG)
