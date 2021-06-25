| [Basics](#basics) - [File Extension](#file-extension) - [Customize](#customize) - [0.6.x](https://github.com/hoffstadt/DearPyGui_06/wiki/File-and-Directory-Selector) |
|-|

## Basics
File Dialog widget has 2 main functions it can act as a normal file selector or a directory selector when `directory_selector` is set enabled.

File dialogs can be accessed by calling add_file_dialog and must be given a return callback that will run only if the user selects the "OK" button. If the window is closed any other way the callback will not be ran.  

The return callback's app_data argument will be filled out with the directory path, file name and other info as a list of strings.

```python
import dearpygui.dearpygui as dpg

def directory_picker(sender, app_data, user_dat):
    dpg.add_file_dialog(callback=apply_selected_directory, directory_selector=True, user_data=user_dat)

def apply_selected_directory(sender, app_data, user_data):
    directory = app_data['file_path_name']
    folder = app_data['file_name']
    info_items = dpg.get_item_children(user_data)[1]
    print(info_items)
    for item in info_items:
        if dpg.get_item_label(item) == "Directory Path":
            dpg.set_value(item, directory)
        else:
            dpg.set_value(item, folder)

with dpg.window(label="Tutorial", width=800, height=300):
    with dpg.group() as info:
        dpg.add_text(label="Directory Path", default_value="directory", show_label=True, color=[255, 0, 0])
        dpg.add_text(label="Folder", default_value="folder", show_label=True, color=[255, 0, 0])
    dpg.add_button(label="Directory Selector", callback=directory_picker, user_data=info)

dpg.start_dearpygui()
```
## File Extension
File Extensions can be added after a file dialog has been opened. Do this by using `add_file_extension()` and setting the parent keyword to the file dialog. 
```Python
import dearpygui.dearpygui as dpg

def directory_picker(sender, app_data, user_data):
    dialog = dpg.add_file_dialog(callback=apply_selected_directory, user_data=user_data, default_filename="happy little file name" )
    dpg.add_file_extension(".py", parent=dialog)

def apply_selected_directory(sender, app_data, user_data):
    directory = app_data['file_path_name']
    folder = app_data['file_name']
    info_items = dpg.get_item_children(user_data)[1]
    print(info_items)
    for item in info_items:
        if dpg.get_item_label(item) == "Directory Path":
            dpg.set_value(item, directory)
        else:
            dpg.set_value(item, folder)

with dpg.window(label="Tutorial", width=800, height=300):
    with dpg.group() as info:
        dpg.add_text(label="Directory Path", default_value="directory", show_label=True, color=[255, 0, 0])
        dpg.add_text(label="Folder", default_value="folder", show_label=True, color=[255, 0, 0])
    dpg.add_button(label="Directory Selector", callback=directory_picker, user_data=info)

dpg.start_dearpygui()
```
## Customize
File dialog widgets can be highly modified by using them as a container and adding widgets to it either by naming the file dialog as the (as done in the above example with extension) or using context manager.
```python
import dearpygui.dearpygui as dpg

def directory_picker(sender, app_data, user_data):
    with dpg.file_dialog(callback=apply_selected_directory, user_data=user_data, default_filename="happy little file name" ):
        dpg.add_file_extension(".py")
        dpg.add_button(label="fancy file dialog")
        with dpg.child():
            dpg.add_selectable(label="bookmark 1")
            dpg.add_selectable(label="bookmark 2")
            dpg.add_selectable(label="bookmark 3")
        

def apply_selected_directory(sender, app_data, user_data):
    directory = app_data['file_path_name']
    folder = app_data['file_name']
    info_items = dpg.get_item_children(user_data)[1]
    print(info_items)
    for item in info_items:
        if dpg.get_item_label(item) == "Directory Path":
            dpg.set_value(item, directory)
        else:
            dpg.set_value(item, folder)

with dpg.window(label="Tutorial", width=800, height=300):
    with dpg.group() as info:
        dpg.add_text(label="Directory Path", default_value="directory", show_label=True, color=[255, 0, 0])
        dpg.add_text(label="Folder", default_value="folder", show_label=True, color=[255, 0, 0])
    dpg.add_button(label="Directory Selector", callback=directory_picker, user_data=info)

dpg.start_dearpygui()
```