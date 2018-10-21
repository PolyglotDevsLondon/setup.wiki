Make sure you have all [pre-requisites installed]().
# OSX
1. Install Python: `brew install python` (Python 3)
2. Insert the Homebrew directory at the top of your [PATH environment variable](https://superuser.com/questions/284342/what-are-path-and-other-environment-variables-and-how-can-i-set-or-use-them) by updating your [`~/.bash_profile`](https://superuser.com/questions/183870/difference-between-bashrc-and-bash-profile) with 
`export PATH=/usr/local/bin:/usr/local/sbin:$PATH`
Homebrew installs [pip](https://pip.pypa.io/en/stable/quickstart/) which is the Python package manager.
3. Check if Python is installed by running the following command in the terminal:
`python --version`

# Windows
1. Download the latest version of Python from [the official Python.org website](https://www.python.org/downloads/windows/) and run the installer.
2. Select the _Add Python To PATH_ option (1) and click on _Customize installation_ (2):
![](http://imagizer-cv.imageshack.us/v2/xq90/923/4Qfi5o.jpg)
3. Change the install location to a simpler path, e.g. `C:\Python37`:
![](http://imagizer.imageshack.us/v2/xq90/923/anUIAI.jpg)
4. After finishing the installation, you might be required to restart Windows.
5. Check if Python has been installed correctly by opening the Command Prompt (or PowerShell) and running:
`python --version`

# Linux
_todo_