# External Storage

The External Storage is a block that provides the system with storage of the inventory in front of the block. **It's like the Storage Bus in Applied Energistics**.

A (negative or positive) priority can be chosen (where a higher priority gets higher precedence to place items in).

There is also a whitelist and blocklist option to only allow or forbid some items from entering the inventory.

## Integration

The External Storage works with all inventories. There is special integration for Storage Drawers.

## Energy usage

|Type|RF|
|----|------|
|No inventory connected|0 RF/t|
|Normal inventory|1 RF/t|
|Drawer (Storage Drawers)|1 RF/t|
|Drawer Controller (Storage Drawer)|1 RF/t per connected drawer|