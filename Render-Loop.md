| [Basics](#basics) - [Render Logic](#render-loop-logic) |
|-|

## Basics
For most use cases the render loop does not need to be considered and is completely handled by `start_dearpygui()`. 
For more advanced use cases full access to the render loop is necessary.

To do this we have to do the following:
1. create a viewport
2. set up dpg on that viewport
3. show the viewport
4. create a while loop that if dpg is running will tell dpg to render the frame
5. clean up after dpg ensuring no memory is left on the system

```Python
import dearpygui.dearpygui as dpg

# creating viewport and setting up dpg
vp = dpg.create_viewport()
dpg.setup_dearpygui(viewport=vp)
dpg.show_viewport(vp)

# the render loop
while(dpg.is_dearpygui_running()):
    dpg.render_dearpygui_frame()

dpg.cleanup_dearpygui()
```



## Render Loop Logic
Accessing the render loop allows data to be updated per inside the render loop which will directly affect the frame rate of dpg as shown below.

We can directly end the render loop by using `stop_dearpygui()`.

We can also turn of vsync and any other viewport configurations through `configure_viewport()`.

```python
import dearpygui.dearpygui as dpg
import time

# creating viewport and setting up dpg
vp = dpg.create_viewport()
dpg.setup_dearpygui(viewport=vp)
dpg.show_viewport(vp)

dpg.show_metrics()
count = 0
with dpg.window(label='Tutorial', width=700):
    frames = dpg.add_text(str(count), label='Frame Count', show_label=True)
    total = dpg.add_text(str(dpg.get_total_time()), label='Run Time', show_label=True)
    delta = dpg.add_text(str(dpg.get_delta_time()), label='Time Since Last Frame', show_label=True)
    delay = dpg.add_slider_int(label='Additional Delay (milliseconds)', default_value=0)
    dpg.add_checkbox(label='Vsync', default_value=True, callback=lambda sender: dpg.configure_viewport(vp, vsync=dpg.get_value(sender)))
    dpg.add_button(label='Close render loop', callback=lambda: dpg.stop_dearpygui())

# the render loop
while (dpg.is_dearpygui_running()):
    count += 1
    dpg.set_value(frames, str(count))
    dpg.set_value(total, str(dpg.get_total_time()))
    dpg.set_value(delta, str(dpg.get_delta_time()))

    # Artificial delay to simulate effects on render loop
    time.sleep(dpg.get_value(delay) / 1000)

    dpg.render_dearpygui_frame()
dpg.cleanup_dearpygui()
```