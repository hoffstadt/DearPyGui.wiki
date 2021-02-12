## Basics
Tooltips are windows that appear when a widget is hovered. In _Dear PyGui_ tooltips are containers that can contain any other widget. Tooltips are 1 of 2 widgets in which the first argument is not the name of the tooltip, but widget that the tooltip is associated with.

## Usage
```python
from dearpygui.core import *
from dearpygui.simple import *

with window("Tutorial"):
    
    add_text("Hover me")
    
    with tooltip("Hover me", "Tooltip ID"):
        add_text("A tooltip")

start_dearpygui()
```

Results:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/tooltips.PNG)