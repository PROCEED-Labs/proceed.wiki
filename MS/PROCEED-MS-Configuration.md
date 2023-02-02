The way of setting configurations is the same as in the Engine: in the source code there is a file `config_default.json` that constains all default values. The user should not change these, but instead create its own `config.json` file.

This file can be created/found in the _PROCEED MS App Folder_ of the operating system: [see here](MS/PROCEED-MS-Storage-Structure-and-Data).

The MS contains a PROCEED Engine that can be started in the MS. This Engine can also be configured ([see here](MS/PROCEED-MS-Storage-Structure-and-Data)). For configuration values [see here](Engine/Universal/Machine/Configuration-Keys-and-Internal-Keys)


## Config values

__TODO: Look into code__

| Config Key | Default Value | Type | Explanation|
| --- | --- | --- | --- |
| **TODO** `name` | `null` | String | An identifier for the engine/machine, used to register the engine under the PROCEED mDNS service type: `{name}._proceed._tcp`, If not given the OS hostname value will be used. Alias: `machine.name` |