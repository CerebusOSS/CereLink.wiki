Requirements:

* Cython
* Numpy
* Qt5
* Built CereLink libraries

## Windows

It can be tricky to get a combination of libraries that work without too much hacking. For this reason, I recommend using the same configuration as me. I use miniconda to manage a virtual environment with Python 3 + numpy + Cython. I installed Qt5 binaries for MSVC 2015 and built CereLink/dist/lib64/cbsdk<_static>.lib using MSVC 2015.

* Open an "Anaconda Prompt" and activate your virtual env.
* Change to the CereLink folder.
* `set QTDIR=C:\Qt\5.11.1\msvc2015_64`
* Make sure Visual Studio is closed.
* `pip install .`