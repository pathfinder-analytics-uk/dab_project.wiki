### Links and Resources
* [pytest-cov Documentation](https://pytest-cov.readthedocs.io/en/latest/)

***
### Project Code

> ## .coveragerc

```text
[run]
omit =
    # any files or globs you want to exclude
    src/dab_project/*.py
    src/__init__.py
    src/*/__init__.py
```


### Commands

#### Installing pytest-cov

Install it in the target environments (.venv_pyspark and .venv_dbc)
```shell
pip install pytest-cov
```

#### Runs your tests with coverage measurement on the src directory and displays the coverage report in the terminal
```shell
pytest --cov=src --cov-report=term
```

#### Displays the coverage report in html format
```shell
pytest --cov=src --cov-report=html
```

#### Opens the html coverage report in your browser
```shell
open htmlcov/index.html
```
