Since I had a very hard time trying to make a package that works (which still has many problems), I decided to record some processes and troubles that I found along the way.

# Python Packages


## setup.cfg
The basic structure of a setup.cfg file consists of the `[metadata]` and the `[options]` tag. In the `[metadata]` tag, you'll insert general information about you project like, it's name, version, author, description, license etc. On the other hand, the `[options]` tag is used to insert information that the setup.py file will use to install your package through a pip command, like, supported versions of python, install requirements etc.

The setup.cfg file for nagonbot can be seen bellow. Notice that you ***don't*** add simple quotations nor double quotations ('', "") like a string in Python.

```cfg
[metadata]
name  = nagonbot
version = 1.0.0
author = Gabriel Fioravante Di Sciascio (FDSGAB)
maintainer = Gabriel Fioravante Di Sciascio (FDSGAB)
description = Japanese Chatbot
long_description = file: README.md
license = LICENSE.txt
license_content_type = text/markdown
long_description_content_type = text/markdown
url = https://github.com/FDSGAB/nagonbot
python_requires = >=3.7
classifiers =
    Development Status :: 3 - Alpha
    Environment :: Console
    License :: OSI Approved :: MIT License
    Intended Audience :: End Users/Desktop
    Intended Audience :: Developers
    Programming Language :: Python :: 3
    Operating System :: Microsoft :: Windows
keywords = python, chatbot, japanese, nagon, bot, artificial intelligence, virtual assistant


[options]
packages = find:
python_requires = >=3.7, <4
include_package_data = True
install_requires =
    keras
    numpy
    selenium
```
### More about `[metadata]`

Here's a small list of possible tags and what kind of information goes on them:
- `name`: pretty straightforward. Put the name of your project here (just like the example below)
```cfg 
name = projectname
```



### More about `[options]`


## setup.py

