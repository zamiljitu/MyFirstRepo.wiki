### install Python Setuptools
Install setup tools based on the python version from the following link [Links for setuptools](https://pypi.python.org/simple/setuptools/).

### install Python PIP
Then execute the following command `c:\Python27\Scripts\easy_install.exe pip` in the command window. In my case the python version is 2.7 and the setuptools is installed in the above location.

### install Django==1.7.5
`pip install Django==1.7.5` is enough to install Django. But for any reason if you failed to setup environment variables in your Windows operating system, then you could try the following command: `c:\Python27\Scripts\pip.exe install Django==1.7.5` and it works for me. In my case the python version is 2.7 and pip is installed in the above location. OR if you are in this `c:\Python27\Scripts` location already from the command window, then just type `pip install Django==1.7.5` in the command window.