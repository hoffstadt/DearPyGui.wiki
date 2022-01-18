## Windows
**Requirements**
- [_git_](https://git-scm.com/)
- [_Visual Studio 2019_ (windows)](https://visualstudio.microsoft.com/vs/) with the following workflows:
  * Python development
  * Desktop development with C++
  * Game development with C++
  * Python >= 3.6

Instructions:
1. From within a local directory, enter the following bash commands:
```
git clone --recursive https://github.com/hoffstadt/DearPyGui
```
2. From within the root _Dear PyGui_ directory, run the following command:
```
python -m setup bdist_wheel --plat-name win_amd64 --dist-dir dist
```
3. The wheel will be found in the newly created _dist_ folder.

## MacOS (Intel)
**Requirements**
  * [_git_](https://git-scm.com/)
  * [cmake](https://cmake.org/download/) (installed as a command line tool)
  * XCode
  * [Homebrew](https://brew.sh/)
  * Python >= 3.6

Instructions:
1. From within a local directory, enter the following bash commands:
```
git clone --recursive https://github.com/hoffstadt/DearPyGui
```
2. From within the root _Dear PyGui_ directory, run the following command:
```
python3 -m setup bdist_wheel --plat-name macosx-10.6-x86_64 --dist-dir dist
```
3. The wheel will be found in the newly created _dist_ folder.

## MacOS (Apple Silicon)
**Requirements**
  * [_git_](https://git-scm.com/)
  * [cmake](https://cmake.org/download/) (installed as a command line tool)
  * XCode
  * [Homebrew](https://brew.sh/)
  * Python >= 3.6

Instructions:
This has not been tested yet.
1. From within a local directory, enter the following bash commands:
```
git clone --recursive https://github.com/hoffstadt/DearPyGui
```
2. From within the root _Dear PyGui_ directory, run the following command:
```
python3 -m setup bdist_wheel --plat-name macosx-11.0-arm64 --dist-dir dist
```
3. The wheel will be found in the newly created _dist_ folder.


## Linux
**Requirements**
  * [_git_](https://git-scm.com/)
  * [cmake](https://cmake.org/download/) (installed as a command line tool)
  * build-essential under debian/ubuntu or sudo yum groupinstall "Development Tools" in Fedora, Centos or Redhat
  * python3-dev under debian/ubuntu or python3-devel in Fedora, Centos or Redhat
  * Python >= 3.6

Instructions:
1. From within a local directory, enter the following bash commands:
```
git clone --recursive https://github.com/hoffstadt/DearPyGui
```
2. From within the root _Dear PyGui_ directory, run the following command:
```
python3 -m setup bdist_wheel --plat-name manylinux1_x86_64 --dist-dir dist
```
3. The wheel will be found in the newly created _dist_ folder.

## Raspberry Pi 4
This is not well tested. You must ensure your device is in "Legacy" mode in raspi-config.

**Requirements**
  * [_git_](https://git-scm.com/)
  * [cmake](https://cmake.org/download/) Use [`sudo apt-get install cmake`]
  * libglu1-mesa-dev
  * libgl1-mesa-dev
  * libxrandr-dev
  * libxinerama-dev
  * libxcursor-dev
  * libxi-dev
  * Python >= 3.6

Instructions:
1. From within a local directory, enter the following bash commands:
```
git clone --recursive https://github.com/hoffstadt/DearPyGui
```
2. From within the root _Dear PyGui_ directory, run the following command:
```
python3 -m setup bdist_wheel --plat-name linux_armv7l --dist-dir ../dist
```
3. The wheel will be found in the newly created _dist_ folder.