Requirements:

* Cython
* Numpy
* Qt5
* Built CereLink libraries

## Windows

It can be tricky to get a combination of libraries that work without too much hacking. For this reason, I recommend using the same configuration as me. I build CereLink x64 configuration using MSVC 2015 (see [BUILD.md](https://github.com/dashesy/CereLink/blob/master/BUILD.md) for instructions). I install Qt 5.11.1 x64 libraries for VS 14 2015. I use miniconda to manage a virtual environment with Python 3 + numpy + Cython.

Visual Studio 2015 can be found here: [Web](https://go.microsoft.com/fwlink/?LinkId=532606&clcid=0x409); [ISO](https://go.microsoft.com/fwlink/?LinkId=615448&clcid=0x409)

Qt 5.11 x64 binaries for VS 2015 can be installed using the Qt installer in the settings to select which components to install.

* Open an "Anaconda Prompt" and activate your virtual env.
* Change to the CereLink folder.
* `set QTDIR=C:\Qt\5.11.1\msvc2015_64`
* Make sure Visual Studio is closed.
* `pip install .`

It is possible that pip will fail to copy the required Qt dlls during the install, and that your Qt dlls are not on the path. The easiest way to fix this is to copy manually the Qt dlls (Qt5Core.dll and Qt5Xml.dll) from CereLink/dist/bin to the cerebus folder in the site-packages directory (i.e., <path_to_python>/Lib/site-packages/cerebus).