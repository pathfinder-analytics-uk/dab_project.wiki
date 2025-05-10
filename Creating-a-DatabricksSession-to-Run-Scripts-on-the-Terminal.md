### Links and Resources
* [Advanced Usage of Databricks Connect](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/advanced)

***

### Commands

This command runs the temp.py script

MacOS/Linux
```shell
python scripts/temp.py
```

Windows
```shell
python scripts/temp.py
```

### Project Code

#### Adding the cluster_id key in the configuration file

>.databrickscfg

```text
[DEFAULT]
host = your-databricks-host
token = your-databricks-pat
cluster_id = your-cluster-id
```

#### Creating a Databricks Session

>scripts/temp.py

The below code snippet create a Databricks Session.

```python
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.getOrCreate()
```

We can provide a cluster id in the DatabricksSession
```python
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.remote(cluster_id = "insert cluster_id here").getOrCreate()
```