# vtds-application-mock

A mock Application Layer implementation for the Virtual Test Development
System (vTDS).

## Description

This layer does no real work. It exists so that the vTDS core and the
other layers can be exercised, tested and demonstrated without deploying
any application. It is typically combined with the mock Provider,
Platform and Cluster layers to form an all-mock stack (see
`vtds-mock.yaml` in
[vtds-configs](https://github.com/Cray-HPE/vtds-configs)).

Each lifecycle operation only prints a message and returns:

| Operation  | Output                              |
|------------|-------------------------------------|
| `prepare`  | `Preparing vtds-application-mock`   |
| `validate` | `Validating vtds-application-mock`  |
| `deploy`   | `Deploying vtds-application-mock`   |
| `remove`   | `Removing vtds-application-mock`    |

These are the messages shown in the example output of the vtds-core
README.

## Configuration

The layer's base configuration is:

```yaml
application:
  nodes: {}
```

No settings are read from it.

## Using the layer

The layer requires Python 3.10 or later. Select it as the Application
Layer in your vTDS core configuration.

From PyPI:

```yaml
core:
  layers:
    application:
      package: vtds-application-mock
      module: vtds_application_mock
      source_type: pypi
      metadata:
        version: null    # null means the latest release
```

From GitHub:

```yaml
core:
  layers:
    application:
      package: vtds-application-mock
      module: vtds_application_mock
      source_type: git
      metadata:
        url: "git@github.com:Cray-HPE/vtds-application-mock.git"
        version: null    # null means the main branch
```
