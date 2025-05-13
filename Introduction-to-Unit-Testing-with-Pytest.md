### Links and Resources
* [Pytest Documentation](https://docs.pytest.org/en/stable/)

***
### Project Code

> ## tests/test_demo.py

```python
def test_example():
    assert 1==1
```

### Commands

#### Activating the Virtual Environment

The below commands activates a virtual environment.

MacOS/Linux
```zsh
source .venv_pyspark/bin/activate
```

Windows
```commandprompt
.venv_pyspark\Scripts\activate
```

#### Installing Pytest (activate the venv_pyspark environment)

The below commands create a virtual environment.

MacOS/Linux
```zsh
pip install pytest
```

#### Running tests
```shell
pytest
```