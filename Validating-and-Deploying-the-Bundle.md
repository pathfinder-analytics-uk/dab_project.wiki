### Links and Resources
* [Databricks Asset Bundle Configuration](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/settings)

***

### Commands

#### Validating

The below command validates the bundle.

```shell
databricks configure --host [enter your workspace url] --profile DEFAULT
``` 

#### Deploying
The below command deploys the bundle to the default target

```shell
databricks bundle deploy
``` 

The below command deploys the bundle to the TEST profile

```shell
databricks bundle deploy -t prod
``` 

### Project Files

Create a directory called `notebooks`

> notebooks/notebook_1.ipynb

```python
print("This is a notebook")
```