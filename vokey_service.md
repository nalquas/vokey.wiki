
The Vokey Service (`vokey_service`) is a program to be run in the background.
It does voice recognition and runs actions based on the recognized words.

The behaviour is defined by the config and the [profiles](Profiles.md) stored in
`~/.config/vokey`.

`vokey_service` interacts with [vokey_manager](vokey_manager.md) through signals and using
`/tmp/vokey`.

## Usage
```bash
vokey_service [--version]
```
Vokey Service has no launch parameters, except for `--version`, which will print
the version number.
