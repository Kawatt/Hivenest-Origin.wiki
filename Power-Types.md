# Entity Storage

[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Provides a storage for entities similar to a beehive. Entities are ordered by insertion.

> [!NOTE]
> In the context of this power type, the 'actor' will be the entity that has the power while the 'target' will be the entities within the set.

> [!WARNING]
> warning about entity stopping existing for further bientity actions. (Try to execute at the start of next tick?)  
> Furthermore, the entity released will have a different UUID from the stored one. Not all of the entity's information will be saved, like scoreboards (what about powers?).

Type ID: `hivenestkwt:entity_storage`

Field | Type | Default | Description
-- | -- | -- | --
action_on_add | [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | *optional* | If specified, this bi-entity action will be executed on either or both the 'actor' and the 'target' upon the 'target' being added to the storage.
action_on_remove | [Bi-entity Action](https://origins.readthedocs.io/en/latest/types/bientity_action_types/) | *optional* | If specified, this bi-entity action will be executed on either or both the 'actor' and the 'target' upon the 'target' being removed from the storage.

Examples:

```json
{
    "type": "hivenestkwt:entity_storage",
    "action_on_add": {
        "type": "apoli:actor_action",
        "action": {
            "type": "apoli:play_sound",
            "sound": "minecraft:block.beehive.enter"
        }
    },
    "action_on_remove": {
        "type": "apoli:actor_action",
        "action": {
            "type": "apoli:play_sound",
            "sound": "minecraft:block.beehive.exit"
        }
    }
}
```

This example provides a storage. It will play the sound `minecraft:block.beehive.enter` when an entity is added to it and a `minecraft:block.beehive.exit` sound when an entity is removed from it.

# Bee Friend

[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Prevents bees from getting angry at the power holder.

Type ID: `hivenestkwt:bee_friend`

No fields.

Examples:

```json
{
    "type": "hivenestkwt:bee_friend"
}
```