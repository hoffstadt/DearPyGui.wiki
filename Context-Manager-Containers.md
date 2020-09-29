We have added context managers as helpers for all container items. They are accessed with ```from dearpygui.simple import *``` and include:

**Command**...............................**Context Manager**
* **add_window**---------------**_window_**
* **add_menu_bar**------------**_menu_bar_**
* **add_menu**-----------------**_menu_**
* **add_child**------------------**_child_**
* **add_collapsing_header**---**_collapsing_header_**
* **add_group**-----------------**_group_**
* **add_tab_bar**---------------**_tab_bar_**
* **add_tab**--------------------**_tab_**
* **add_tree_node**------------**_tree_node_**
* **add_tooltip**----------------**_tooltip_**
* **add_popup**----------------**_popup_**
* **add_managed_columns**----------------**_managed_columns_**

### Benefits:
1. These helpers automate closing the container (with **end()**)
2. They make the code more readable.

### Before:
```python
from dearpygui.core import *
from dearpygui.simple import *

add_window("Main")

add_menu_bar("MenuBar")

add_menu("Themes")
add_menu_item("Dark", callback = ThemeCallback)
add_menu_item("Light", callback = ThemeCallback)
add_menu("Other Themes")
add_menu_item("Purple", callback = ThemeCallback)
add_menu_item("Gold", callback = ThemeCallback)
add_menu_item("Red", callback = ThemeCallback)
end()
end()

add_menu("Tools")
add_menu_item("Show Logger", callback = show_logger)
add_menu_item("Show About", callback = show_about)
end()

add_menu("Oddities")
add_button("A Button")
add_simple_plot("A menu plot", (0.3, 0.9, 2.5, 8.9), height = 80)
end()

end()

start_dearpygui()
```

---

### After:
```python
from dearpygui.core import *
from dearpygui.simple import *

with window("Main"):

    with menu_bar("MenuBar"):

        with menu("Themes"):
            add_menu_item("Dark", callback = ThemeCallback)
            add_menu_item("Light", callback = ThemeCallback)
            add_menu_item("Classic", callback = ThemeCallback)

            with menu("Other Themes"):
                add_menu_item("Purple", callback = ThemeCallback)
                add_menu_item("Gold", callback = ThemeCallback)
                add_menu_item("Red", callback = ThemeCallback)

        with menu("Tools"):
            add_menu_item("Show Logger", callback = show_logger)
            add_menu_item("Show About", callback = show_about)

        with menu("Oddities"):
            add_button("A Button")
            add_simple_plot("A menu plot", (0.3, 0.9, 2.5, 8.9), height = 80)

start_dearpygui()
```
