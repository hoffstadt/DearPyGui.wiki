## 0.6.x
Go [here](https://github.com/hoffstadt/DearPyGui_06/wiki/Primary-Window).

## 0.7.x
The primary window fills the viewport and resizes with it. It will also always remain in the background of other windows. A window can be set as the primary window by using the `set_primary_window` command using the required True/False allows the window to be set or unset.

```python
import dearpygui.core as dpg
import dearpygui.simple as smpl
import dearpygui.contexts as cxt


with cxt.window(label="Tutorial") as main_window:
    radio = dpg.add_checkbox(label="Checkbox", default_value=False)
    print("First value of the Radio Button is: ", dpg.get_value(radio))
    dpg.set_value(radio, True)
    print("Value after setting the Radio Button is: ", dpg.get_value(radio))

dpg.set_primary_window(main_window, True)
smpl.start_dearpygui()
```