## 0.6.x
Go [here](https://github.com/hoffstadt/DearPyGui_06/wiki/Widget-Callbacks).

## 0.7.x
Most widgets have a callback which is submitted to a **queue of callbacks** when the widget is interacted with.

Callbacks are used to give functionality to widgets. Callbacks can either be assigned to the widget upon creation or after creation using `set_item_callback` as shown in the code below.

## Callback Basics

Callbacks in _Dear PyGui_ take **sender**, **app_data**, **user_data** arguments.

The **sender** argument is used by _Dear PyGui_ to inform the callback which widget triggered the callback by sending the id.

The **app_data** argument is used _Dear PyGui_ to send information to the callback.

The **user_data** argument is data passed to callback when using the **user_data** keyword.

```python
import dearpygui.core as dpg
import dearpygui.contexts as cxt
import dearpygui.simple as smpl

def button_callback(sender, app_data, user_data):
    print(f"sender is: {sender}")
    print(f"app_data is: {app_data}")
    print(f"user_data is: {user_data}")

with cxt.window(label="Tutorial"):

    dpg.add_button(label="Apply", callback=button_callback, user_data="Some Data")

smpl.start_dearpygui() 
```

## User Data
In order to send data to the **user_data** keyword of your callback, you need to use the **user_data** keyword when you create the widget. This can be any python object. 

### Note
* **If the _user_data_ object is a callable, it will run and return the result each time the callback is ran**.

```python
import dearpygui.core as dpg
import dearpygui.contexts as cxt
import dearpygui.simple as smpl

def callback(sender, app_data, user_data):
    print(sender, "\t", app_data, "\t", user_data)

with cxt.window(label="Tutorial"):
    
    widget = dpg.add_input_text(label="Input")
    dpg.add_button(label="Press me 1", callback=callback, user_data=5) # simply sends value through
    dpg.add_button(label="Press me 2", callback=callback, user_data=lambda: dpg.get_value(widget)) # calls the lambda and sends result through

smpl.start_dearpygui() 
```
