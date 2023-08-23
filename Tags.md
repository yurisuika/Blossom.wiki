### Tags

Blossom features several tags, some of which are there for the sake of using tags, but others actually provide functionality!

#### /blossom/blocks/blossoms.json

Blocks which are blossoms. This is used for bees to find flowers, as we do not want these blocks to be seen as flowers in other regards.

```json
{
  "values": [
    "blossom:flowering_oak_leaves"
  ]
}
```

#### /blossom/tags/worldgen/biome/allows_blossoms.json

Biomes in which bees may grow leaves into flowering leaves. Be aware that in older versions of Minecraft there were no dimension tags, so every modded biome would have to be added to this list!

```json
{
  "values": [
    "minecraft:the_void",
    "#minecraft:is_end",
    "#minecraft:is_nether",
    "#minecraft:is_overworld"
  ]
}
```

#### /minecraft/tags/blocks/bee_growables.json

Adds oak leaves and flowering oak leaves to the blocks which bees can grow. This is required to have bees turn oak leaves into the flowering ones.

```json
{
  "values": [
    "minecraft:the_void",
    "#minecraft:is_end",
    "#minecraft:is_nether",
    "#minecraft:is_overworld"
  ]
}
```

#### /minecraft/tags/blocks/leaves.json

Adds flowering oak leaves to the list of leaves blocks.

```json
{
  "replace": false,
  "values": [
    "blossom:flowering_oak_leaves"
  ]
}
```

#### /minecraft/tags/items/leaves.json

Adds flowering oak leaves to the list of leaves items.

```json
{
  "replace": false,
  "values": [
    "blossom:flowering_oak_leaves"
  ]
}
```