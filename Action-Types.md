# Entity Action Types

## Remove From Entity Storage

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Removes an entity from the user's storage, spawning it in the world.

Type ID: `hivenestkwt:remove_from_entity_storage`

Field | Type | Default | Description
-- | -- | -- | --
storage | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) |  | The ID of the power to add the target entity into.
strategy | [Remove Strategy](https://github.com/Kawatt/Hivenest-Origin/wiki/Data-Types#remove-strategy) |  | Determines which entity from the 

Examples

```json
{
    "type": "hivenestkwt:entity_storage"
}
```

This example simply provides a storage. 

(add another example with actions)