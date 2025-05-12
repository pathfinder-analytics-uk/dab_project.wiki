### Links and Resources
* [Building and Distributing Packages with Setuptools](https://setuptools.pypa.io/en/latest/userguide/)

***

### Commands
#### Install setuptools and wheel in your virtual environment

```shell
pip install setuptools wheel
```

#### Building a wheel

MacOS/Linux
```shell
python3 setup.py bdist_wheel
```
Windows
```shell
python setup.py bdist_wheel
```

#### Installing the wheel
```python
pip install dist/*.whl
```

### Project Files
> ## setup.py

```python
from setuptools import setup, find_packages

setup(
    name="dab_project",
    version="0.0.1",
    description="This contains the code in the ./src directory of the project",
    author="Your Name",
    packages=find_packages(where="./src"),
    package_dir={"":"./src"},
    install_requires=["setuptools"]
)
```

> ## scratch/module_imports.py
```python
import sys
import os

sys.path.append(os.getcwd())

from citibike.citibike_utils import *
```