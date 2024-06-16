# Application settings

All the configuration options in hell snake is accessible through the interface it self.

__NB: Currently settings changes are not saved automatically. To save changes to key bindings, loadouts etc. Go to Files -> Settings -> Save settings__

## System settings
To configure hell snake to your needs go to **Files** -> **Settings** -> **Edit settings**

### Key Bindings - Stratagem Bindings
Here you can change the keys used in hell divers to call down stratagems

__These should match your in game settings exactly__

### Key Bindings - Global arm bindings
You can define a key which allows you to arm and disarm the macro execution. __This is default off__.

You can us any of the valid input keys and switch between the two supported modes:

- "**toggle**" Which toggles between armed and disarmed with each press
- "**push**" Which arms the macros while the key is pressed down and disarmed when released

### Executor Settings
Change the selected executor to one of the supported emulators:

| Executor            | Windows | Linux | Mac OS | Notes                        |
|---------------------|:---------:|:-------:|:--------:|------------------------------|
| Pynput              | ?       | O    | ?      |                              |
| pyautogui           | ?       | O   | ?      |                              |
| Xdotool             | X       | O    | X      |                              |
| Arduino passthrough | O      | O    | ?      | Requires additional hardware |


- O Confirmed to work
- X Not supported
- ? Unconfirmed


Each executor has their own settings to further customize them.
Common among most executors are the trigger delays and stratagem delays

**Trigger delay** Is the delay between holding the 'Open stratagem list' key and starting to activate the stratagems in milliseconds using:

__E.g.: 100ms delay with 30ms of jitter, meaning a delay between 100ms and 130ms__

You can also change the delay that is used between each stratagems key press in milliseconds using:

__E.g.: 30ms delay with 20ms of jitter, meaning a delay between 30ms and 50ms__