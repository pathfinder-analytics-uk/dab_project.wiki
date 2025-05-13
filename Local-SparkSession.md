### Links and Resources
* [PySpark Dependencies](https://spark.apache.org/docs/latest/api/python/getting_started/install.html#dependencies)
* [Databricks Runtime Releases](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/)

***

### Project Files

> ## scratch/spark.py

```python
try:
    from databricks.connect import DatabricksSession
    spark = DatabricksSession.builder.getOrCreate()
    print("Using DatabricksSession.")
except ImportError:
    try:
        from pyspark.sql import SparkSession
        spark = SparkSession.builder.getOrCreate()
        print("Using SparkSession.")
    except ImportError:
        raise ImportError("Neither DatabricksSession nor SparkSession could be imported.")
```

> ## requirements-pyspark.txt
```text
pyspark==3.5.0
py4j==0.10.9.7
pandas==1.5.3
pyarrow==14.0.1
numpy==1.23.5
grpcio==1.60.0
grpcio-status==1.60.0
googleapis-common-protos==1.63.2
```

### Commands

#### Deactivating the current Virtual Environment

```shell
deactivate
```

#### Creating a Virtual Environment

The below commands create a virtual environment.

MacOS/Linux
```zsh
python3.11 -m venv .venv_pyspark
```

Windows
```commandprompt
py -3.11 -m venv .venv_pyspark
```

#### Activating a Virtual Environment

The below commands activates a virtual environment.

MacOS/Linux
```zsh
source .venv_pyspark/bin/activate
```

Windows
```commandprompt
.venv_pyspark\Scripts\activate
```
#### Installing Python Dependencies

```shell
pip install -r requirements-pyspark.txt
```