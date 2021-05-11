## 0.6.x
Go [here](https://github.com/hoffstadt/DearPyGui_06/wiki/Widget-Callbacks).

## 0.7.x
Most widgets have a callback which is submitted to a **queue of callbacks** when the widget is interacted with.

Callbacks are used to give functionality to widgets. Callbacks can either be assigned to the widget upon creation or after creation using `set_item_callback` as shown in the code below.

## Callback Basics

Callbacks in _Dear PyGui_ typically take in a **sender** and **data** argument.

The **sender** argument is used by _Dear PyGui_ to inform the callback which widget triggered the callback by sending the id.

The **data** argument is used by various standard callbacks to send additional data by specifying the callback **callback_data**.

```python
import dearpygui.core as dpg
import dearpygui.contexts as cxt
import dearpygui.simple as smpl

def button_callback(sender, data):
    print(f"sender is: {sender}")
    print(f"data is: {data}")

with cxt.window(label="Tutorial"):

    dpg.add_input_text(label="Input Text", default_value="Hello World!")
    dpg.add_button(label="Apply", callback=button_callback, callback_data="Some Data")

smpl.start_dearpygui() 
```

## Callback Data
In order to send data to the **data** keyword of your callback, you need to use the **callback_data** keyword when you create the widget. This can be any python object. 

### Note
* **If the _callback_data_ object is a callable, it will run and return the result each time the callback is ran**.

```python
import dearpygui.core as dpg
import dearpygui.contexts as cxt
import dearpygui.simple as smpl

def callback(sender, data):
    print(sender, "\t", data)

with cxt.window(label="Tutorial"):
    
    widget = dpg.add_input_text(label="Input")
    dpg.add_button(label="Press me 1", callback=callback, callback_data=5) # simply sends value through
    dpg.add_button(label="Press me 2", callback=callback, callback_data=lambda: dpg.get_value(widget)) # calls the lambda and sends result through

smpl.start_dearpygui() 
```
