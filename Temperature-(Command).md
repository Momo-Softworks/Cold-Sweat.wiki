This page is an explanation of the functionality and parameters of the `/temperature` command. <br>
This command can also be used with the alias `/temp`.

> **Note:** <br>
If any of the targeted entities do not have [temperature traits](https://mikul.gitbook.io/cold-sweat/attributes), the command will fail with the message: *"The selector includes entities that do not have temperature"*. Ensure all targets are a player, chameleon, or other temperature-enabled entity.


## `get`

Used for viewing the temperature of entities.

#### `/temperature get <entities>`
Prints the body temperature for each of the targeted entities.

#### `/temperature get <entities> <trait>`
Prints the value of the specified [temperature trait][trait] for each of the targeted entities.

#### `/temperature get <x, y, z> [dimension]`
Prints the ambient temperature at the provided location. If no dimension is given, the sender's current dimension is used.


## `set`

Used for setting the body temperature of entities.

#### `/temperature set <entities> <amount>`
Sets the target entities' body temperature to the given value, between -150 and 150.


## `add`

Used for changing the body temperature of entities.

#### `/temperature add <entities> <amount>`
Adds the given value to the target entities' body temperature.


## `debug`

Used for debug purposes to break down how an entity's temperature is calculated

#### `/temperature debug <entity> <trait>`

Prints the temperature modifiers and attribute modifiers that are currently acting on the specified [temperature trait][trait] for the given entity. <br>
*Note that this command only accepts one entity for its selector.*


## `attribute`

#### `/temp attribute <entities> <add_value/add_multiplied_base/add_multiplied_total> <trait> <amount> [permanent]`
Applies an [attribute modifier](https://minecraft.wiki/w/Attribute#Modifiers) to the specified [temperature trait][trait] for the targeted entities.
- [permanent] (true/false): If true, the attribute modifier will persist if the player dies.

#### `/temp attribute <entities> set <trait> <amount> [permanent]`
Locks the entities' specified temperature trait to the given value, ignoring temperature modifiers.

#### `/temp attribute <entities> clear [trait]`
Clears all temperature-related attribute modifiers from the entity. If a trait is given, only modifiers for that trait are cleared.


## `modifier`

Used for adding or removing temperature modifiers directly.

#### `/temp modifier add <entities> <trait> <modifier> [infinite/<duration>] [tickRate] [nbt] [mode] [order] [match] [max]`
Adds the specified temperature modifier to the given [temperature trait][trait] for the targeted entities.
- [infinite/duration]: How long the modifier lasts, in ticks. If `infinite`, the modifier never expires.
- [tickRate]: How often the modifier updates, in ticks.
- [nbt]: Extra data to apply to the modifier.
- [mode] (add_before/add_after/replace) and [order] (first/last): Where the modifier is placed relative to existing modifiers that match [match].
- [max]: The maximum number of this modifier that can be present on the entity.

#### `/temp modifier remove <entities> <trait> <modifier> [count]`
Removes the specified temperature modifier from the given trait. If a count is given, only that many instances are removed.


## `/coldsweat`

A separate command used for managing Cold Sweat's configuration.

#### `/coldsweat reload`
Reloads Cold Sweat's config files.

#### `/coldsweat dumpconfigs`
Writes all of Cold Sweat's currently loaded settings to `config/coldsweat/dump`.

[trait]: https://mikul.gitbook.io/cold-sweat/attributes
