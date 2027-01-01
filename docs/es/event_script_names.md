# event_script_names

[<-Volver a:World](database-world)

Esta tabla vincula un ID de evento a un `EventScript` de C++. Usa `SmartEventTrigger` para ejecutar filas de [SmartAI](smart_scripts) para el evento.

| Campo | Tipo | Atributos | Clave | Nulo |
| ----- | ---- | --------- | ----- | ---- |
| [Id](#id) | INT | UNSIGNED | PRI | NO |
| [ScriptName](#scriptname) | VARCHAR(64) | | | NO |

### Id

El ID del evento activado por un gameobject, un hechizo con `SPELL_EFFECT_SEND_EVENT` o un nodo de ruta de taxi. Para SmartAI, también es el `entryorguid` de las filas con `source_type` 3.

### ScriptName

El nombre de un `EventScript` registrado. Usa `SmartEventTrigger` para SmartAI y añade al menos una fila de `smart_scripts` con `event_type` 87.

Por ejemplo, el evento 5759 usa esta vinculación:

```sql
INSERT INTO `event_script_names` (`Id`, `ScriptName`) VALUES
(5759, 'SmartEventTrigger');
```

La tabla anterior [event_scripts](scripts) sigue funcionando. Si el mismo evento tiene entradas en ambas tablas, se ejecutan ambos scripts y el servidor registra un error. Al convertir un evento, elimina sus filas antiguas de `event_scripts` para evitar ejecutarlo dos veces.

Los nombres de scripts se cargan al iniciar; reinicia el worldserver después de cambiar esta tabla. Un `.reload` no es suficiente.
