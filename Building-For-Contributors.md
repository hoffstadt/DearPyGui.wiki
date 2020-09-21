This will be completed soon.

### Windows

---

**Requirements**
- [_git_](https://git-scm.com/)
- [_Visual Studio 2019_ (windows)](https://visualstudio.microsoft.com/vs/) with the following workflows:
  * Python development
  * Desktop development with C++
  * Game development with C++

Instructions:
1. From within a local directory, enter the following bash commands:
```
git clone --recursive https://github.com/hoffstadt/DearPyGui
```
3. Open the _Scripts_ folder and run the _BuildPythonForWindows.bat_ file.
4. In Visual Studio, use _Open a local folder_ to open _DearPyGui_ folder. This will use CMakeLists.txt as the project file.
5. Run _Build All_.

---

### DearSandbox
_DearSandbox_ is the embedded version of Python and dearpygui.core which is used for testing and developing Dear PyGui. The only difference between this version and the final version released to pypi is the import name. Also, Python "print" statements are sent to the logger in this version.

### PureImGui
_PureImGui_ is for testing pure Dear ImGui commands and features.