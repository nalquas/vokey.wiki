
The Vokey Manager (`vokey_manager`) is a configuration tool to allow for easier
configuration/interaction with [vokey_service](vokey_service) using a [graphical interface](Interface).

It allows you to configure [profiles](Profiles) (including [events](Events) and [actions](Actions)) and to
change Vokey's global settings.

`vokey_manager` interacts with [vokey_service](vokey_service) through signals and using
`/tmp/vokey`.

## Usage
```bash
vokey_manager [--version]
```
Vokey Manager has no launch parameters, except for `--version`, which will print
the version number.
