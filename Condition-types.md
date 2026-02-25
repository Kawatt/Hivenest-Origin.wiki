# Entity Condition Types

## Entity Storage Size

[Entity Condition Type](https://origins.readthedocs.io/en/latest/types/entity_condition_types/)

Compares the amount of entities stored in a power that uses the [Entity Storage (Power Type)](https://github.com/Kawatt/Hivenest-Origin/wiki/Power-Types#entity-storage) to a certain value.

Type ID: `hivenestkwt:entity_storage_size`

Field | Type | Default | Description
-- | -- | -- | --
storage | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) |   | The ID of the entity storage power.
comparison | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) |   | Determines how the amount of referenced entities in the specified power should be compared to the specified value.
compare_to | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) |   | The value at which the amount of referenced entities in the specified power will be compared to.


Examples

```json
{
    "type": "hivenestkwt:entity_storage_size",
    "storage": "example:beehive",
    "comparison": "<",
    "compare_to": 3
}
```

This example will check if the amount of entities stored in the `example:beehive` (`data/example/powers/beehive.json`) power is less than three.