### Requirements
 
Morphine is based on python language. It can be executed by either python2.x or python3.x or both. But python3.x is recommended

**Python Download Link**
+ [Windows](https://www.python.org/downloads/windows/)
+ [Linux](https://www.python.org/downloads/source/)

    _alternatives_
    + Ubuntu/Debian
        ```
        $ sudo apt-get update
        $ sudo apt-get upgrade -y
        $ sudo apt-get install python3 python3-pip -y
        ```
    + Arch Linux
      ```
      $ sudo pacman -S python python-pip --noconfirm
      ```
    + Other Linux Distros
      ```
      $ wget https://www.python.org/ftp/python/3.7.0/Python-3.7.0.tar.xz
      $ tar xvf Python-3.7.0.tar.xz
      $ cd Python-3.7.0.tar.xz
      $ ./configure
      $ make
      $ make install
      ```
+ [MacOS X](https://www.python.org/downloads/mac-osx/)


### Dependencies
**Morphine** depends on 2 python packages
1. [yapf](https://pypi.org/project/yapf/)
   ```
   $ pip install --user yapf
   ```
2. [PyQt5](https://pypi.org/project/PyQt5/)
   ```
   $ pip install --user pyqt5
   ```