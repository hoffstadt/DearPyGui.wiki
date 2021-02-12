DPG items can be broken down into :

* regular items (i.e. inputs, buttons)
* container items (i.e. window, popup, tooltip, child)
* layout items (i.e. group, next_column)
* Items are added with their respective add_*** commands or context managers.

***

Every item must have a unique name. By default the name will become the label (if applicable). In the event that you would like to change the widget's label you may
* Use the label keyword which will display the label instead of the name for the item.
* Place a "##" trailing the name (ex. "displayed_name##unique_part") anything after the "##" will be hidden from the displayed name.

Some item names are auto generated for items without required name arguments in the function. (i.e. same_line). However, these have an optional name keyword which can be filled out if you need to reference the item at a later time.

```python
from dearpygui.core import *
from dearpygui.simple import *

with window("Tutorial"):
    add_button("Apply")
    add_same_line(spacing=10)
    add_button("Apply##1")
    add_same_line(spacing=10, name="sameline1")
    add_button("Apply2", label="Apply")
    add_spacing(count=5, name="spacing1")
    add_button("Apply##3")

start_dearpygui() 
```

Result:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/creating_widgets_1.PNG)

***

Container items are used to hold other items and are implemented by either

* Starting the container with its add_*** function, then completing the container the end function.
* Using _dearpygui.simple_ and and the corresponding containers context manager (recommended method).

When container items are "added", they are pushed onto the parent stack. Any item added after will belong to the parent on the top of the stack. When a container item is "ended" they are popped off the parent stack.

```python
from dearpygui.core import *
from dearpygui.simple import *

add_window("Tutorial")
add_text("This is some text on window 2")
end()

start_dearpygui() 
```

_dearpygui.simple_'s context managers automate calling the end function and allows for code folding and shows a hierarchy in the code itself.

```python
from dearpygui.core import *
from dearpygui.simple import *

with window("Tutorial"):
    add_text("This is some text on window 2")

start_dearpygui() 
```

Result:

![](https://github.com/hoffstadt/DearPyGui/blob/assets/wiki_images/creating_widgets_2.PNG)
