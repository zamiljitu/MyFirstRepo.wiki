### Set Python Environment variables
To set environment variables for Python type the following command: `set PATH=%PATH%;C:\Python27` and for PIP type the following command: `set PATH=%PATH%;C:\Python27\Scripts`. In my case the python version is 2.7 and the PIP is installed in the above location. Please not that I have tried several ways to set environment variables but none of them worked for me. But the above command works for me only. You can also print/check the environment variables by typing the following command: `echo %PATH%`. Please note another important is that I didn't reboot my machine after set the environment variables and works for me. I tried all the above command in Windows 7. After setting up the above environment variables, the command for installing python setuptools, PIP, and Django (mentioned below) are also working well.

### install Python Setuptools
Install setup tools based on the python version from the following link [Links for setuptools](https://pypi.python.org/simple/setuptools/).

### install Python PIP
Then execute the following command `c:\Python27\Scripts\easy_install.exe pip` in the command window. In my case the python version is 2.7 and the setuptools is installed in the above location.

### install Django==1.7.5
`pip install Django==1.7.5` is enough to install Django. But for any reason if you failed to setup environment variables in your Windows operating system, then you could try the following command: `c:\Python27\Scripts\pip.exe install Django==1.7.5` and it works for me. In my case the python version is 2.7 and pip is installed in the above location. OR if you are in this `c:\Python27\Scripts` location already from the command window, then just type `pip install Django==1.7.5` in the command window.

> The above `SET` command only applies to the current window and the change is lost when the cmd window is closed. Use `SETX` command to set the environment variable, close and re-open the cmd terminal, and then run.

### Create a new project in Django 1.7.5
To create a new project in Django 1.7.5 use the following command: `django-admin startproject mysite`. Please don't try `django-admin.py startproject mysite`. This is not working in Django 1.7.5.