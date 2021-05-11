## 0.6.x
Go [here](https://github.com/hoffstadt/DearPyGui_06/wiki/Tooltips).

## 0.7.x

## Basics
Tooltips are windows that appear when a widget is hovered. In _Dear PyGui_ tooltips are containers that can contain any other widget. Tooltips are 1 of 2 widgets in which the first argument is not the name of the tooltip, but widget that the tooltip is associated with.

## Usage
```python
import dearpygui.core as dpg
import dearpygui.contexts as cxt
import dearpygui.simple as smpl

with cxt.window(label="Tutorial"):
    
    tooltip_parent = dpg.add_text("Hover me")
    
    with cxt.tooltip(parent=tooltip_parent):
        dpg.add_text("A tooltip")

smpl.start_dearpygui()
```

Results:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/tooltips.PNG)