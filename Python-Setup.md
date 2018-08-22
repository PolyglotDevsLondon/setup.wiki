Make sure you have all [pre-requisites installed]().
# OSX
1. Install Python: `brew install python` (Python 3)
2. Insert the Homebrew directory at the top of your [PATH environment variable](https://superuser.com/questions/284342/what-are-path-and-other-environment-variables-and-how-can-i-set-or-use-them) by updating your [`~/.bash_profile`](https://superuser.com/questions/183870/difference-between-bashrc-and-bash-profile) with 
`export PATH=/usr/local/bin:/usr/local/sbin:$PATH`
Homebrew installs [pip](https://pip.pypa.io/en/stable/quickstart/) which is the Python package manager.
3. Check Python is installed by running the following command in the terminal:
`python --version`

# Windows
1. Download Python 3 from [Python.org](https://www.python.org/downloads/) and install it (be sure to check the *Add Python 3.x to PATH* checkbox during the installation)
2. Check Python is installed by running the following command in the terminal:
`python --version`
3. Install virtualenv with the following command: `pip install virtualenv` (or `python -m pip install virtualenv` if the first one is not working)
4. Install virtualenvwrapper with the following command: `pip install virtualenvwrapper-win` (or `python -m pip install virtualenvwrapper-win` if the first one is not working)

# Linux
_todo_