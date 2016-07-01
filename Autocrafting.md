# Autocrafting

## A minimal setup
Craft following blocks and items (in order) to have a basic autocrafting setup:
- [Pattern](https://github.com/raoulvdberge/refinedstorage/wiki/Pattern) (a few, depends on how many items you want autocrafting for)
- [Crafter](https://github.com/raoulvdberge/refinedstorage/wiki/Crafter) (1x)
- [Pattern Grid](https://github.com/raoulvdberge/refinedstorage/wiki/Pattern-Grid) (1x)
- [Crafting Monitor](https://github.com/raoulvdberge/refinedstorage/wiki/Crafting-Monitor) (1x, optional but highly recommended to see what items are missing and what you are crafting)

In the [Pattern](https://github.com/raoulvdberge/refinedstorage/wiki/Pattern) you'll be storing the recipe of each craftable item, so the storage system knows how to craft the item.

Applying a recipe to a pattern is done with the [Pattern Grid](https://github.com/raoulvdberge/refinedstorage/wiki/Pattern-Grid).

The [Crafter](https://github.com/raoulvdberge/refinedstorage/wiki/Crafter) is the actual block that will craft the item. In this block, you have to insert the [Patterns](https://github.com/raoulvdberge/refinedstorage/wiki/Pattern) you created in the [Pattern Grid](https://github.com/raoulvdberge/refinedstorage/wiki/Pattern-Grid).

The player can then request the item through any kind of [Grid](https://github.com/raoulvdberge/refinedstorage/wiki/Grid).

Once the crafting has started, the [Crafter](https://github.com/raoulvdberge/refinedstorage/wiki/Crafter) will take all the items required. When a required item is not found in the system, it will try to schedule a subtask to craft that item.

However, if the missing item doesn't have a [Pattern](https://github.com/raoulvdberge/refinedstorage/wiki/Pattern) in the system, the player will have to create that [Pattern](https://github.com/raoulvdberge/refinedstorage/wiki/Pattern) and insert it into a [Crafter](https://github.com/raoulvdberge/refinedstorage/wiki/Crafter) or insert the missing item manually in the system.

It is possible to make the crafting process faster with [Speed Upgrades](https://github.com/raoulvdberge/refinedstorage/wiki/Speed-Upgrade).

## Processing crafting tasks
Read up more about this [here](https://github.com/raoulvdberge/refinedstorage/wiki/Pattern#processing-pattern).