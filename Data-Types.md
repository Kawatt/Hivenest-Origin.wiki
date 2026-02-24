# Remove Strategy

[String](https://origins.readthedocs.io/en/latest/types/data_types/string/) that defines which entity is to be removed from a storage. Only used in the [Remove From Entity Storage](Action Types#Entity Action Types#Remove From Entity Storage) (Entity Action Type).

Value | Description
-- | --
`first` | Returns the first entity of the storage.
`last` | Returns the last entity of the storage.
`random` | Returns a random entity of the storage.
`index` | Returns the entity at the `"index"` field position of the storage. NOT IMPLEMENTED YET