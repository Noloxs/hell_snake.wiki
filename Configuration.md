# Application settings

All the configuration options in hell snake is accessible through the interface it self.
To configure Hell Snake go to **Files** -> **Settings** -> **Edit settings**

__NB: Currently settings changes are not saved automatically. To save changes to key bindings, loadouts etc. Go to Files -> Settings -> Save settings__

## Key Bindings

**Stratagem Bindings**
Here you can change the keys used in hell divers to call down stratagems

__These should match your in game settings exactly__

**Global arm bindings**
You can define a key which allows you to arm and disarm the macro execution. __This is default off__.

You can us any of the valid input keys and switch between the two supported modes:

- "**toggle**" Which toggles between armed and disarmed with each press
- "**push**" Which arms the macros while the key is pressed down and disarmed when released

**Loadout browsing**
These keys allows you to browse back and forward through your different loadouts while Hell Snake is unarmed.
This is particular handy when you find yourself surrounded on a hostile planet with the wrong loadout selected.

## Executor Settings
Change the selected executor to one of the supported emulators:

| Executor            | Windows | Linux | Mac OS | Notes                        |
|---------------------|:---------:|:-------:|:--------:|------------------------------|
| [pynput](https://github.com/Noloxs/hell_snake/wiki/Executors#pynpyt)              | ?       | O    | ?      |                              |
| [pyautogui](https://github.com/Noloxs/hell_snake/wiki/Executors#pyautogui)           | ?       | O   | ?      |                              |
| [xdotool](https://github.com/Noloxs/hell_snake/wiki/Executors#xdotool)             | X       | O    | X      |                              |
| [Arduino passthrough](https://github.com/Noloxs/hell_snake/wiki/Executors#arduino-passthrough) | O      | O    | ?      | 
|
| [Pico passthrough](|
| [Arduino passthrough](https://github.com/Noloxs/hell_snake/wiki/Executors#arduino-passthrough) | ?      | O    | ?      | ) | O      | O    | ?      | 
Requires additional hardware |

- O Confirmed to work
- X Not supported
- ? Unconfirmed

Each executor has their own settings to further customize them.
Common among most executors are the trigger delays and stratagem delays

**Trigger delay** Is the delay between holding the 'Open stratagem list' key and starting to activate the stratagems in milliseconds using:

__E.g.: 100ms delay with 30ms of jitter, meaning a delay between 100ms and 130ms__

You can also change the delay that is used between each stratagems key press in milliseconds using:

__E.g.: 30ms delay with 20ms of jitter, meaning a delay between 30ms and 50ms__

## View settings

Currently there is only one view framework implemented (PYQT5)

Here you can set whether or not it should be ´Always on top´