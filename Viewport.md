| [Basics](#basics) - [Manual Viewport](#manual-viewport) |
|-|

## Basics
The viewport is the window created by the operating system that dpg will render onto. Default viewport creation is handled by `start_dearpygui()`.
However it may be desired to control aspects of the viewport such as title, width, height, icons, ect.

To do this the viewport must be manually setup before applying settings.

```Python
import dearpygui.dearpygui as dpg

dpg.setup_viewport()
dpg.set_viewport_title(title='Custom Title')
dpg.set_viewport_width(500)
dpg.set_viewport_height(200)

with dpg.window(label="Example Window", width=300):
    dpg.add_text("Hello, world")
    dpg.add_input_text(label='Viewport Title', callback=lambda sender: dpg.set_viewport_title(title=dpg.get_value(sender)))


dpg.start_dearpygui()
```

## Manual Viewport
A more general approach to viewport creation and modification can be seen below.

To do this the viewport must be manually setup before applying settings.

```Python
import dearpygui.dearpygui as dpg

# creating viewport and setting up viewport
vp = dpg.create_viewport(title='Custom Title', width=600, height=200)
dpg.setup_dearpygui(viewport=vp)
dpg.show_viewport(vp)

with dpg.window(label="Example Window", width=500, height=150):
    dpg.add_text("Hello, world")
    dpg.add_input_text(label='Viewport Title', callback=lambda sender: dpg.configure_viewport(vp, title=dpg.get_value(sender)))

dpg.start_dearpygui()
```
