| [Basics](#basics) - [0.6.x](https://github.com/hoffstadt/DearPyGui_06/wiki/Creating-Widgets) |
|-|

## Basics
DPG items can be broken down into a couple of categories:
* **container** items (i.e. `window`, `popup`, `child`, `tooltip`)
* **widget**, or "regular" items (i.e. most non-container items)

New items can be created by calling various `add_*` or `draw_*` functions. These commands return a unique identifier that can be used to refer to an item later.


## Containers
**Container** items act as -- well, *containers*. They are used to parent and store other widgets (including other containers). Not only can most be created by calling their corresponding `add_` function, but they can also be created by calling appropriately-named context manager functions. Using the context-manager-decorated functions is the most convenient (and recommended) way to create new containers.

Below is an example for creating a **window** container that parents a few other widgets:

```python

import dearpygui.dearpygui as dpg


with dpg.window(label="Tutorial") as window:
    # When creating items within the scope of the context
    # manager, they are automatically "parented" by the
    # container created in the initial call. So, "window"
    # will be the parent for all of these items.

    button1 = dpg.add_button(label="Press Me!")

    slider_int = dpg.add_slider_int(label="Slide to the left!",width=100)
    dpg.add_same_line(spacing=10)
    slider_float = dpg.add_slider_float(label="Slide to the right!",width=100)

    # An item's unique identifier (id) is returned when
    # creating items.
    print(f"Printing item id's: {window}, {button1}, {slider_int}, {slider_float}")

# If you want to add an item to an existing container, you
# can specify which by passing the container's id as the
# "parent" parameter.
button2=dpg.add_button(label="Don't forget me!", parent=window)

dpg.start_dearpygui()
```

Result (needs update):

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/creating_widgets_1.PNG)
