Setting up _MarvelSandbox_ to run in any IDE requires sending your python file (module) to the _MarvelSandbox_ executable with the appropriate flags:

`path/to/MarvelSandbox.exe --app YourModule --path PathToModuleDirectory`

In the future, we will add actual Plug-ins to various IDE's to provide a more integrated experience.

## Visual Studio
1. Go to _Tools > External Tools..._
2. **Add** a new External Tool
3. Give the tool a title (i.e. _MarvelSandbox_)
4. For **Command**, Click "..." and find **MarvelSandbox.exe**
5. For **arguments** use `--app $(ItemFileName) --noconfig` to run current file or `--app YourFileWithoutExtension --noconfig` to run a particular file.
6. For **Initial directory** use the directory where **MarvelSandbox.exe** is located.
7. Now just click _Tools > MarvelSandbox_ to run your app.