# event_script_names

[<-Back-to:World](database-world)

This table binds an event ID to a C++ `EventScript`. Use `SmartEventTrigger` to run [SmartAI](smart_scripts) rows for the event.

| Field | Type | Attributes | Key | Null |
| ----- | ---- | ---------- | --- | ---- |
| [Id](#id) | INT | UNSIGNED | PRI | NO |
| [ScriptName](#scriptname) | VARCHAR(64) | | | NO |

### Id

The event ID fired by a gameobject, a spell with `SPELL_EFFECT_SEND_EVENT`, or a taxi path node. For SmartAI, this is also the `entryorguid` of the rows with `source_type` 3.

### ScriptName

The name of a registered `EventScript`. Set it to `SmartEventTrigger` for SmartAI, and add at least one `smart_scripts` row with `event_type` 87.

For example, event 5759 uses the following binding:

```sql
INSERT INTO `event_script_names` (`Id`, `ScriptName`) VALUES
(5759, 'SmartEventTrigger');
```

The legacy [event_scripts](scripts) table continues to work. If the same event has entries in both tables, both scripts run and the server logs an error. When converting an event, remove its old `event_scripts` rows to avoid running it twice.

Script names are loaded at startup; restart the worldserver after changing this table. A `.reload` is not sufficient.
