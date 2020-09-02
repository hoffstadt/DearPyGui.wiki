## Dear PyGui: Using Fonts

Dear ImGui (thus Dear PyGui also) embeds a copy of 'ProggyClean.ttf' (by Tristan Grimmer),
a 13 pixels high, pixel-perfect font used by default. ProggyClean does not scale smoothly, therefore it is recommended that you load your own file when using Dear PyGui in an application aiming to look nice and wanting to support multiple resolutions.

You do this by loading external .TTF/.OTF files. 
In the [Resources/](https://github.com/hoffstadt/DearPyGui/tree/master/Resources) folder you can find an example of a otf font.

 ## Readme First

- All loaded fonts glyphs are rendered into a single texture atlas ahead of time. Calling `add_additional_font` will build the atlas. 

- You can use the style editor `show_style_editor` in the "Fonts" section to browse your fonts and understand what's going on if you have an issue.

## Font Loading Instructions
```python
add_additional_font("NotoSerifCJKjp-Medium.otf", 20, "japanese")
```
The current options for custom glyph ranges:
- korean
- japanese
- chinese_full
- chinese_simplified_common
- cryillic
- thai
- vietnamese

## Loading Specific Unicode Characters
```python
add_additional_font("NotoSerifCJKjp-Medium.otf", 20, custom_glyph_chars=[0x011b, 0x0161])
```

## Loading Custom Ranges of Unicode Characters
```python
add_additional_font("NotoSerifCJKjp-Medium.otf", 20, custom_glyph_ranges=[[0x0100, 0x017f], [0x0180, 0x024F]])
```


## Where to find the unicode character codes?
[Unicode Characters](https://en.wikipedia.org/wiki/List_of_Unicode_characters)

If you get an error, either the file location is wrong or glyph_ranges was not a valid selection.

