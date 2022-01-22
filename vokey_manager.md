
The Vokey Manager (`vokey_manager`) is a configuration tool to allow for easier
configuration/interaction with [vokey_service](vokey_service.md) using a [graphical interface](Interface.md).

It allows you to configure [profiles](Profiles.md) (including [events](Events.md) and [actions](Actions.md)) and to
change Vokey's global settings.

`vokey_manager` interacts with [vokey_service](vokey_service.md) through signals and using
`/tmp/vokey`.

## Usage
```bash
vokey_manager [--version]
```
Vokey Manager has no launch parameters, except for `--version`, which will print
the version number.
