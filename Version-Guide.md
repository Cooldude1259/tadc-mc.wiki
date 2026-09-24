As the project gets larger and things grow, I believe it is important to know what is changing and when.

This page will serve as a change log for different versions, and will explicitly state what changes on a more technical level then documented in modrinth.

As this page was started at around version 1.3.2, older versions may not have much detail.

# V 1.0.0
## Initial commit
This initial release adds
- Crown
Crown has no recipe. Only obtainable in creative inventory.
No items were modified. This is initial release

# V1.2.0
## Broken Block
This version adds
- Broken block
Broken block does not have any name, model or texture. Perfect to goof around with.
The recipe for the broken block is shapeless
1 cobblestone
1 dirt
1 stick

# V1.3.0
## Blain item
This version adds
- Blain item
The items model has been added to make all view of it look weird and stupid.
No recipe and no use

# V1.3.1
## Crown advancement (this update does not work as intended, nothing important breaks)
As this update is broken, the feature that it adds does not work so nothing was added or changed

# V1.3.2
## Royalty Advancement
This update adds the royalty advancement obtainable by having the crown in your inventory.

# V1.3.3 ALPHA
Now adds the
## Trim extractor
A new block that in the future will take armor with trims and extract the trim and the item used for the trim to give them back to you.

# V1.4.0 BETA
Now, this adds a feature that requires a few items.
## Costumes
Blocks can now have costumes (Currently only supported by stone blocks and grass blocks)
### Test Costume
This is currently the only costume. Use it to verify that costumes are working if you want. There is no texture, so dont worry if that breaks.

### Costume Remover
The Costume remover removes costumes from a costumed block.

#### How it works
In order, this is how it roughly works.
1. A costume item is used on a supported block
2. The block is replaced with a coded dummy version (as to why it must be supported)
3. The dummy version is given the costume to render over the top.

What happens when you remove a Costume.
1. The costume remover is used on a block with a costume
2. The block gives you back the costume it is wearing
3. The block is turned back into the vanilla block it used to be


<details>
<summary>Potential warning for performance</summary>

This effect is done with block entities. This may mean that more costumes may impact performance. The block entities only exist while a block has a costume on, otherwise it isnt in the world.

</details>

# V1.4.1 BETA CURRENT

Adds a new stone horns costume:
![Stone Horns costume on a stone block and in hotbar](https://cdn.modrinth.com/data/cached_images/4d0b68a68555d8208c3bbf495923cb431dde14c9_0.webp)

Known Bug: The item renders in your face when you hold it. This isn't exactly a bug. The item has no proper pov model for the item, meaning it is going to attempt to use the  default formatting (of which puts it in your face)