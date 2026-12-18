# spawn_entry

[<-Back-to:World](database-world)

**The `spawn_entry` table**

Lists the entries a single creature or gameobject spawn point can spawn as, each with a relative weight. It works like [creature_template_model](creature_template_model), which lists the displays of a template, but it is keyed by the spawn, not by the template. The spawn is named by `spawnType` and `spawnId`, as in [spawn_group](spawn_group).

A spawn with rows here rolls among them every time it spawns or respawns. The rows are the spawn's **whole** roll, so its own [creature.id](creature#id) / [gameobject.id](gameobject#id) has to be one of them: if it is missing, the spawn never appears as that entry and the server logs an error at startup. A spawn with no rows here always uses its own `id`.

There is no limit on the number of entries.

If the spawn belongs to a [spawn group](spawn_group) that has rows in [spawn_group_entry](spawn_group_entry), the group sets the entry and the rows here are ignored.

**Table Structure**

| Field                           | Type    | Attributes | Key | Null | Default | Extra | Comment                                              |
| ------------------------------- | ------- | ---------- | --- | ---- | ------- | ----- | ---------------------------------------------------- |
| [spawnType](#spawntype)         | TINYINT | UNSIGNED   | PRI | NO   |         |       | 0 = creature, 1 = gameobject                         |
| [spawnId](#spawnid)             | INT     | UNSIGNED   | PRI | NO   |         |       | creature.guid or gameobject.guid                     |
| [Idx](#idx)                     | TINYINT | UNSIGNED   | PRI | NO   | 0       |       |                                                      |
| [entry](#entry)                 | INT     | UNSIGNED   |     | NO   |         |       | creature_template.entry or gameobject_template.entry |
| [Probability](#probability)     | FLOAT   |            |     | NO   | 1       |       | Relative weight; all 0 means equal odds              |
| [VerifiedBuild](#verifiedbuild) | INT     |            |     | YES  | NULL    |       |                                                      |

The triple (`spawnType`, `spawnId`, `entry`) is unique: an entry can be listed only once per spawn.

**Description of the fields**

### spawnType

The type of the spawn this row belongs to:

| Value | Type       |
| ----- | ---------- |
| 0     | Creature   |
| 1     | Gameobject |

### spawnId

The spawn this row belongs to. See [creature.guid](creature#guid) for `spawnType` 0 and [gameobject.guid](gameobject#guid) for `spawnType` 1.

### Idx

Position of the row in the spawn's list, starting at 0. It only orders the rows; it has no effect on the odds. By convention the spawn's own `id` is at `Idx` 0.

### entry

A template the spawn can appear as. See [creature_template.entry](creature_template#entry) for a creature spawn and [gameobject_template.entry](gameobject_template#entry) for a gameobject spawn.

For a creature spawn, the entry must exist and must not be a difficulty entry of another template (`difficulty_entry_1` to `difficulty_entry_3`). The equipment set of the spawn ([creature.equipment_id](creature#equipment_id)) should exist for every listed entry.

For a gameobject spawn, the entry must exist and have a valid display. Transports cannot change entry.

A gameobject cannot change entry in place, because the entry is part of its GUID. When a gameobject spawn with rows here respawns, the old object is removed and a new one is created on the same spawn point, the way pooled gameobjects already behave.

### Probability

The relative weight of this entry. The chance of an entry is its weight divided by the sum of the weights of all rows of the spawn, so the values do not have to add up to 1 or 100.

- Three rows with weights `1`, `1`, `1` each have a 1 in 3 chance.
- Two rows with weights `3` and `1` have a 75% and a 25% chance.
- If every row of a spawn has weight `0`, all its entries have equal odds.

Negative values are not allowed.

### VerifiedBuild

The client build of the sniff in which this entry was seen on this spawn point.

- `NULL` or `0`: this entry was not confirmed by a sniff on this spawn point.
- Above `0`: the client build that showed it.
