Setting up _MarvelSandbox_ to run in any IDE requires sending your python file (module) to the _MarvelSandbox_ executable with the appropriate flags:

`path/to/MarvelSandbox.exe --app YourModule --path PathToModuleDirectory`

In the future, we will add actual Plugins to various IDE's to provide a more integrated experience.

If your IDE supports type hints, feel free to use the stub files in _MarvelSandbox/stubs_. Just place them next to your module.

## Visual Studio
1. Go to _Tools > External Tools..._
2. **Add** a new External Tool
3. Give the tool a title (i.e. _MarvelSandbox_)
4. For **Command**, Click "..." and find **MarvelSandbox.exe**
5. For **arguments** use `--app $(ItemFileName) --noconfig` to run current file or `--app YourFileWithoutExtension --noconfig` to run a particular file.
6. For **Initial directory** use the directory where **MarvelSandbox.exe** is located.
7. Now just click _Tools > MarvelSandbox_ to run your app.

## Sublime
1. Go to _Tools > Developer > New Plugin..._
2. Add the following Pluggin using your module and the path to _MarvelSandbox.exe_:
```python
import sublime
import sublime_plugin
import subprocess

class MarvelSandboxCommand(sublime_plugin.TextCommand):
    def run(self, edit):
        subprocess.Popen(["path/to/MarvelSandbox.exe", "--app", "YourModule", "--path" , "path/to/YourModuleDirectory/"])
        
        # if your module is named App.py and is in the folder with 
        # MarvelSandbox.exe, here is the correct command
        # subprocess.Popen(["MarvelSandbox.exe", "--app", "App"]) 
````
3. Go to _Preferences > Key Bindings_
4. Add the following to the user keymap: `{ "keys": ["f5"], "command": "marvel_sandbox" }`
5. Press **F5** to run your script.