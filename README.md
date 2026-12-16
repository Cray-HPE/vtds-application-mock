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

This layer is not currently published on PyPI (see Known Issues), so
select it from GitHub:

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

## Known Issues

- **Not published on PyPI.** This layer is meant to be on PyPI like the
  other mock layers, but the release workflow (`build.yml`, triggered
  by `v*.*.*` tags) fails at the publish step with
  `invalid-publisher: valid token, but no corresponding publisher`
  (for example the run for tag `v0.0.5`). The `vtds-application-mock`
  project has no PyPI trusted publisher configured. To fix it, add a
  (pending) trusted publisher on PyPI for owner `Cray-HPE`, repository
  `vtds-application-mock`, workflow `build.yml` and environment `pypi`,
  then re-run the failed workflow or push a new release tag. No code
  change is needed. Once published, use `source_type: pypi` with
  `metadata.version: null`.
