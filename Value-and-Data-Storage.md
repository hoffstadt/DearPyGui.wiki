## Value Storage

When a new widget is added, a value is added to the value storage system. The identifier to this value is the name of the widget by default. You can override the identifier by using the **source** keyword when adding a widget. One of the benefits of doing this is to have multiple widgets control the same value.

Values are retrieved from the value system using `get_value`.

Values can be changed manually using `set_value`.

For widgets of different value types to use the same value in the storage system the larger value must be created first.

For example, when a _input_float3_ is created the value type stored is a _[float, float, float]_. A later created _input_float2_ could use the same source as the _input_float3_.

However, if the _input_float2_ was created first and then tried to share its' source with an _input_float3_ it would not work.

In order for the _input_float3_ and _input_float2_ to share the same source we can create the _input_float3_ needs to be created first. This is accomplished with `add_value`.

```python
from dearpygui.core import *
from dearpygui.simple import *

def print_me(sender, data):
    log_debug(f"checkbox values: {get_value('value_1')}")
    log_debug(f"text values: {get_value('value 2')}")
    log_debug(f"color values: {get_value('color4')}")


def reset(sender, data):
    set_value("value_1", False)
    set_value("value 2", "Hello World!")


show_logger()

with window("Tutorial"):
    add_checkbox("Radio Button1", source="value_1")
    add_checkbox("Radio Button2", source="value_1")
    add_input_text("Text Input 1", source="value 2")
    add_input_text("Text Input 2", source="value 2", password=True, tip="this input text has password applied")
    add_button("Print source values", callback=print_me)
    add_button("Reset source values", callback=reset)

    # special case when linking a smaller input type widget to a larger one create the large value first
    add_value("color4", (0.0, 0.0, 0.0, 0.0))
    add_color_edit3("color edit 3", source="color4")
    add_color_edit4("color edit 4", source="color4")

start_dearpygui()
```

## Data Storage (REMOVED IN 0.7)

DPG provides general data for data storage also. With `add_data` we can pass in any Python item to be stored as a data item and accessed later with `get_data`.

```python
from dearpygui.core import *
from dearpygui.simple import *

def store_data(sender, data):
    custom_data = {
        "Radio Button": get_value("Radio Button"),
        "Checkbox": get_value("Checkbox"),
        "Text Input": get_value("Text Input"),
    }
    add_data("stored_data", custom_data)

def print_data(sender, data):
    log_debug(get_data("stored_data"))

show_logger()
show_debug()

with window("Tutorial"):
    add_radio_button("Radio Button", items=["item1", "item2"])
    add_checkbox("Checkbox")
    add_input_text("Text Input")
    add_button("Store Data", callback=store_data)
    add_button("Print Data", callback=print_data)


start_dearpygui()
```