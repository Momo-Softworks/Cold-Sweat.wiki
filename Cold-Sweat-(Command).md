This page is an explanation of the functionality of the `/coldsweat` command, which is used for managing Cold Sweat's configuration. <br>
For managing the temperature of entities, see [`/temperature`](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Temperature-(Command)).


## `reload`

#### `/coldsweat reload`
Reloads Cold Sweat's config files from disk, applying any changes made to them without restarting the game or server. This includes TOML configs, JSON configs (in the config folder), and KubeJS configs. 

Note that this does *not* include datapacks, as Minecraft does not have a mechanism for reloading datapacks during a live session.  


## `dumpconfigs`

#### `/coldsweat dumpconfigs`
Writes all of Cold Sweat's currently loaded settings to `config/coldsweat/dump`, replacing any previous dump. Simple values are written to `config_settings.txt`, while lists and other complex settings are written as JSON files in the `settings` folder.
