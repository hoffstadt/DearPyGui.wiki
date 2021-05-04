## 0.6.x 
Go [here](https://github.com/hoffstadt/DearPyGui_06/wiki/Widget-ID-System).

## 0.7.x
In _Dear PyGui_, all items must have an associated unique ID. This is stricter than _Dear ImGui_ in which some widgets do not need an ID at all. The reasons for this:

* To satisfy _Dear ImGui_'s requirements.
* To allow for modifications of the item at runtime.

When a widget is created, an ID is generated for you automatically. It is your responsibility to store this ID if you intend on interacting with the widget at a later time. If the widget needs a label, it will use the ID as the label if a label is not provided.

```python
unique_id = add_button(label="Press me")
```

## Example 1

```python
from dearpygui.core import *
from dearpygui.simple import * # note: this module name will change

unique_id = ''

def callback():
    print(get_value(unique_id))

with window(label="Example"):

    add_button(label="Press me", callback=callback)
    unique_id = add_input_int(label="Input")

vp = create_viewport()
setup_dearpygui(viewport=vp)
show_viewport(vp)
while(is_dearpygui_running()):
    render_dearpygui_frame()   
cleanup_dearpygui()
```

## Custom IDs
If for whatever reason, you would like to provide your own custom ID, you can do so with the "id" keyword, however it is your responsibility to ensure your IDs are unique. For example:

```python
unique_id = add_button(id="U571", label="Press me") # note, unique_id="U571"
```