# Entity Action Types

## Remove From Entity Storage

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Removes an entity from an user's [Entity Storage (Power Type)](https://github.com/Kawatt/Hivenest-Origin/wiki/Power-Types#entity-storage), spawning it in the world.

Type ID: `hivenestkwt:remove_from_entity_storage`

Field | Type | Default | Description
-- | -- | -- | --
`storage` | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) |  | The ID of the entity storage power to remove the entity from.
`strategy` | [Remove Strategy](https://github.com/Kawatt/Hivenest-Origin/wiki/Data-Types#remove-strategy) |  | Determines how to choose which entity of the storage is going to be removed.

Examples

```json
{
    "type": "hivenestkwt:remove_from_entity_storage",
    "storage": "example:beehive",
    "strategy": "first"
}
```

This example will spawn the first entity that was added to the entity storage power `example:beehive` (`data/example/powers/beehive.json`), removing it from the storage.

## Apply Sus Effect From Held Item

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Applies the effect that the held item would give if used to craft a suspicious stew. If the block of the item does not implement `SuspiciousStewIngredient`, it will fail.

Type ID: `hivenestkwt:apply_sus_effect_from_held_item`

Field | Type | Default | Description
-- | -- | -- | --
`equipment_slot` | [String](https://origins.readthedocs.io/en/latest/types/data_types/string/) |  | Determines which equipment slot to check for the item. Accepts `"mainhand"`, `"offhand"`, `"head"`, `"chest"`, `"legs"`, `"feet"`.

Examples

```json
{
    "type": "hivenestkwt:apply_sus_effect_from_held_item",
    "equipment_slot": "mainhand"
}
```

This example will give the entity the effect that would be applied by a suspicious stew crafted with said item.

# Bi-Entity Action Types

## Add To Entity Storage

[Bi-entity Action Type](https://origins.readthedocs.io/en/latest/types/bientity_action_types/)

Adds the target entity from the actor's [Entity Storage (Power Type)](https://github.com/Kawatt/Hivenest-Origin/wiki/Power-Types#entity-storage), despawning it from the world.

Type ID: `hivenestkwt:add_to_entity_storage`

Field | Type | Default | Description
-- | -- | -- | --
`storage` | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) |  | The ID of the entity storage power to add the target entity into.
`time_limit` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | *optional* | WIP 

Examples

```json
{
    "type": "hivenestkwt:add_to_entity_storage",
    "storage": "example:beehive"
}
```

This example will add the target entity to the actor's storage power `example:beehive` (`data/example/powers/beehive.json`).

## Anger Target

[Bi-entity Action Type](https://origins.readthedocs.io/en/latest/types/bientity_action_types/)

If the target entity implements Angerable, they will get angry at the actor.

Type ID: `hivenestkwt:anger_target`

Field | Type | Default | Description
-- | -- | -- | --
`time` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | 400 | For how long the target will be angry at the actor

Examples

```json
{
    "type": "hivenestkwt:anger_target"
}
```

This example will make the target(s) get angry at the actor.

## Copy Stack To

[Bi-entity Action Type](https://origins.readthedocs.io/en/latest/types/bientity_action_types/)

Moves a stack from one of the actor's slots to one of the target's slots. It does not remove the item from the actor.

Type ID: `hivenestkwt:copy_stack_to`

Field | Type | Default | Description
-- | -- | -- | --
`actor_slot` | [Item Slot](https://origins.readthedocs.io/en/latest/types/data_types/item_slot/) |  | Slot to take the stack from.
`target_slot` | [Item Slot](https://origins.readthedocs.io/en/latest/types/data_types/item_slot/) |  | Slot to insert the stack to.

This power has as many fields as [Replace Item](https://origins.readthedocs.io/en/latest/types/entity_action_types/replace_inventory/) that affect the item given to the target, but they remain untested, so WIP

Examples

```json
{
    "type": "hivenestkwt:copy_stack_to",
    "actor_slot": "weapon.mainhand",
    "target_slot": "armor.head"
}
```

This example will copy the actor's main-hand item stack into the target's head armor slot.

# Block Action Types

## Block Facing At

[Block Action Type](https://origins.readthedocs.io/en/latest/types/block_action_types/)

Executes a [Block Action Type](https://origins.readthedocs.io/en/latest/types/block_action_types/) at the block this block is looking at.

> [!NOTE]
> If the block doesn't have a `facing` property, this action will not execute. Make sure to use [Block State (Block Condition Type)](https://origins.readthedocs.io/en/latest/types/block_condition_types/block_state/).

Type ID: `hivenestkwt:block_facing_at`

Field | Type | Default | Description
-- | -- | -- | --
block_action | [Block Action Type](https://origins.readthedocs.io/en/latest/types/block_action_types/) |   | The action to execute at the block the original block is looking at.
distance | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | 1 | How far away from the original block should the action be executed. Negative values are allowed.

Examples

```json
{
    "type": "hivenestkwt:block_facing_at",
    "distance": 2,
    "block_action": {
        "type": "apoli:set_block",
        "block": "minecraft:gold_block"
    }
}
```

This example will place a gold block two blocks in the direction the origin block is looking at.

## Spawn All Entities From Beehive

[Block Action Type](https://origins.readthedocs.io/en/latest/types/block_action_types/)

When executed on a beehive or bee nest, it forces it to spawn all entities inside it.

Type ID: `hivenestkwt:spawn_all_entities_from_beehive`

Field | Type | Default | Description
-- | -- | -- | --
`entity_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | *optional* | The entity action to execute on the spawned entities.
`cannot_enter_hive_ticks` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | 400 | If the entity is a bee, the amount of ticks until it can enter a beehive again.

Examples

```json
{
    "type": "hivenestkwt:spawn_all_entities_from_beehive"
}
```

This example will spawn all entities from the block.

