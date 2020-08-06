# FAQ (Frequenty Asked Questions)

## Index

| **Q&A: Basics** |
:---------------------------------------------------------- |
| [Where is the documentation?](#q-where-is-the-documentation) |
| **Q&A: Integration** |
| [How to get started?](#q-how-to-get-started) |
| **Q&A: Usage** |
| [How can I have multiple widgets with the same label/ID?](#how-can-i-have-multiple-widgets-with-the-same-label/ID?) |
| [How can I integrate DearPyGui with **pygame**?](#how-can-i-integrate-dearpygui-with-pygame?) |
| **Q&A: Concerns** |
| [Can you reskin the look of Dear PyGui?](#q-can-you-reskin-the-look-of-dear-pygui) |
| **Q&A: Community** |
| [How can I help?](#q-how-can-i-help) |


# Q&A: Basics

### Q: Where is the documentation?

**This library is poorly documented at the moment but this is being addressed**
- Several standalone example applications are provided in the **Examples** folder.
- The [Wiki](https://github.com/RaylockLLC/DearPyGui/wiki) has many resources and links.

----

# Q&A: Integration

### Q: How to get started?

- Install Python 3.8.5 (32 or 64 bit is fine)
- Assuming Python is on your PATH, pip install Dear PyGui by running `pip install dearpygui` in your terminal/command prompt.

---

# Q&A: Usage

### Q: How can I have multiple widgets with the same label/ID?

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
- If you want to completely hide the label, but still need an ID:
```python
add_checkbox("##On");  # Label = "",       ID = "##On"   // No visible label, just a checkbox!
```

---

### Q: How can I integrate DearPyGui with pygame?

Simple. Although DearPyGui is technically not a IMGUI, it can still be used like one. Create the app like you normal would but instead of calling _start_dearpygui_, call **setup_dearpygui** before your event loop, **render_dearpygui_frame** inside your event loop, and **cleanup_dearpygui** after your event loop. You can then use DearPyGui to modify game state, for debugging, or anything else. In code:
```python
from dearpygui.dearpygui import *

# existing code

# DearPyGui code
add_button("Modify Game", callback="modify_game")

def modify_game(sender, data):
    # modify something

setup_dearpygui()

# event loop
while True:

    render_dearpygui_frame()

    # pygame code

cleanup_dearpygui()
```


---

# Q&A: Concerns

### Q: Can you reskin the look of Dear PyGui?

Currently there are 10 provided themes. However we will soon be adding a theme/style system to allow users to change most aspects of Dear PyGui (colors and styles).

---

# Q&A: Community

### Q: How can I help?
- Businesses: please reach out to `contact AT info@raylock.com` if you work in a place using Dear PyGui! We can discuss ways for your company to fund development via invoiced technical support, maintenance or sponsoring contacts. This is among the most useful thing you can do for Dear PyGui. With increased funding we can hire more people working on this project.
- Individuals: you can support continued maintenance and development via PayPal donations.
