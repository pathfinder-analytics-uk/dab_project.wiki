### Links and Resources
* [Installing Databricks Connect for Python](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/install)

***

### Commands

#### Creating a Virtual Environment

The below commands create a virtual environment.

MacOS/Linux
```zsh
python3.11 -m venv .venv_dbc
```

Windows
```commandprompt
py -3.11 -m venv .venv_dbc
```

#### Activating a Virtual Environment

The below commands activates a virtual environment.

MacOS/Linux
```zsh
source .venv_dbc/bin/activate
```

Windows
```commandprompt
.venv_dbc\Scripts\activate
```

#### Installing Databricks Connect

The below commands activates a virtual environment.

Install the same version as your remote Databricks Runtime.

MacOS/Linux
```zsh
pip install databricks-connect==15.4
```

#### Deactivating a Virtual Environment
```zsh
deactivate
```

### Project Code

>notebooks/notebook_2.ipynb

```python
spark.sql("SELECT 1")
```

>scripts/temp.py

```python
spark.sql("SELECT 1").show()
```
