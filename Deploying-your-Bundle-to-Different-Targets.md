### Links and Resources
* [Databricks Asset Bundle Configuration](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/settings)

***

### Project Code

> databricks.yml

Adding the target for Test and Prod in the `databricks.yml` file.

Please replace the workspace URL and user_name as per your specific details.

```yml
test:
    mode: production
    workspace:
      host: your-workspace-url # replace with your Workspace URL
      # We explicitly specify /Workspace/Users/admin@pathfinder-analytics.net to make sure we only have a single copy.
      root_path: /Workspace/Shared/.bundle/${bundle.name}/${bundle.target}
    permissions:
      - user_name: your-user-name # update with your user name
        level: CAN_MANAGE
    run_as:
      user_name: your-user-name # update with your user name
```

```yml
  prod:
    mode: production
    workspace:
      host: your-workspace-url # replace with your Workspace URL
      # We explicitly specify /Workspace/Users/admin@pathfinder-analytics.net to make sure we only have a single copy.
      root_path: /Workspace/Shared/.bundle/${bundle.name}/${bundle.target}
    permissions:
      - user_name: your-user-name # update with your user name
        level: CAN_MANAGE
    run_as:
      user_name: your-user-name # update with your user name
``` 

### .databrickscfg Configuration File

Please add the configuration for the PROD workspace

```csv
[PROD]
host = your-databricks-host
token = your-databricks-pat
```

### Commands

Deploying to Test

```shell
databricks bundle deploy --target TEST
```

Deploying to Prod

```shell
databricks bundle deploy --target PROD
```

