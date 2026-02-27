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

Examples:

```json
{
    "type": "hivenestkwt:entity_storage_size",
    "storage": "example:beehive",
    "comparison": "<",
    "compare_to": 3
}
```

This example will check if the amount of entities stored in the `example:beehive` (`data/example/powers/beehive.json`) power is less than three.

# Block Conditions

## Is Beehive

[Block Condition Type](https://origins.readthedocs.io/en/latest/types/block_condition_types/)

Checks if this block is a block entity that extends `BeehiveBlockEntity`

Type ID: `hivenestkwt:is_beehive`

No fields.

Examples:

```json
{
    "type": "hivenestkwt:is_beehive"
}
```

## Facing At Block

[Block Condition Type](https://origins.readthedocs.io/en/latest/types/block_condition_types/)

Checks if the block in the direction this block is looking at fulfills a specified condition.

> [!NOTE]
> If the block doesn't have a `facing` property, this condition will always return `false`. Make sure to use [Block State (Block Condition Type)](https://origins.readthedocs.io/en/latest/types/block_condition_types/block_state/).

Type ID: `hivenestkwt:facing_at_block`

Field | Type | Default | Description
-- | -- | -- | --
block_condition | [Block Condition Type](https://origins.readthedocs.io/en/latest/types/block_condition_types/) |   | The condition that needs to be fulfilled in the block the original block is looking at.
distance | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | 1 | How far away from the original block should the condition be checked. Negative values are allowed.

Examples

```json
{
    "type": "hivenestkwt:facing_at_block",
    "block_condition": {
        "type": "apoli:movement_blocking",
        "inverted": true
    }
}
```

This example will check if the block the original block is looking at is a non-movement blocking block.

# Item conditions

## Is Helmet

[Item Condition Type](https://origins.readthedocs.io/en/latest/types/item_condition_types/)

Checks if the item can be equipped in the head slot normally.

Type ID: `hivenestkwt:is_helmet`

No fields.

Examples

```json
{
    "type": "hivenestkwt:is_helmet"
}
```

## Is Tool

[Item Condition Type](https://origins.readthedocs.io/en/latest/types/item_condition_types/)

Checks if the item extends `ToolItem`.

Type ID: `hivenestkwt:is_tool`

No fields.

Examples

```json
{
    "type": "hivenestkwt:is_tool"
}
```

## Is Suspicious Ingredient

[Item Condition Type](https://origins.readthedocs.io/en/latest/types/item_condition_types/)

Checks if the item's block implements `SuspiciousStewIngredient`.

Type ID: `hivenestkwt:is_suspicious_ingredient`

No fields.

Examples

```json
{
    "type": "hivenestkwt:is_suspicious_ingredient"
}
```