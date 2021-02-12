## Basics
Popups are windows that appear when the mouse is clicked a widget. In _Dear PyGui_ popups are containers that can contain any other widget. Popups are 1 of 2 widgets in which the first argument is not the name of the popup, but the widget that the popup is associated with. Popups can also be modal.

## Regular Usage
Normally when used, a popup exist until you click away from it. By default, a right click activates the popup. An example is found below:
```python
from dearpygui.core import *
from dearpygui.simple import *

with window("Tutorial"):

    add_text("Right Click Me")

    with popup("Right Click Me", "Popup ID", mousebutton=mvMouseButton_Right):
        add_text("A popup")

start_dearpygui()
```

Results:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/popups1.PNG)

Mouse Button options include:
* _mvMouseButton_Right_
* _mvMouseButton_Left_
* _mvMouseButton_Middle_
* _mvMouseButton_X1_
* _mvMouseButton_X2_

## Modal Usage
When the modal keyword is set to **True**, the popup will be modal. This prevents the user from interacting with other windows until the popup is closed. To close the popup, the `close_popup(...)` command must be used. Below is an example:
```python
from dearpygui.core import *
from dearpygui.simple import *

with window("Tutorial"):

    add_text("Right Click Me")

    with popup("Right Click Me", "Popup ID", modal=True):
        add_button("Close", callback=lambda:close_popup("Popup ID"))

start_dearpygui()
```

Results:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/popup2.PNG)