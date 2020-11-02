# FAQ (Frequenty Asked Questions)

## Index

| **Q&A: Basics** |
:---------------------------------------------------------- |
| [Where is the documentation?](#q-where-is-the-documentation) |
| **Q&A: Integration** |
| [How to get started?](#q-how-to-get-started) |
| **Q&A: Usage** |
| [How can I have multiple widgets with the same label/ID?](#q-how-can-i-have-multiple-widgets-with-the-same-id) |
| [How can I make widgets share the same data?](#q-how-can-i-make-widgets-share-the-same-data) |
| [How can I integrate DearPyGui with **pygame**?](#q-how-can-i-integrate-dearpygui-with-pygame) |
| **Q&A: Concerns** |
| [Can you reskin the look of Dear PyGui?](#q-can-you-reskin-the-look-of-dear-pygui) |
| **Q&A: Community** |
| [How can I help?](#q-how-can-i-help) |


# Q&A: Basics

### Q: Where is the documentation?

**This library is poorly documented at the moment but this is being addressed**
- Several standalone example applications are provided in the [**DearPyGui-Examples**](https://github.com/Pcothren/DearPyGui-Examples) repo.
- The [Wiki](https://github.com/RaylockLLC/DearPyGui/wiki) has many resources and links.

----

# Q&A: Integration

### Q: How to get started?

- Install 64 bit Python (3.6 or greater)
- For windows, run ```python -m pip3 install dearpygui```
- For Linux/MacOS, run ```pip3 install dearpygui```

---

# Q&A: Usage

### Q: How can I have multiple widgets with the same ID?

- Most widgets have both a label and an ID. By default they are set to the same value (the value used when creating the widget). IDs need to be unique. If you need to change the label or would like multiple widgets to have the same label, use:
```python
set_item_label("Widget ID", "New label")
```

- Solving ID conflict in a simple/local context:
When passing a label you can optionally specify extra ID information within string itself.
Use "##" to pass a complement to the ID that won't be visible to the end-user.
This helps solving the simple collision cases when you know e.g. at compilation time which items
are going to be created:
```python
add_button("Play");        # Label = "Play",   ID = "Play"
add_button("Play##foo1");  # Label = "Play",   ID = "Play##foo1"  // Different from above
add_button("Play##foo2");  # Label = "Play",   ID = "Play##foo2"  // Different from above
```

---

### Q: How can I make widgets share the same data?

You need to ensure the widgets share similar underlying data structures, for example the color picker and slider int 4. Next, you add the shared data to the value storage system and use the **source** keyword:
```python
add_color_picker4("Widget 1", source="Color Data")
add_slider_float4("Widget 2", source="Color Data")
```

---

### Q: How can I integrate Dear PyGui with pygame?

Simple. Although DearPyGui is technically not a IMGUI, it can still be used like one. Create the app like you normal would but instead of calling _start_dearpygui_, call **setup_dearpygui** before your event loop, **render_dearpygui_frame** inside your event loop, and **cleanup_dearpygui** after your event loop. You can then use DearPyGui to modify game state, for debugging, or anything else. In code:
```python
from dearpygui.core import *
from dearpygui.simple import *

# existing code

def modify_game(sender, data):
    # modify something

# DearPyGui code
add_button("Modify Game", callback=modify_game)



setup_dearpygui()

# event loop
while is_dearpygui_running():

    render_dearpygui_frame()

    # pygame code

cleanup_dearpygui()
```


---

# Q&A: Concerns

### Q: Can you reskin the look of Dear PyGui?

Currently there are 10 provided themes. Which can be accessed with ```set_theme(...)```. You can also use ```show_style_editor()``` to create your own!

---

# Q&A: Community

### Q: How can I help?
- Simple, sponsor us!
