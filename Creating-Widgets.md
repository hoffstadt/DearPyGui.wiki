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

***

By default items are created in the order they are submitted.

However, items can be added out of order by specifying a parent container. Using the parent keyword will insert the widget at the end of the parent's child list. If you would like to insert it somewhere else, use before in combination with parent keyword to place the item before another item in the child list.

```python
from dearpygui.core import *
from dearpygui.simple import *

with window("Tutorial"):
    add_text("First created widget")
    add_text("This is some text on window 2", parent="window 2")  # we can even specify the parent before creation
    add_text("This is some text on child 1", parent="child 1")

with window("window 1"):
    with child("child 1"):
        add_checkbox("Checkbox")                              # this is a input item added inside of the child

add_checkbox("Last created widget", parent="MainWindow", before="First created widget")
add_checkbox("Last created widget 2", parent="child 1", before="Checkbox")

# empty window
with window("window 3"): # simple
    pass

start_dearpygui()
```