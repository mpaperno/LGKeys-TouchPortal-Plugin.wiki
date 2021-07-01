# False Virus Detection in Distributions

This plugin is written in Python, which usually requires a specific version of Python installed on the computer running the plugin. I tried to make it easy to install this plugin by building all the Python code into self-contained executable files which do not require a Python installation on your computer. To do this I use a Python program called [PyInstaller](https://github.com/pyinstaller/pyinstaller).

Unfortunately the produced executable files may trigger false virus detection in some AV software. This is **not** a virus in _LGKeys_ plugin or any of the bundled Python code. This _is_ a common problem with anything produced by _PyInstaller_. As for example [this Google search](https://www.google.com/search?q=pyinstaller+false+virus+detected) will show.

If you do not feel comfortable using the pre-built code with virus warnings, or if your AV "won't let you," there is an alternative to run the plain-text Python version of this plugin.

## Using Source Code Version

### Requirements

* You will need Python 3.8 or higher, preferably the 64-bit version. Make sure `pip` is also installed (optional with some installations). Tested with [python.org](https://www.python.org/downloads/) versions (v3.9.5 as of writing) on Windows 10 and MacOS 11).
* Extra Python modules: `pyee`, `requests`, and for Windows only `pywin32`. You can install these with `pip install pyee requests pywin32` at a console/terminal command line.
* The source code of this plugin. This can be downloaded from the [Releases](https://github.com/mpaperno/LGKeys-TouchPortal-Plugin/releases) page, or from the repository [home page](https://github.com/mpaperno/LGKeys-TouchPortal-Plugin/) by clicking the green "Code" button at top right and selecting the "Download zip" option.
