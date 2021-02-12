## Note
This currently uses the embedded Python used for development to build the library and thus the wheel is only built for the most recent version of Python (3.9).

## Windows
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
3. Open the _Scripts_ folder and run the _BuildLocalWheelWindows.bat_ file.
4. Wheel will be found in the newly created _dist_ folder

## MacOS
**Requirements**
- [_git_](https://git-scm.com/)
- [cmake](https://cmake.org/download/) (installed as a command line tool)
- XCode
- [Homebrew](https://brew.sh/)

Instructions:
1. From within a local directory, enter the following bash commands:
```
git clone --recursive https://github.com/hoffstadt/DearPyGui
```
2. From the terminal, enter the  _Scripts_ folder and run the following bash commands:
```bash
chmod +x BuildLocalWheelMacIntel.sh
./BuildLocalWheelMacIntel.sh
```
or for the new Arm processors (not tested):
```bash
chmod +x BuildLocalWheelMacArm.sh
./BuildLocalWheelMacM1.sh
```
4. Wheel will be found in the newly created _dist_ folder
