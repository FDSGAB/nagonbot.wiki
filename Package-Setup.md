Since I had a very hard time trying to make a package that works (which still has many problems), I decided to record some processes and troubles that I found along the way. Basic information about how to setup your python package can be found here: https://packaging.python.org/en/latest/tutorials/packaging-projects/

# Python Packages


## setup.cfg
The basic structure of a setup.cfg file consists of the `[metadata]` and the `[options]` tag. In the `[metadata]` tag, you'll insert general information about you project like, it's name, version, author, description, license etc. On the other hand, the `[options]` tag is used to insert information that the setup.py file will use to install your package through a pip command, like, supported versions of python, install requirements etc.

The setup.cfg file for nagonbot can be seen bellow. Notice that you ***don't*** add simple quotations nor double quotations ('', "") like a string in Python.

```cfg
[metadata]
name  = nagonbot
version = 1.0.9
author = Gabriel Fioravante Di Sciascio (FDSGAB)
maintainer = Gabriel Fioravante Di Sciascio (FDSGAB)
description = Japanese Chatbot
long_description = file: README.md
license = LICENSE
license_content_type = text/markdown
long_description_content_type = text/markdown
url = https://github.com/FDSGAB/nagonbot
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
python_requires = >=3.8
include_package_data = True
install_requires = 
    numpy
    keras
    selenium
    pygame
    tensorflow


[options.packages.find]
exclude =
    tests*
    docs*
```
### More about `[metadata]`
```cfg
[metadata]
name  = nagonbot
version = 1.0.9
author = Gabriel Fioravante Di Sciascio (FDSGAB)
maintainer = Gabriel Fioravante Di Sciascio (FDSGAB)
description = Japanese Chatbot
long_description = file: README.md
license = LICENSE
license_content_type = text/markdown
long_description_content_type = text/markdown
url = https://github.com/FDSGAB/nagonbot
classifiers =
    Development Status :: 3 - Alpha
    Environment :: Console
    License :: OSI Approved :: MIT License
    Intended Audience :: End Users/Desktop
    Intended Audience :: Developers
    Programming Language :: Python :: 3
    Operating System :: Microsoft :: Windows
keywords = python, chatbot, japanese, nagon, bot, artificial intelligence, virtual assistant
```

Here's a small list of possible `[metadata]` tags and what kind of information goes on them:
- `name`: pretty straightforward. Put the name of your project here (just like the example below).
```cfg 
name = projectname
```
- `version`: here you should put the current version to be releasead of your program e.g. 1.0.0, 2.6.4 and so on. The conventions to label your versions can be found at (put link here of the norm). Follow the example below (N is a whole number non negative).
```cfg 
version = N.N.N
```
- `author`: write here the name of the author of the package. If it has multiple authors, you should probably separate the names with comma's. Look at the example below.
```cfg 
author = singleauthor
```
or
```cfg
author = multiple, authors, for, the, package
```
- `maintainer`: same as author but for the maintainers of the package. See below for examples. 
```cfg 
maintainer = singlmaintainer
```
or
```cfg
maintainer = multiple, maintainers, for, the, package
```
- `description`: in this field, add a brief description of your project. It'll be often showe just below your project's name. Example:
```cfg 
description = package that is/does something
```
- `long_description`: also pretty obvious. Here you should make a more detailed description of your project. So, you can use your project's README.md to make this description more in depth and appealing (to you may also write a srting like the other fields if you want. To use a file in the .cfg file write `file: filname.fileextension`. Example:
```cfg 
long_description = file: README.md
```
or
```cfg
long_description = write here a really long description of your project
```

***

### More about `[options]`
```cfg
[options]
packages = find:
python_requires = >=3.7, <4
include_package_data = True
install_requires =
    keras
    numpy
    selenium
```

Here's a small list of possible `[options]` tags and what kind of information goes on them:
- `packages`: (CHECK!!!) the packages label serves to identify which parts of your project are going to be part of the package. For this label, you may write the command `find:` for the package to be automatically identified (I believe that in order for this to work, your project should be well organized). I have no information about what else you can put in this label.
```cfg 
packages = find:
```
- `python_requires`: this label's purpose is to define which versions of Python support your package. Depending on some specific things, your package may not work on every Python distribution. Here you can use Python Comparison Operators like ==, >=, < and so on. I believe you can also use a comma to add a new restriction.
```cfg 
python_requires = >=3.8
```
- `include_package_data`: this label is used as a bolean to state wheter or not the package builder should include include in the package data files like .png, .csv, .wav and so on. I don't believe it's needed if you don't have any file of this kind in your project, however, if you have, it **MUST** be set to True.
```cfg 
include_package_data = True
```
- `install_requires`: here you should list all the libraries that your package is dependent on. I think that the Python Comparison Operators should also work here.
```cfg 
install_requires =
        numpy
        tensorflow
        pygame
```

***

### More about `[options.packages.find]`
```cfg
[options.packages.find]
exclude =
    tests*
    docs*
```

## setup.py

The setup.py file should be minimal, since all the configurations were declared in the setup.cfg and pyproject.toml files.
```python
from setuptools import setup

setup()
```

## MANIFEST.in

The MANIFEST.in file is used to tell the package builder which files (beside the .py ones) you want to be a part of the package. 
In the case of the nagonbot project, the MANIFEST.in file tells the package builder that the SpeechPatterns.csv, the LICENSE.md, the README.md and the requirements.txt files should go with the package (but I don't think my setup recognizes these files, so just the csv file is built inside the project.

## Manipulation of files inside a package

Unfortunately, the files inside the package cannot be accessed the same way you would normally do inside your project's folder. They need to be read in a special way.
This special way consists of using the importlib and io libraries.

As for now I don't understand fully how to manipulate these files. This is why I only put in the SpeechPatterns.csv file inside the package. I know that a .csv file can be read using the resources.open_text() function from the importlib.

