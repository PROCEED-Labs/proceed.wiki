Both, the MS and the Engine have a `config_default.json` file in its repo. It contains all configurable key with its default values. 

It is **not** intended to be changed by the user! Instead, **create** a new `config.json` (**or copy and rename** the `config_default.json`) and change all config values in here. This file is on `.gitignore` and will **not** be uploaded to the git repo.

> For information about {*appDataFolder*} see [here](PROCEED-MS-Storage).

Places for the `config.json`:
- Engine Dev Mode: `/src/engine/native/node/native-config/src/`
- Engine Build Version: new file next to `native.js`
- MS Dev Mode: `{appDataFolder}/proceed-management-system/development/Config/config.json`
- MS Build Version: `{appDataFolder}/proceed-management-system/Config/config.json`
- Built-in Engine in MS Dev Mode: `{appDataFolder}/proceed-management-system/development/Engine/config.json`
- Built-in Engine MS Build Version: `{appDataFolder}/proceed-management-system/Engine/config.json`