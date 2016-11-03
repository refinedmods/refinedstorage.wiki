# Detector

The Detector is a block that emits a redstone signal if an item or fluid with a given quantity is available in the system.

When no item or fluid is specified, the Detector will output based on the *total items or fluids stored*.

One can choose to emit redstone when the quantity is under, on or above the given amount.

It is also possible to compare on NBT, damage or oredict while checking if the item is available.

## Autocrafting detecting

The Detector can also detect if a crafting task for a certain item is running. Do this by setting the mode to "Emit signal when is autocrafting".

When no item is specified, the Detector will output a redstone signal if ANY crafting task is running.

When this mode is selected, the given quantity doesn't matter and is irrelevant.