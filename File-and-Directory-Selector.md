## 0.6.x
Go [here](https://github.com/hoffstadt/DearPyGui_06/wiki/File-and-Directory-Selector).

## 0.7.x
### UNDER CONSTRUCTION
File dialogs are used by calling open_file_dialog which must be given a return callback. The return callback's app_data argument will be filled out with the directory path & file path as a list of strings. Extensions are an optional keyword to the file dialog that will give selections to filter the displayed files in the dialog based on their extensions.

Typically file dialog are called by another widget such as a button so this is how it will be done in the example.

```python
import dearpygui.core as dpg
import dearpygui.simple as smpl
import dearpygui.contexts as cxt


def directory_picker(sender, app_data, user_dat):
    dpg.add_file_dialog(callback=apply_selected_directory, directory_selector=True, user_data=user_dat)

def apply_selected_directory(sender, app_data, user_data):
    directory = app_data['file_path_name']
    folder = app_data['file_name']
    info_items = dpg.get_item_info(user_data)['children'][1]
    for item in info_items:
        if smpl.get_item_label(item) == "Directory Path":
            dpg.set_value(item, directory)
        else:
            dpg.set_value(item, folder)

with cxt.window(label="Tutorial", width=800, height=300):
    with cxt.group() as info:
        dpg.add_text(label="Directory Path", default_value="directory", show_label=True, color=[255, 0, 0])
        dpg.add_text(label="Folder", default_value="folder", show_label=True, color=[255, 0, 0])
    dpg.add_button(label="Directory Selector", callback=directory_picker, user_data=info)

smpl.start_dearpygui()
```