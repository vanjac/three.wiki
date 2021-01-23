Please let me know through the Issues page if you test these instructions, successfully or not.

three requires at least Python 3.4, but the [latest version](https://www.python.org/downloads/) of Python 3.x is recommended. You will need to download the [latest version of three](https://github.com/vanjac/three/releases) also. Then find the instructions for your OS below to install the necessary Python packages.

# Windows installation
Tested on Windows 10.
- Install pillow: instructions for Windows [here](https://pillow.readthedocs.io/en/3.0.0/installation.html#windows-installation).
- Install PyOpenGL and PyOpenGL_accelerate:
  - First install freeglut:
    - Download [here](http://www.transmissionzero.co.uk/software/freeglut-devel/) or somewhere else.
    - Extract, put somewhere where you won't move it.
    - Add it to the PATH environment variable. Go to: Control Panel > System and Security > System > Advanced system settings > Environment variables. Select PATH, click Edit, and click New in the resulting dialog. Copy in the path to the `bin` folder in the extracted freeglut archive.
    - Restart your computer.
  - Follow the instructions [here](http://pyopengl.sourceforge.net/documentation/installation.html).
    - PyOpenGL_accelerate seems to have installation problems on Windows. It is optional.
  - If you get a `NullFunctionError` from PyOpenGL when you run three, first make sure that you installed freeglut correctly as described above, and restarted your computer. If it still doesn't work, uninstall PyOpenGL and PyOpenGL_accelerate and install them from [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyopengl) instead.
- Install pyautogui: 
  - Make sure you have installed pillow first.
  - Follow the Windows instructions [here](https://pyautogui.readthedocs.io/en/latest/install.html).
- Install pyaudio:
  - Follow the Windows instructions [here](https://people.csail.mit.edu/hubert/pyaudio/#downloads).
  - For Python versions 3.7 or later, install from [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio) instead.

# Mac installation
Tested on OS X 10.11.6.
- Install pillow:
  - Run `xcode-select --install` in a Terminal first.
  - Follow the Mac instructions [here](https://pillow.readthedocs.io/en/3.0.0/installation.html#os-x-installation).
- Install PyOpenGL and PyOpenGL_accelerate: instructions [here](http://pyopengl.sourceforge.net/documentation/installation.html).
  - PyOpenGL_accelerate is recommended, but optional if you can't get it to install.
- Install pyautogui: 
  - Make sure you have installed pillow first.
  - Follow the Mac instructions [here](https://pyautogui.readthedocs.io/en/latest/install.html).
- Install pyaudio:
  - Follow the Mac instructions [here](https://people.csail.mit.edu/hubert/pyaudio/#downloads).

# Linux installation
Tested on Fedora 24 and openSUSE Leap 42.1.
If you have problems with pip "Permission denied" errors on any of these steps, you can try using either `sudo -H pip3 install the-package` or `pip3 install --user the-package`.
- Install pillow:
  - Follow the instructions for Linux [here](https://pillow.readthedocs.io/en/3.0.0/installation.html#linux-installation).
    - On Fedora use `dnf` instead of `yum`, if available
    - Make sure you are installing for Python 3. For example, on Fedora install `python3-devel` instead of `python-devel`.
  - Run `pip3 install pillow`.
- Install PyOpenGL and PyOpenGL_accelerate:
  - First use a package manager to install `python3-dev` (or `python3-devel`), and `freeglut` (or `freeglut-devel`, or equivalent).
    - On Fedora, you might need to run `dnf install redhat-rpm-config` first.
  - Follow the instructions [here](http://pyopengl.sourceforge.net/documentation/installation.html). Replace `pip` with `pip3`.
    - PyOpenGL_accelerate is recommended, but optional if you can't get it to install.
- Install pyautogui: 
  - Make sure you have installed pillow first.
  - Follow the Linux instructions [here](https://pyautogui.readthedocs.io/en/latest/install.html).
    - The instructions refer to `python3-tk`, which may be called `python3-tkinter` instead; and `python3-dev`, which may be called `python3-devel` instead. 
    - If you get an Xlib error on the last step, type `xhost +` before you try to install it again. ([reference](https://ubuntuforums.org/showthread.php?t=2290602)). This problem can also occur if you try to run pip as the superuser - instead of doing that, try using the `--user` flag for pip.
- Install pyaudio:
  - Follow the instructions [here](https://people.csail.mit.edu/hubert/pyaudio/#downloads).
