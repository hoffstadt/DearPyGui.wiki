The primary window fills the viewport and resizes with it. It will also always remain in the background of other windows. A window can be set as the primary window by using the **primary_window** keyword of `start_dearpygui` or using the `set_primary_window` command.

```python
from dearpygui.core import *
from dearpygui.simple import *

with window("Tutorial"):
    add_checkbox("Radio Button", default_value=False)
    print("First value of the Radio Button is: ", get_value("Radio Button"))
    set_value("Radio Button", True)
    print("Value after setting the Radio Button is: ", get_value("Radio Button"))

start_dearpygui(primary_window="Tutorial")
```