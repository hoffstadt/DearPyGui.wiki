## 0.6.x 
Go [here](https://github.com/hoffstadt/DearPyGui_06/wiki/Widget-ID-System).

## 0.7.x
In _Dear PyGui_, all items must have an associated unique ID. This is stricter than _Dear ImGui_ in which some widgets do not need an ID at all. The reasons for this:

* To satisfy _Dear ImGui_'s requirements.
* To allow for modifications of the item at runtime.

When a widget is created, an ID is generated for you automatically. It is your responsibility to store this ID if you intend on interacting with the widget at a later time.

```python
unique_id = add_button(label="Press me")
```

## Example

```python
import dearpygui.core as dpg
import dearpygui.simple as smpl
import dearpygui.contexts as cxt

unique_id = 0

def callback():
    print(dpg.get_value(unique_id))

with cxt.window(label="Example"):

    dpg.add_button(label="Press me", callback=callback)
    unique_id = dpg.add_input_int(label="Input")

smpl.start_dearpygui()
```

## Generated IDs
The previous example could also be handled by generating the id beforehand like this:

```python
import dearpygui.core as dpg
import dearpygui.simple as smpl
import dearpygui.contexts as cxt

unique_id = dpg.generate_uuid()

def callback():
    print(dpg.get_value(unique_id))

with cxt.window(label="Example"):

    dpg.add_button(label="Press me", callback=callback)
    dpg.add_input_int(label="Input", id=unique_id)

smpl.start_dearpygui()
```

## Recent IDs
The most recent ID is stored for the last item, container, and root:

```python
import dearpygui.core as dpg
import dearpygui.simple as smpl
import dearpygui.contexts as cxt

with cxt.window(label="Example"):

    with cxt.group():
        dpg.add_button(label="Press me")
        print(dpg.last_item())
        print(dpg.last_container())
        print(dpg.last_root())
        
smpl.start_dearpygui()
```