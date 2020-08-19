## Dear PyGui: Using Fonts

Dear ImGui (thus Dear PyGui also) embeds a copy of 'ProggyClean.ttf' (by Tristan Grimmer),
a 13 pixels high, pixel-perfect font used by default. ProggyClean does not scale smoothly, therefore it is recommended that you load your own file when using Dear PyGui in an application aiming to look nice and wanting to support multiple resolutions.

You do this by loading external .TTF/.OTF files. 
In the [Resources/](https://github.com/hoffstadt/DearPyGui/tree/master/Resources) folder you can find an example of a ttf font.

 ## Readme First

- All loaded fonts glyphs are rendered into a single texture atlas ahead of time. Calling `add_additional_font` will build the atlas. 

- You can use the style editor `show_style_editor` in the "Fonts" section to browse your fonts and understand what's going on if you have an issue.

## Font Loading Instructions
```python
add_additional_font("font.ttf", 20, "japanese")
```
The current options for custom glyph ranges:
- korean
- japanese
- chinese_full
- chinese_simplified_common
- cryillic
- thai
- vietnamese

## Future of Fonts
While this API does the basics of what is required, a more robust font system will be implemented in the future.

If you get an error, either the file location is wrong or glyph_ranges was not a valid selection.

