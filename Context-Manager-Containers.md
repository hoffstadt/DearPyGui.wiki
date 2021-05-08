## 0.6.x
Go [here](https://github.com/hoffstadt/DearPyGui_06/wiki/Context-Manager-Containers).

## 0.7.x

We have added context managers as helpers for all container items. They are accessed with ```from dearpygui.contexts import *``` and include:

| Core Command | Context Manager |
|--------------|-----------------|
| **add_table** | **with table(...):** |
| **add_window** | **with window(...):** |
| **add_menu_bar** | **with menu_bar(...):** |
| **add_child** | **with child(...):** |
| **add_collapsing_header** | **with collapsing_header(...):** |
| **add_group** | **with group(...):** |
| **add_node** | **with node(...):** |
| **add_node_attribute** | **with node_attribute(...):** |
| **add_node_editor** | **with node_editor(...):** |
| **add_staging_container** | **with staging_container(...):** |
| **add_tab_bar** | **with tab_bar(...):** |
| **add_tab** | **with tab(...):** |
| **add_tree_node** | **with tree_node(...):** |
| **add_tooltip** | **with tooltip(...):** |
| **add_popup** | **with popup(...):** |


### Benefits:
1. Automatically push the container to the container stack.
2. Automatically pop the container off the container stack.
2. They make the code more readable and structured.

---

### Context Managers:
```python
from dearpygui.core import *
from dearpygui.simple import *  # note: this module name will change

with window(label="Main"):

    with menu_bar():

        with menu(label="Themes"):
            add_menu_item(label="Dark")
            add_menu_item(label="Light")
            add_menu_item(label="Classic")

            with menu(label="Other Themes"):
                add_menu_item(label="Purple")
                add_menu_item(label="Gold")
                add_menu_item(label="Red")

        with menu(label="Tools"):
            add_menu_item(label="Show Logger")
            add_menu_item(label="Show About")

        with menu(label="Oddities"):
            add_button(label="A Button")
            add_simple_plot(label="Menu plot", (0.3, 0.9, 2.5, 8.9), height = 80)

start_dearpygui()
```

---

### Explicit Parental Assignment:
```python
from dearpygui.core import *
from dearpygui.simple import *  # note: this module name will change

w = add_window(label="Main")

mb = add_menu_bar(parent=w)

themes = add_menu("Themes", parent=mb)
add_menu_item(label="Dark", parent=themes)
add_menu_item(label="Light", parent=themes)

other_themes = add_menu("Other Themes", parent=themes)
add_menu_item(label="Purple", parent=other_themes)
add_menu_item(label="Gold", parent=other_themes)
add_menu_item(label="Red", parent=other_themes)

tools = add_menu(label="Tools", parent=mb)
add_menu_item(label="Show Logger", parent=tools)
add_menu_item(label="Show About", parent=tools)

oddities = add_menu(label="Oddities")
add_button(label="A Button", parent=oddities)
add_simple_plot(label="A menu plot", (0.3, 0.9, 2.5, 8.9), height=80, parent=oddities)

start_dearpygui()
```

---

### Container Stack Operations:
```python
from dearpygui.core import *
from dearpygui.simple import *  # note: this module name will change

push_container_stack(add_window(label="Main"))

push_container_stack(add_menu_bar())

push_container_stack(add_menu(label="Themes"))
add_menu_item(label="Dark")
add_menu_item(label="Light")
pop_container_stack()

push_container_stack(add_menu(label="Tools"))
add_menu_item(label="Show Logger")
add_menu_item(label="Show About")
pop_container_stack()

# remove menu_bar from container stack
pop_container_stack()

# remove window from container stack
pop_container_stack()

start_dearpygui()
```
