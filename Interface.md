
The main interface of Vokey Manager is seperated into three different tabs.

## Monitor
![Screenshot of the monitor tab](media/interface_tab_monitor_empty.png)
The monitor tab is your window into Vokey's current activity.

In the bottom-right, you can start (or restart) `vokey_service`, which is the
speech recognition part of Vokey.

In the middle, you can see the output/log of `vokey_service`. It is refreshed
every few seconds, but if you want to manually refresh, you can do so in the
bottom left.

You can also choose which voice recognition profile `vokey_service` should be
using at this time using the selector in the bottom-left. If `vokey_service`
isn't currently running, this is greyed out. You can also toggle whether
`vokey_service` should be listening here.

If you want to kill `vokey_service` at any time, you can do so using
`File->Kill vokey_service`.

## Configuration
![Screenshot of the configuration tab](media/interface_tab_configuration.png)
The configuration tab allows you to create and edit your own voice recognition
profiles.

In the top, you can select which profile you want to edit.
The first button opens Vokey's configuration folder in your file manager.
The second one reloads the profile list.
To create a new profile, press the "+" button on the right, enter a name and
confirm.

The middle is seperated into three sections:
- The left panel shows a list of the events contained in this profile. You can
reorder them using the arrows below, duplicate the selected entry,
add a new one or remove one.
- The center panel allows you to configure the selected event. You can set the
title and description of this event, edit the list of voice commands that
activate this event, and manage the list of actions that will be executed when
this event is activated.
- The right panel allows you to configure the selected action. You can set the
title, the action type as well as the parameter used by the action type.

In the bottom, you can save or discard any changes you made to the currently
selected event.

## Global Settings
![Screenshot of the global settings tab](media/interface_tab_globalsettings.png)
The global settings tab allows you to set some general (profile-independent)
settings of `vokey_service`. For example, you can choose the default profile to
load on startup here.

To save your changes, press "Save" in the bottom-right. Alternatively, press
"Discard".

If you want to reset your settings at any time, press the "Defaults" button in
the bottom-left, then press "Save".
